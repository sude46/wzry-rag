# Deployment

Current server layout:

```text
browser
  -> http://<server-ip>:80
  -> nginx
  -> 127.0.0.1:8000 (wzry-rag Docker app)
  -> redis container (internal compose network)
```

The app container is intentionally bound to `127.0.0.1:8000`, so port 8000 is
not directly exposed. Nginx is the only public entrypoint.

## Apply

```bash
sudo apt update
sudo apt install -y nginx
sudo cp deploy/nginx.conf /etc/nginx/sites-available/wzry-rag
sudo ln -sf /etc/nginx/sites-available/wzry-rag /etc/nginx/sites-enabled/wzry-rag
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

Open TCP 80 in the cloud security group, then:

```text
http://<server-ip>/web/
```

`docker-compose.yml` keeps the app local:

```yaml
ports:
  - "127.0.0.1:8000:8000"
```

## HTTPS

A trusted HTTPS certificate normally requires a domain. Point the domain at the
server, add an Nginx `server_name`, then use Certbot or another ACME client.
For bare-IP HTTP only, the current port-80 setup is enough.
