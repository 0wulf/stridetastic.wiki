# Quickstart — STRIDEtastic

This page gets you a working local STRIDEtastic instance as quickly as possible. If you want more details about configuration and internals, see the Configuration and Architecture pages.

Prerequisites
- Git
- Docker & Docker Compose (or Docker CLI with `docker compose` plugin)
- Node.js (v18+) and a package manager (npm / pnpm / yarn) — only if running frontend locally without Docker
- Python 3.10+ and pip — only if running backend locally without Docker
- Optional: a serial radio device (e.g., /dev/ttyUSB0). If you don't have one you can run in MQTT-only mode.

What this Quickstart brings up
- TimescaleDB (Postgres variant) — port 5432
- Redis — port 6379
- Django API backend (API on port 8000)
- Next.js frontend (UI on port 3000)
- Celery Workers and Celery Beat (scheduler)
- Grafana Dashboards - Port 3001

Files used by this quickstart
- compose.yaml — Docker Compose configuration
- .env.template — example environment variables
- web_stridetastic — Next.js frontend
- api_stridetastic — Django backend (Celery tasks included)

1) Clone the repository
```bash
git clone https://github.com/0wulf/stridetastic.git
cd stridetastic
```

2) Configure: Create and edit your .env
```bash
cp .env.template .env
# Edit .env to set MQTT, SERIAL_PORT, NEXT_PUBLIC_API_HOST_IP, and other values
```

Important .env variables (examples)
- NEXT_PUBLIC_API_HOST_IP — host/IP frontend will call for API (default: `localhost`, make sure to change it if you are hosting it elsewhere)
- ALLOWED_HOSTS - host/IP alowed for backend
- MQTT_BROKER_ADDRESS / MQTT_BROKER_PORT — default: `mqtt.meshtastic.org` and `1883`
- MQTT_TOPIC — default: `msh/US/2/e/#`
- MQTT_USERNAME / MQTT_PASSWORD — broker credentials (if needed)
- SERIAL_PORT — e.g., `/dev/ttyUSB0` to attach a physical radio. Only use it if a radio is attached
- DEFAULT_VIRTUAL_NODE_* — optional default virtual-node seed configuration for development

3) Build and Configure
...

4) Starting STRIDEtastic
...

5) Access the UI and API
- Frontend: http://{IP}:3000
- API base: http://{IP}:8000/api
- API docs (OpenAPI/Ninja UI): http://{IP}:8000/api/docs
- Django admin: http://{IP}:8000/admin (requires superuser)
- Grafana dashboards: http://{IP}:3001


6) PCAP captures & Wireshark
- STRIDEtastic stores PCAP-NG files with frame comments so `wireshark/meshtastic.lua` can decode protobuf payloads automatically.

