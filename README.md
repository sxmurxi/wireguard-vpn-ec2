# WireGuard VPN in Docker on AWS EC2

This repository contains a minimal setup for running WireGuard VPN using Docker on an Ubuntu EC2 instance.

## Quick start (server side)

1. Install Docker and Docker Compose on EC2.
2. Clone this repository.
3. Update `SERVERURL` in `docker-compose.yml` to your EC2 public IP.
4. Run:

```bash
docker compose up -d
