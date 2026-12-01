# LowCloud – Adding HTTPS to a Website

This project adds HTTPS support to the LowCloud client and server. Each Flask app now runs inside a Docker container behind an **nginx** reverse proxy. nginx accepts encrypted HTTPS connections on port 443 using self-signed OpenSSL certificates, then forwards the requests to the Flask app running only on `127.0.0.1` inside the container. Plain HTTP requests do not reach the app.

```
Browser ──HTTPS──▶ localhost:8443 ──▶ [client container] nginx :443 ──▶ Flask client.py :5000
                                                │
                                              HTTPS (Docker network "lowcloud")
                                                ▼
                                      [server container] nginx :443 ──▶ Flask server.py :5001
```

## Files

| File | Purpose |
|---|---|
| `lowcloudserver/server-cert.pem`, `server-key.pem` | Server certificate and private key (OpenSSL) |
| `lowcloudclient/client-cert.pem`, `client-key.pem` | Client certificate and private key (OpenSSL) |
| `lowcloudserver/server-nginx.conf` | nginx config for the server |
| `lowcloudclient/client-nginx.conf` | nginx config for the client |
| `lowcloudserver/server.dockerfile` | Docker config for the server (installs and configures nginx) |
| `lowcloudclient/client.dockerfile` | Docker config for the client (installs and configures nginx) |
| `images/` | Screenshots of a successful upload and download over HTTPS |

## Task 1 – Create Certificates

Self-signed certificates were created with OpenSSL (run in Git Bash on Windows):

```bash
# Server (in lowcloudserver/)
MSYS_NO_PATHCONV=1 openssl req -x509 -newkey rsa:4096 -nodes -days 365 \
  -keyout server-key.pem -out server-cert.pem \
  -subj "/CN=lowcloud-server" \
  -addext "subjectAltName=DNS:localhost,DNS:lowcloud-server,IP:127.0.0.1"

# Client (in lowcloudclient/)
MSYS_NO_PATHCONV=1 openssl req -x509 -newkey rsa:4096 -nodes -days 365 \
  -keyout client-key.pem -out client-cert.pem \
  -subj "/CN=lowcloud-client" \
  -addext "subjectAltName=DNS:localhost,DNS:lowcloud-client,IP:127.0.0.1"
```

## Task 2 – nginx Configuration

The client and server configs are nearly identical. Each one:

- listens on **port 80** and redirects any HTTP request to HTTPS
- listens on **port 443** with SSL using that app's certificate and key
- uses `proxy_pass` to forward requests to Flask on `127.0.0.1` (port 5000 for the client, 5001 for the server)
- raises `client_max_body_size` so file uploads are not blocked by nginx's 1 MB default

Example (client):

```nginx
server {
    listen 80;
    server_name _;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name _;

    ssl_certificate     /etc/nginx/ssl/client-cert.pem;
    ssl_certificate_key /etc/nginx/ssl/client-key.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    client_max_body_size 100M;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_redirect off;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## Task 3 – Docker Configuration

Both Dockerfiles install and configure nginx:

```dockerfile
RUN apt-get update && apt-get install -y nginx
COPY server-cert.pem /etc/nginx/ssl/server-cert.pem
COPY server-key.pem /etc/nginx/ssl/server-key.pem
COPY server-nginx.conf /etc/nginx/sites-available/server-nginx.conf
RUN ln -s /etc/nginx/sites-available/server-nginx.conf /etc/nginx/sites-enabled/server-nginx.conf
RUN rm -f /etc/nginx/sites-enabled/default
EXPOSE 443
```

The container starts nginx first, then runs Flask bound to `127.0.0.1` so the app is only reachable through nginx:

```dockerfile
CMD ["sh", "-c", "nginx && python -m flask --app server.py run --host=127.0.0.1 --port 5001"]
```

(The client uses `client.py` and port `5000`.)

## Task 4 – Build and Run

```powershell
# Shared network so the client can reach the server by name
docker network create lowcloud

# Server
cd lowcloudserver
docker build -f server.dockerfile -t lowcloud-server .
docker run -d --name lowcloud-server --network lowcloud -p 9443:443 lowcloud-server

# Client
cd ../lowcloudclient
docker build -f client.dockerfile -t lowcloud-client .
docker run -d --name lowcloud-client --network lowcloud -p 8443:443 lowcloud-client
```

| App | HTTPS URL |
|---|---|
| Client | https://localhost:8443 |
| Server | https://localhost:9443 |

## Task 5 – Testing

1. Open **https://localhost:8443** and accept the self-signed certificate warning.
2. In the form, select **https**, enter **lowcloud-server** as the address and **443** as the port.
3. Upload `test.txt`, click **Refresh list**, then download `test.txt`.

**HTTPS works:** the upload and download both succeed over `https://`.

**HTTP does not work:**
- `http://localhost:8443` → nginx returns *400 Bad Request – The plain HTTP request was sent to HTTPS port*
- `http://localhost:5000` and `http://localhost:5001` → connection refused (Flask is no longer published)

## Screenshots

### Successful upload over HTTPS
The client at `https://localhost:8443` confirms `test.txt` was sent to `https://lowcloud-server:443`.

![Successful upload over HTTPS](images/upload_screenshot.png)

### Successful download over HTTPS
The downloaded file is displayed at `https://localhost:8443/download/test.txt`.

![Successful download over HTTPS](images/download_screenshot.png)
