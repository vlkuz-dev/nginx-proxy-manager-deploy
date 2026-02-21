# nginx-proxy-manager-deploy

Docker Compose deployment for [Nginx Proxy Manager](https://nginxproxymanager.com/) — a reverse proxy with a built-in web UI for managing SSL certificates, proxy hosts, redirections, and streams.

## Features

- Automatic SSL certificate management (Let's Encrypt)
- Web-based administration interface
- Reverse proxy with load balancing
- Redirection and 404 host support
- Access lists and custom Nginx configuration

## Quick Start

1. Create the external Docker network:

```bash
docker network create edge-net
```

2. Start the service:

```bash
docker compose up -d
```

3. Access the admin panel at `http://<your-host>:81`

Default credentials:
- Email: `admin@example.com`
- Password: `changeme`

## Ports

| Port | Description |
|------|-------------|
| 80   | HTTP traffic |
| 443  | HTTPS traffic |
| 81   | Admin web interface |

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DISABLE_IPV6` | `true` | Disable IPv6 support |

### Volumes

| Volume | Mount Point | Description |
|--------|-------------|-------------|
| `npm_data` | `/data` | Application data and configuration |
| `npm_letsencrypt` | `/etc/letsencrypt` | SSL certificates |

### Network

The container connects to an external Docker network called `edge-net`. This allows other containers on the same network to be proxied through Nginx Proxy Manager.

To create the network:

```bash
docker network create edge-net
```

## Customization

To override or extend the default configuration, create a `docker-compose.override.yml` file:

```yaml
services:
  npm:
    ports:
      - "8080:81"  # Change admin port
    environment:
      DISABLE_IPV6: "false"
```

## License

MIT
