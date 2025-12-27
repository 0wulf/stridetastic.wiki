# Configuration — STRIDEtastic

This page explains configuration options for STRIDEtastic, grouped by purpose: environment variables, secrets, recommended production settings, and notes for MQTT, serial radios, capture/PCAP and virtual nodes.

## Where to edit configuration
- `.env.template` — canonical list of env names and examples. Copy to `.env` and edit.


## General environment variables (high priority)

- LANGUAGE_CODE — locale (default: `en-us`)
- TIME_ZONE — timezone used by Django/Celery (default: `UTC`)
- NEXT_PUBLIC_API_HOST_IP — host/IP the frontend uses to call API (default: `localhost`)
- ALLOWED_HOSTS — comma-separated hosts for Django (default: `localhost,`)
- SECRET_KEY — Django secret — override for production
- DEBUG — `True` for development, MUST be `False` in production


## MQTT / capture configuration

- MQTT_INTERFACE_NAME — logical name (default: `default`)
- MQTT_BROKER_ADDRESS — broker (default: `mqtt.meshtastic.org`)
- MQTT_BROKER_PORT — default: `1883`
- MQTT_TOPIC — subscription filter (default: `msh/US/2/e/#`)
- MQTT_BASE_TOPIC — base used for publishes (default: `msh/US/2/e`)
- MQTT_USERNAME / MQTT_PASSWORD — credentials if required
- MQTT_TLS — `true`/`false` to enable TLS
- MQTT_CA_CERTS — CA bundle path if custom CA used


## Serial radio configuration

- SERIAL_PORT — host device path for a radio (e.g., `/dev/ttyUSB0`)
- SERIAL_BAUDRATE — default: `921600`

Compose maps `${SERIAL_PORT}` into API container. Ensure host user has device access or comment the SERIAL_PORT variable.


## Virtual nodes

- DEFAULT_VIRTUAL_NODE_... — defaults for seeded virtual node (ID, short_name, long_name, role, hw_model, public/private key values). Only recommended for development.



## Capture & PCAP

- CAPTURE_MAX_FILESIZE — per-file rotation size in bytes (default: 1_073_741_824)
- CAPTURE_TASK_TIMEOUT — capture task timeout (seconds)




## Frontend env vars

- NEXT_PUBLIC_API_HOST_IP — host for API calls (frontend will call `http://<NEXT_PUBLIC_API_HOST_IP>:8000/api`)

When running frontend via Docker Compose, `NEXT_PUBLIC_API_HOST_IP` is injected from `.env`. For local dev, set it in your environment or `.env.local. If you are hosting STRIDEtastic outside localhost, ensure changing this variable.



