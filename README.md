# Virtual Security Lab — Attack Detection & Monitoring

A three-machine virtual security lab built to demonstrate the full **attack → detect → alert** loop. A Kali attacker launches real intrusion techniques against a deliberately vulnerable Ubuntu web server, and a dedicated monitoring VM collects metrics, visualizes them, and raises alerts when malicious activity appears.

> **Course:** CMPS243 (Computer & Network Security) · Three-person team
> **My role:** Auditor — observability & detection layer

---

## Overview

The goal was to prove that intrusion activity is not invisible: attacks move measurable signals (CPU, network throughput, request rates, log events, IDS signatures), and a well-instrumented observer can see and alert on them in real time.

The lab runs entirely on a single host in **Oracle VirtualBox**, with three VMs on a shared lab network:

| VM | OS | Purpose |
|----|----|---------|
| **Attacker** | Kali Linux | Reconnaissance and exploitation |
| **Defender** | Ubuntu 24.04 | Vulnerable web app + hardening + metric exporters |
| **Auditor** | Ubuntu 24.04 | Prometheus + Grafana monitoring and alerting |

## Architecture

```
  Attacker (Kali)  ──attacks──►  Defender (Ubuntu)  ──exposes──►  Node exporter  :9100
  Nmap · SQLi ·                  Vulnerable web app               Apache exporter :9117
  Hydra · hping3                 UFW · Fail2ban · Snort IDS              │
                                                                        │ scrape
                                                                        ▼
                                              Auditor (Ubuntu) — Prometheus :9090
                                              Grafana dashboards · alert rules · IDS log views
```

Prometheus on the Auditor **pulls** metrics from the Defender's exporters on a fixed scrape interval; Grafana queries Prometheus and renders dashboards; alert rules watch for abnormal values.

---

## My contribution — Auditor (monitoring & detection)

I owned the entire observability and detection stack:

- **Deployed Prometheus and Grafana** on an isolated monitoring VM, and configured Prometheus to scrape the Defender's Node exporter (OS metrics: CPU, memory, disk, network) and Apache exporter (web request metrics).
- **Configured the Grafana data source** to query Prometheus, and built dashboards over `node_*` metrics — CPU, memory, disk, network — plus custom PromQL panels (e.g. `node_cpu_seconds_total`).
- **Wrote alert rules** that translate attacks into detections:
  - CPU usage sustained **> 80%** — catches resource-based attacks (DoS floods, heavy scans)
  - Network interface operational-status anomalies
  - IDS signature-count thresholds (e.g. Nmap-scan signatures exceeding a limit)
- **Built a proof-of-concept Python exporter** (`prometheus_client`) exposing a security-focused metric — a `failed_logins` gauge — to demonstrate turning a security event into a graphable, alertable time series rather than just OS stats.
- **Visualized IDS activity** in Grafana so signature matches from the Defender's IDS surfaced alongside the metric dashboards.

**Detection coverage — attacks mapped to the signals that caught them:**

| Attack (from the Kali VM) | How it was detected |
|---|---|
| Nmap port/service scan | Network spike + IDS signature threshold |
| SQL injection (`admin' OR '1'='1`) | IDS content rule + elevated HTTP request count |
| Hydra SSH brute-force | Fail2ban + SSH-attempt threshold alert |
| hping3 SYN flood (DoS) | CPU > 80% alert + network throughput spike |

This pairs two complementary detection styles: **metric/threshold-based** (Prometheus + Grafana) for resource-driven attacks, and **signature-based** (IDS rules) for content-driven ones.

---

## Tech stack

`Prometheus` · `Grafana` · `PromQL` · `node_exporter` · `Apache exporter` · `Python (prometheus_client)` · `Snort/Suricata IDS` · `Ubuntu` · `Kali Linux` · `Oracle VirtualBox` · `Bash`

## Defender hardening (context, teammate-owned)

For completeness, the Defender VM was hardened with a UFW default-deny firewall (allowing only required ports), Fail2ban for brute-force protection, key-only SSH authentication, automatic security updates, Apache/MySQL hardening, and — in the final sprint — PHP prepared statements to close the SQL-injection hole and an Apache reverse proxy enforcing HTTPS.

## What I'd improve next

- Route alerts through **Alertmanager** to real notification channels (email/Slack) instead of in-dashboard alerts only.
- Add **Loki** for centralized log aggregation to complement metrics.
- Replace the demo exporter with one that parses real auth logs (`/var/log/auth.log`).
- Enforce **TLS and authentication** between Prometheus, exporters, and Grafana.

---

*This lab was a scoped academic demonstration of monitoring and detection concepts — not a production deployment. The value is in showing the end-to-end detection pipeline: instrument, collect, visualize, alert.*
