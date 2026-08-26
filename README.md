# Virtual Security Lab — Attack, Defense & Detection

A three-machine virtual security lab that demonstrates the complete **attack → defend → detect → alert** loop. A Kali attacker runs real intrusion techniques against a deliberately vulnerable Ubuntu web server, the server is progressively hardened, and a dedicated monitoring VM collects metrics, visualizes them, and raises alerts when malicious activity appears.

---

## Table of contents

- [Overview](#overview)
- [Lab architecture](#lab-architecture)
- [Network topology](#network-topology)
- [Team roles](#team-roles)
- [Attack vectors](#attack-vectors)
- [Defensive hardening](#defensive-hardening)
- [Monitoring & detection (my work)](#monitoring--detection-my-work)
- [Attack-to-detection mapping](#attack-to-detection-mapping)
- [Tech stack](#tech-stack)
- [What I'd improve next](#what-id-improve-next)

---

## Overview

The central idea: **intrusion activity is never invisible.** Attacks move measurable signals — CPU load, network throughput, HTTP request rates, log events, IDS signatures — and a well-instrumented observer can detect and alert on them in real time.

The lab was built across two sprints:

- **Sprint 2** — stand up the three VMs, deploy a vulnerable web application, apply baseline hardening, instrument the Defender with exporters, and build the monitoring stack on the Auditor.
- **Sprint 3** — add deeper defensive controls (prepared statements, HTTPS reverse proxy, an IDS with custom rules) and richer detection (custom security metrics, IDS log visualization, more alert rules), then re-run the attacks to confirm they are now detected.

The entire lab runs on a single host in **Oracle VirtualBox**.

---

## Lab architecture

```
  Attacker (Kali)  ──attacks──►  Defender (Ubuntu)  ──exposes──►  Node exporter   :9100
  Nmap · SQLi ·                  Vulnerable web app               Apache exporter :9117
  Hydra · hping3 ·               UFW · Fail2ban ·                        │
  SET · tcpdump                  Snort IDS · HTTPS                       │ scrape (pull)
                                                                         ▼
                                        Auditor (Ubuntu) — Prometheus :9090
                                        Grafana dashboards · alert rules · IDS log views
```

| Machine | OS | Hostname | Role |
|---------|----|----|----|
| **Attacker** | Kali GNU/Linux Rolling | `mkAttacker` | Reconnaissance and exploitation |
| **Defender** | Ubuntu 24.04.1 LTS | `mkDefender` | Vulnerable web app + hardening + exporters |
| **Auditor** | Ubuntu 24.04.3 LTS | `mkobe` | Prometheus + Grafana monitoring and alerting |

Prometheus on the Auditor **pulls** metrics from the Defender's exporters on a fixed scrape interval; Grafana queries Prometheus and renders dashboards; alert rules watch for abnormal values.

---

## Network topology

The three VMs share a lab network in VirtualBox, each also holding a NAT interface for internet access.

| Machine | NAT | Lab / host-only address |
|---------|-----|--------------------------|
| Defender | `10.0.2.15` | `192.168.1.144` (target) |
| Auditor | `10.0.2.15` | `192.168.56.200` (host-only) |
| Attacker | `10.0.2.15` | `192.168.68.125` (secondary lab interface) |

The Defender at **`192.168.1.144`** is the primary target — it's the address the Attacker scans and the address Prometheus scrapes.

---

## Team roles

| Role | Owner | Responsibilities |
|------|-------|------------------|
| **Attacker** |  Recon, exploitation, DoS, phishing, evidence capture |
| **Defender** | Vulnerable app, firewall, IDS, hardening |
| **Auditor**  | Prometheus, Grafana, dashboards, alert rules, IDS visualization, custom exporter |

---

## Attack vectors

Every technique executed against the Defender, grouped by category.

### 1. Reconnaissance & scanning

| Tool | Technique |
|------|-----------|
| **Nmap** | Host discovery (`nmap -sn 192.168.1.0/24`), quick port probe, and service/version detection (`nmap -sV 192.168.1.144`) — revealed open ports **22 (SSH)** and **80 (HTTP)** |
| **WhatWeb** | Web-server and technology fingerprinting |
| **Nikto** | Web vulnerability scanning (basic scan + tuned/focused scan) |
| **Metasploit** | Auxiliary scanner modules, e.g. `auxiliary/scanner/ssh/ssh_version` against the Defender |
| **Nessus** | Vulnerability scanning (did not complete — invalid license) |

### 2. Web application — SQL injection

A **boolean-based SQL injection** on the login form bypassed authentication with no valid credentials:

```
Payload:  admin' OR '1'='1
Result:   "Login successful"
```

Also demonstrated via a crafted URL:

```
curl "http://<defender>/login.php?username=' OR 1=1 --&password=x"
```

**Root cause:** the original login used insecure string-concatenated SQL. The database also exposed its full user table once injection succeeded.

### 3. Credential attack — SSH brute-force

**Hydra** against SSH — a basic test first, then a large-scale run with the `rockyou.txt` wordlist:

```
hydra -l mkobeissi -P rockyou.txt ssh://<auditor_ip>
```

This is the technique Fail2ban and the SSH-attempt alert were built to catch.

### 4. Denial of service

**hping3** SYN flood — a volumetric DoS simulation:

```
sudo hping3 -S --flood -V <defender_ip>
```

Drives CPU and network throughput up sharply — the signal behind the "CPU > 80%" alert.

### 5. Social engineering — phishing

**SET (Social-Engineer Toolkit)** credential harvester with site cloner:

```
Social-Engineering Attacks → Website Attack Vectors
→ Credential Harvester Attack Method → Site Cloner
```

Cloned the Defender's login page, hosted a malicious copy on the attacker machine, and listened on port 80 for submitted credentials (captured in plaintext).

### 6. Traffic interception / MITM

| Tool | Technique |
|------|-----------|
| **tcpdump** | Sniffed plaintext credentials over HTTP: `tcpdump -i eth0 -A port 80` |
| **Wireshark** | Packet captures filtered to the Defender (`ip.addr == 192.168.1.144`) for network-level evidence of HTTP/TLS/QUIC traffic |

### 7. Web-testing tools exercised

Demonstrated as part of the tooling tutorials (proxies / scanners rather than landed exploits): **Burp Suite** (intercepting proxy + Intruder) and **OWASP ZAP** (automated scan + spider crawl).

> **Attack vector vs attack surface:** a *vector* is the path/method used to reach a target (a login form, an open SSH port, a phishing page); the *attack surface* is the total set of those exposed paths. The hardening below is about shrinking that surface.

---

## Defensive hardening

Applied to the Defender across both sprints.

### Sprint 2 — baseline hardening

- **Firewall (UFW)** — default-deny inbound, allow outbound; explicitly permits only required ports: SSH (22), HTTP (80), MySQL (3306), and monitoring ports (9090, 9100, 9117).
- **Fail2ban** — actively monitors SSH login attempts and auto-bans IPs showing brute-force behavior (SSH jail enabled).
- **SSH hardening** — key-based authentication only; password auth disabled, defeating brute-force and credential-stuffing over SSH.
- **Ubuntu hardening** — automatic security updates via `unattended-upgrades`.
- **Apache hardening** — `ServerTokens Prod` and `ServerSignature Off` to suppress version/module disclosure in headers and error pages.
- **MySQL hardening** — `mysql_secure_installation`: removed anonymous users, disabled remote root login, removed the test database, reloaded privileges.
- **Prometheus hardening** — restricted access to metrics ports and controlled data collection so monitoring can't be used as an attack vector.

### Sprint 3 — advanced controls

- **SQL injection fix** — rewrote the login with **PHP prepared statements** (`bind_param`), so injection payloads no longer bypass authentication:

  ```php
  $stmt = $conn->prepare("SELECT * FROM users WHERE username = ? AND password = ?");
  $stmt->bind_param("ss", $username, $password);
  ```

- **HTTPS enforcement** — Apache **reverse proxy** on 443 with a self-signed certificate, proxying to the app on `127.0.0.1:8080`, plus a 301 redirect forcing HTTP → HTTPS. Closes the plaintext-credential sniffing vector.

  ```apache
  <VirtualHost *:443>
    SSLEngine on
    ProxyPass / http://127.0.0.1:8080/
  </VirtualHost>
  ```

- **Intrusion Detection System (Snort)** with custom rules:

  ```
  # SQL injection pattern on port 80
  alert tcp any any -> $HOME_NET 80 (msg:"SQL Injection Attempt";
    content:"' OR 1=1 --"; nocase; sid:1000001; rev:1;)

  # SSH brute-force: 5+ attempts in 60s on port 22
  alert tcp any any -> $HOME_NET 22 (msg:"SSH brute-force attempt detected";
    threshold:type threshold, track by_src, count 5, seconds 60; sid:1000002; rev:1;)
  ```

---

## Monitoring & detection 

As the **Auditor** I owned the full observability and detection stack on a dedicated VM.

### Metrics collection — Prometheus

Prometheus scrapes the Defender's exporters (pull-based, one job per target):

```yaml
scrape_configs:
  - job_name: 'node'          # OS metrics: CPU, memory, disk, network
    static_configs:
      - targets: ['192.168.1.144:9100']
  - job_name: 'apache'        # web request metrics
    static_configs:
      - targets: ['192.168.1.144:9117']
```

### Visualization — Grafana

- Configured Prometheus as a data source (`http://192.168.1.144:9090`).
- Node Exporter dashboard for CPU / memory / disk / network.
- Custom PromQL panels (e.g. `node_cpu_seconds_total`).
- Panels for security metrics and IDS activity (failed logins over time, IDS alerts over time).

### Alert rules

| Alert | Condition | Catches |
|-------|-----------|---------|
| **High CPU** | CPU busy > **80%** for ~1 min | DoS floods, heavy scans |
| **Network status** | Interface operational-status anomaly | Link / flood anomalies |
| **IDS signature spike** | `increase(...alert_signature_count{signature=~".*Nmap.*"}[1m]) > 3` | Reconnaissance scans |

### Custom security exporter (proof of concept)

A small Python exporter using `prometheus_client` exposes a security-focused gauge — demonstrating how a security event becomes a graphable, alertable time series rather than just OS stats:

```python
from prometheus_client import start_http_server, Gauge
import time

failed_logins = Gauge('failed_logins', 'Number of failed login attempts')
start_http_server(9100)
count = 0
while True:
    count += 1
    failed_logins.set(count)
    time.sleep(5)
```

> This is a demonstration skeleton. A production version would parse real auth data (e.g. tailing `/var/log/auth.log`) instead of incrementing a counter.

### IDS log visualization

IDS signature matches from the Defender were surfaced in Grafana alongside the metric dashboards, so content-based attacks (like SQLi) appeared next to resource-based ones.

---

## Attack-to-detection mapping

The payoff — every attack pairs with the signal that caught it:

| Attack (from Kali VM) | Detection |
|-----------------------|-----------|
| Nmap port / service scan | Network spike + IDS signature threshold |
| SQL injection (`admin' OR '1'='1`) | IDS content rule + elevated HTTP request count |
| Hydra SSH brute-force | Fail2ban ban + SSH-attempt threshold alert |
| hping3 SYN flood (DoS) | CPU > 80% alert + network throughput spike |
| Credential sniffing (tcpdump) | Mitigated by HTTPS reverse proxy (Sprint 3) |

Two complementary detection styles: **metric/threshold-based** (Prometheus + Grafana) for resource-driven attacks, and **signature-based** (IDS) for content-driven ones.

---

## Tech stack

**Monitoring & detection:** Prometheus · Grafana · PromQL · node_exporter · Apache exporter · Python (`prometheus_client`) · Snort / Suricata IDS

**Offensive tooling:** Nmap · Nikto · WhatWeb · Metasploit · Hydra · hping3 · SET · Burp Suite · OWASP ZAP · Wireshark · tcpdump

**Defensive:** UFW · Fail2ban · OpenSSL / Apache TLS · unattended-upgrades · MySQL hardening

**Platform:** Ubuntu · Kali Linux · Oracle VirtualBox · Bash · PHP · MySQL / Apache

---

## What I'd improve next

- Route alerts through **Alertmanager** to real notification channels (email / Slack) instead of in-dashboard alerts only.
- Add **Loki** for centralized log aggregation to complement metrics.
- Replace the demo exporter with one that parses real auth logs.
- Enforce **TLS and authentication** between Prometheus, exporters, and Grafana.
- Consolidate on a single IDS engine and wire its alerts directly into Prometheus for unified alerting.

---

*This lab was a scoped academic demonstration of security concepts — not a production deployment. Its value is the end-to-end pipeline: attack, harden, instrument, collect, visualize, and alert.*
