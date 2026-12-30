# Docker Stacks

Ready-to-use `docker-compose` templates for common IT infrastructure stacks.

> **Security:** Never commit real passwords. Use `.env` files (excluded via `.gitignore`).

## Stacks

| Stack | Description | Ports |
|-------|-------------|-------|
| [monitoring/](monitoring/) | Grafana + Prometheus + Node Exporter | 3000, 9090 |
| [ticketing/](ticketing/) | GLPI (IT asset & ticket management) | 8080 |
| [wiki/](wiki/) | Wiki.js (team documentation) | 3000 |

## Quick Start

```bash
cd monitoring/
cp .env.example .env        # Edit with your values
docker compose up -d
```

## License

MIT
