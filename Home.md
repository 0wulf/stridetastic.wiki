# STRIDEtastic — Overview

STRIDEtastic is an open-source monitoring and observability framework for Meshtastic® LoRa mesh networks. It helps hobbyists, operators, researchers and developers capture, analyze, and act on mesh traffic by combining passive ingestion, active publishing, time-series storage, and rich visualization.

This Wiki contains step‑by‑step setup instructions, architecture and developer documentation, and operational guidance.

Quick links
- Feature Overview - Understand what STRIDEtastic is capable of.
- [Quickstart](https://github.com/0wulf/stridetastic/wiki/Quickstart) — Get a local instance running fast
- [Configuration](https://github.com/0wulf/stridetastic/wiki/Configuration) — Environment variables and production recommendations
- [Architecture](https://github.com/0wulf/stridetastic/wiki/Architecture) — System components and dataflow
- Installation & Local Dev — Developer instructions
- Using the App — UI walkthrough: dashboard, capture, publishing
- Capture & PCAP — PCAP storage, rotation, Wireshark integration
- Publishing & Virtual Nodes — Crafting and scheduling packets
- Security & Crypto — PSKs, Curve25519, key management, and ethics
- Database & Data Model — TimescaleDB design and hypertables
- Grafana Dashboards — Pre-built dashboards and metrics mapping
- Developer Guide — Code layout, tests and contribution guidelines
- API Reference — Endpoints exposed by the Django API
- Wireshark dissector — Using wireshark/meshtastic.lua for PCAP analysis
- Deployment & Production — Hardening and scaling recommendations
- Troubleshooting & FAQ — Common issues and solutions
- Contributing — How to help and governance
- Changelog / Roadmap — Releases and planned features

Recommended reading order (sequential)
1. Quickstart — get a running instance
2. Configuration — tune environment variables and secrets
3. Architecture — understand components and dataflow
4. Using the App — learn day-to-day operations
5. Developer Guide / API Reference — for contributors and integrators