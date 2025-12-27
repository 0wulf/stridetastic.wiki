# Architecture — STRIDEtastic

This page explains STRIDEtastic's architecture: main components, data flows, integrations and operational considerations. 


## High-level diagram 
...

Supporting services:
- TimescaleDB: Postgres based timeseries database for telemetry.
- Django-Ninja API for serving the data to the web page and to allow users to configure the application.
- NextJS Webapp focused on visualizations and app configuration.
- Redis as Celery broker/result backend
- Celery Beat for scheduled tasks
- Grafana for extensible dashboards and alerts

## Core components

- Sniffer Interfaces: ingest frames via MQTT subscriptions or serial radios.
- Dispatcher & PacketHandler: validate, decrypt, normalize protobuf payloads, map nodes/channels/links, persist metadata, and write PCAPs with annotations.
- TimescaleDB: hypertables for high-volume time-series data (packets, telemetry, metrics).
- PCAP Storage: PCAP-NG files stored on disk and annotated for Wireshark Lua dissector.
- PublisherService: create and send Meshtastic packets (manual/reactive/periodic), uses PublishableInterface (MQTT publisher or serial publisher).
- PKIService & Crypto primitives: handle Curve25519 + AEAD flows and AES-CTR PSK handling.
- API (Django-Ninja): exposes controllers for captures, publishers, interfaces, graph, nodes, metrics, and more.
- Celery: background tasks for long-running operations (captures, publishing, metrics snapshots).
- Frontend (Next.js): dashboard, capture controls, publishing UI, topology graph, map sync.
- Grafana: KPI and infrastructure dashboards.


## Dataflow summary

1. Sniffer reads frames (MQTT or serial).
2. Dispatcher/PacketHandler parses frames, attempts decryption (PSK/PKI), normalizes payloads.
3. Packet & metric metadata stored in TimescaleDB hypertables.
4. Raw frame appended to PCAP-NG (with annotations for Wireshark).
5. Celery schedules periodic tasks (snapshots, periodic publishers) and runs background operations.
6. Frontend interacts with API to show topology, telemetry, captures, publishing actions.
7. Grafana queries TimescaleDB for dashboards and alerts.

