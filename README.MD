# 🏠 Home Lab & Self-Hosted Infrastructure

Self-hosted Proxmox VE home lab engineered with Cisco VLAN segmentation, Zero Trust remote access (Twingate), CrowdSec IPS, and Loki/Grafana SIEM monitoring.

---
## 🎯 Goals
* Practice enterprise Linux security and IaC workflows in a homelab environment.
* Apply container micro-segmentation by isolating every service to minimize blast radius.
* Implement zero-trust and reach lab services remotely with zero exposed inbound ports.
* Build centralized DNS ad-blocking alongside local smart-home orchestration.
* Deploy self-hosted LLM inference and media streaming services on local infrastructure.
* Deploy an isolated guest Wi-Fi with restricted internal routing.

## 🏗️ Architecture Overview

```text
                                 Internet
                                    │
                               Home Router
                                    │
                     ┌──────────────┴──────────────┐
                     │        Cisco - Switch       │
                     │  (RSTP, DHCP Server, ACLs)  │
                     └──┬───────────┬───────────┬──┘
                        │           │           │
                 VLAN 1 (LAN)  VLAN 10 (NAS)  VLAN 20 (Guest)
                        │           │           │
                        ▼           ▼           ▼
               ┌─────────────────┐ ┌─────────┐ ┌───────────┐
               │ Proxmox VE 9.2  │ │ Terra-  │ │ Guest     │
               │ Node 'pve'      │ │ Master  │ │ Wi-Fi     │
               │ (HP EliteDesk)  │ │ Pro.    │ │           │
               └────────┬────────┘ │         │ └───────────┘
                        │          └─────────┘
        ┌───────────────┴───────────────────────┐
        │   Proxmox LXCs (Ordered A → J)        │
        │                                       │
        │  • 106: A-Twingate-connector (LXC)    │
        │  • 100: B-Adguard (LXC)               │
        │  • 107: C-NginxProxy-CrowdSec (LXC)   │
        │  • 101: D-Loki (LXC)                  │
        │  • 105: E-Grafana (LXC)               │
        │  • 102: F-Docker (LXC)                │
        │  • 103: G-Homeassistant (LXC)         │
        │  • 104: H-Jellyfin (LXC)              │
        │  • 109: I-Navidrome (LXC)             │
        │  • 108: J-Openwebui-Ollama (LXC)      │
        │         -> (Llama 3.2)                │
        │                                       │
        │  Network: localnetwork                │
        │  Storage: local + local-lvm           │
        └───────────────────────────────────────┘
```

---

## 🛠️ Hardware & Rack Build

Mounted onto a 3-tier rolling cart with rear-mounted UK Mini UPS surge-protected power distribution and zip-tied cable management:

* **Top Shelf:** **TerraMaster Pro** (4-Bay NAS) seated on interlocking EVA foam tiles for vibration dampening.
* **Side Mount:** **ISP Home Router / Modem** providing the WAN uplink into Port 3 of the Cisco switch.
* **Middle Shelf:** **Cisco Switch-** (10-Port Gigabit Managed Switch) stacked beneath a **TP-Link TL-SG105PE** (5-Port Gigabit Easy Smart PoE+ Switch).
* **Bottom Shelf:** **HP EliteDesk Mini PC** running **Proxmox VE (Node `pve`).

---

## 🧩 Proxmox VE Workloads

Every service runs in its own isolated **LXC container**, prefixed alphabetically (`A-` through `J-`) to reflect deployment order and dependency flow, with color-coded Proxmox tags tracking deployment/service categories:

| ID | Container Name | Type | Role |
| :--- | :--- | :--- | :--- |
| `106` | **`A-Twingate-connector`** | LXC | Zero-Trust Network Access (ZTNA) for secure remote VPN access without port forwarding |
| `100` | **`B-Adguard`** | LXC | Network-wide DNS filtering and ad/tracker blocking |
| `107` | **`C-NginxProxy-CrowdSec`** | LXC | Reverse proxy (TLS + *Block Common Exploits*) co-located with CrowdSec & `cs-firewall-bouncer` |
| `101` | **`D-Loki`** | LXC | Centralized log aggregation engine ingesting system and service logs |
| `105` | **`E-Grafana`** | LXC | Log visualization (`Grafana Logs Drilldown`) connected to Loki with custom SIEM-style alerts and provisioning-ready Unified Alerting rules ([`grafana-alert-rules.yaml`](security/grafana-alert-rules.yaml)) |
| `102` | **`F-Docker`** | LXC | Dedicated container runtime host |
| `103` | **`G-Homeassistant`** | LXC | Smart home automation hub and IoT device control |
| `104` | **`H-Jellyfin`** | LXC | Self-hosted media streaming server |
| `109` | **`I-Navidrome`** | LXC | Personal music streaming server |
| `108` | **`J-Openwebui-Ollama`** | LXC | Local LLM inference engine running **Llama 3.1** with a ChatGPT-style web interface |

---

## 🌐 Network Segmentation (Cisco Switch)

The network topology was first prototyped in **Cisco Packet Tracer** (using VLAN 2 and VLAN 3) before being deployed onto the physical **Cisco SG Managed Switch**:

* **VLAN 1 (`Default` / Home Network):** Connects the **Proxmox VE** host (`localnetwork`) so it can communicate with the primary home LAN and manage internal services.
* **VLAN 10 (`NAS`):** Dedicated, isolated storage segment for the **TerraMaster Pro**.
* **VLAN 20 (`Guest WIFI`):** Isolated guest wireless network with onboard switch DHCP (`192.168.--.--` –> `192.168.--.--`) and an **IPv4-Based ACL (`Guest Wifi ACL`)** blocking access to internal subnets.
* **Layer 2 Hardening:** Global **Rapid Spanning Tree Protocol (RSTP)** and **STP Loopback Guard** enabled.

---

## 🖥️ Virtualization & Core Infrastructure Details

### 🔐 Networking & Security
* **Twingate (`A-Twingate-connector`):** Provides **Zero Trust Network Access (ZTNA)** and secure remote connectivity without opening inbound ports on the home router.
* **AdGuard Home (`B-Adguard`):** Network-wide DNS filtering and ad/tracker blocking.
* **Nginx Proxy Manager & CrowdSec (`C-NginxProxy-CrowdSec`):** Co-located in the same LXC so CrowdSec can directly read NPM access logs (`/data/logs/*.log`) in real time, detect malicious behavior, and block threats via `cs-firewall-bouncer`.
* **Routing Policy:* NPM provides reverse proxy access (with SSL and *Block Common Exploits* enabled) for **all self-hosted apps except Proxmox and Twingate**, which remain restricted to internal/Zero Trust access.

### 📊 Observability & SIEM-Style Alerting
* **Grafana Loki (`D-Loki`):** Aggregates system and application logs across containers.
* **Grafana (`E-Grafana`):** Connects to Loki (`Grafana Logs Drilldown`) to visualize, query, and analyze logs, paired with custom **alerting rules** to function like a lightweight **SIEM** (Security Information and Event Management) tool.

---
# 🔗 Log Ingestion & Metrics Pipeline Runbook

Step-by-step commands used to connect **Nginx Proxy Manager** logs into **CrowdSec**, stream both log sources to **Loki (`D-Loki`)** via **Grafana Alloy**, and ship **Proxmox VE** host metrics to **Grafana (`E-Grafana`)** via **InfluxDB**.

---

## Part 1: Stream NPM & CrowdSec Logs to Loki (`C-NginxProxy-CrowdSec` → `D-Loki`)

### 1. Configure CrowdSec to Read Nginx Proxy Manager Logs
Create `/etc/crowdsec/acquis.d/npm.yaml` inside `C-NginxProxy-CrowdSec`:

```yaml
filenames:
  - /data/logs/*.log
labels:
  type: nginx-proxy-manager
```

Reload CrowdSec and verify metrics:
```bash
systemctl reload crowdsec && cscli metrics
cat /etc/crowdsec/acquis.d/npm.yaml
systemctl restart crowdsec && cscli metrics
```

---

### 2. Install Grafana Alloy
Add the official Grafana GPG key and APT repository, then install `alloy`:

```bash
wget -q -O /etc/apt/keyrings/grafana.asc https://apt.grafana.com/gpg.key
echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" > /etc/apt/sources.list.d/grafana.list
apt update && apt install -y alloy
```

---

### 3. Point Grafana Alloy to the Loki Server (`D-Loki`)
Replace `/etc/alloy/config.alloy` with the following pipeline configuration:

```hcl
local.file_match "logs" {
  path_targets = [
    {"__path__" = "/data/logs/*.log"},
    {"__path__" = "/var/log/crowdsec*.log"},
  ]
}

loki.source.file "scrape" {
  targets    = local.file_match.logs.targets
  forward_to = [loki.write.loki.receiver]
}

loki.write "loki" {
  endpoint {
    url = "http://<LOKI_SERVER_IP>:3100/loki/api/v1/push"
  }
}
```

Enable, start, and verify the Alloy service:
```bash
systemctl enable --now alloy && systemctl is-active alloy
```
*NGINX Proxy Manager and CrowdSec logs now stream directly into `D-Loki` for visualization and alerting in `E-Grafana`.*

---
## ⚙️ Design Choices

* **All-LXC architecture over VMs** — minimizes CPU and RAM overhead on compact Mini PC hardware (`HP EliteDesk`) while maintaining kernel-level isolation.
* **One service per container** — every application runs in its own LXC so it can be snapshotted, backed up, rebuilt, or rolled back independently without affecting the rest of the stack.
* **Alphabetical naming (`A-` through `J-`) and Proxmox tags** — enforces logical boot/dependency order in the sidebar and tracks deployment methods and service categories at a glance.
* **Packet Tracer prototyping before hardware deployment** — VLANs and segmentation logic were validated in Cisco Packet Tracer before applying static VLANs, DHCP pools, and ACLs to the physical **Cisco SG300-10** switch.
* **Co-located NPM & CrowdSec (`C-NginxProxy-CrowdSec`)** — running both in the same LXC allows CrowdSec to tail Nginx Proxy Manager access logs locally (`/data/logs/*.log`) for immediate threat detection and IP banning.

---

## 🔐 Security Practices

* **Zero open inbound ports on the home router** — all remote access runs through **Twingate** (`A-Twingate-connector`) using Zero-Trust Network Access (ZTNA).
* **Selective TLS reverse proxying** — **Nginx Proxy Manager** serves as the single SSL-terminating entry point (with *Block Common Exploits* enabled) for user-facing apps, while **Proxmox VE and Twingate are strictly excluded** from the reverse proxy.
* **Automated intrusion prevention** — **CrowdSec** continuously parses proxy logs and pushes real-time blocklists to `cs-firewall-bouncer`.
* **Centralized SIEM-style log monitoring** — **Grafana Alloy** ships proxy and CrowdSec logs to **Loki (`D-Loki`)**, where **Grafana (`E-Grafana`)** runs custom LogQL alert rules for probing spikes and active bans.
* **Switch-level network segmentation** — **Cisco SG Switch** isolates the **TerraMaster Pro NAS (`VLAN 10`)** and **Guest Wi-Fi (`VLAN 20`)** with an **IPv4 ACL (`Guest Wifi ACL`)**, RSTP, and STP Loopback Guard.
* **Network-wide DNS filtering** — **AdGuard Home (`B-Adguard`)** blocks ads, trackers, and malicious domains across LAN clients.


## 📸 Screenshots & Lab Build

## 📸 Screenshots & Lab Build

### 🛠️ Physical Rolling Rack Build ("R2D2")
* [Physical Rolling Rack — Front & Side Hardware View](https://github.com/73rnandez/Home-Lab/blob/main/Assets/R2D2a.png?raw=true)
* [Physical Rolling Rack — Rear Power Distribution & Cable Management](https://github.com/73rnandez/Home-Lab/blob/main/Assets/R2D2b.png?raw=true)

### 🌐 Network Engineering (Packet Tracer & Cisco Switch)
* [Cisco IOS CLI — VLAN Prototype & Port Configuration (Part 1)](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Cisco%20CLI_.png?raw=true)
* [Cisco IOS CLI — VLAN Prototype & Port Configuration (Part 2)](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Cisco%20CLI.png?raw=true)
* [Physical Cisco Switch — VLAN Segmentation (`VLAN 10` & `VLAN 20`)](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Cisco%20Vlan.JPG?raw=true)
* [Physical Cisco Switch — Spanning Tree Protocol (RSTP & Loopback Guard)](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Cisco%20STP.png?raw=true)
* [Physical Cisco Switch — Guest Wi-Fi IPv4 ACL (Part 1)](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Cisco%20ACL.png?raw=true)
* [Physical Cisco Switch — Guest Wi-Fi IPv4 ACL (Part 2)](https://github.com/73rnandez/Home-Lab/blob/main/Assets/cisco%20ACL_.png?raw=true)

### 🖥️ Proxmox VE & Zero Trust Networking
* [Proxmox VE 9.2 Node Overview (`A-` through `J-` LXC Containers)](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Proxmox%20UI.png?raw=true)
* [Twingate Zero Trust Network Access (ZTNA) Dashboard](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Twingate_home.png?raw=true)
* [Twingate Resource Alias Routing to Reverse Proxy](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Twingate%20alise%20to%20proxy%20server.png?raw=true)
* [AdGuard Home — Dashboard Overview](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Adguard_.png?raw=true)
* [AdGuard Home — DNS Filtering & Query Logs](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Adguard%20DNS.png?raw=true)

### 🔐 Reverse Proxy, IPS & SIEM Monitoring
* [Nginx Proxy Manager — SSL Proxy Hosts (Part 1)](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Nginx_procy_.png?raw=true)
* [Nginx Proxy Manager — SSL Proxy Hosts (Part 2)](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Nginx_proxy.png?raw=true)
* [CrowdSec — Firewall Bouncer & Local API Metrics](https://github.com/73rnandez/Home-Lab/blob/main/Assets/CroudSec__.jpg?raw=true)
* [Loki to Grafana — Log Ingestion Pipeline](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Loki%20to%20Grafana%20.png?raw=true)
* [Grafana — Centralized Logs Drilldown & SIEM Alerting](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Grafana__.png?raw=true)

### 🏡 Smart Home, Media & Self-Hosted AI
* [Home Assistant — Smart Home Orchestration Dashboard](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Home%20assistant.png?raw=true)
* [Jellyfin — Self-Hosted Media Server](https://github.com/73rnandez/Home-Lab/blob/main/Assets/Jellyfin.png?raw=true)
* [Open WebUI + Ollama (`Llama 3.1`) — Local LLM Interface](https://github.com/73rnandez/Home-Lab/blob/main/Assets/OpenWebUiAi.png?raw=true)



---
## 🔧 Lessons Learned & Troubleshooting

* **Prototyping vs. Physical Hardware (Cisco Packet Tracer → Physical Cisco switch ):** Validating my VLANs (`VLAN 2` & `VLAN 3`) in Packet Tracer first helped me understand trunking and access ports, but moving onto the physical Cisco switch (`VLAN 10` & `VLAN 20`) taught me how real switches handle onboard DHCP pools, RSTP loopback protection, and IPv4 ACL rule ordering.
* **Bridging Reverse Proxy Logs into CrowdSec:** Running Nginx Proxy Manager and CrowdSec together didn't automatically connect them. I had to inspect NPM's container file structure, write a custom CrowdSec acquisition file (`/etc/crowdsec/acquis.d/npm.yaml`) pointing to `/data/logs/*.log`, and verify active parsing using `cscli metrics`.
* **Building a Lightweight SIEM Pipeline with Grafana Alloy:** Getting logs out of `C-NginxProxy-CrowdSec` into `D-Loki` required configuring Grafana Alloy (`config.alloy`) to tail both NPM and CrowdSec log paths simultaneously and push them cleanly to Loki's HTTP API (`:3100/loki/api/v1/push`).
* **Balancing Accessibility with Zero-Trust Isolation:** Exposing internal services safely taught me where to draw the line—using Nginx Proxy Manager with SSL for daily apps like Jellyfin and Open WebUI, while keeping critical management planes (Proxmox VE and Twingate) completely off the reverse proxy and accessible only via Twingate.
* **Designing for Quiet, Compact Living:** Building on a rolling cart meant heat, noise, and cable clutter mattered just as much as software. Adding EVA foam tiles under the TerraMaster NAS noticeably cut vibration noise, and using a rear-mounted PDU kept power bricks organized and accessible.


## 📁 Repository Structure

```text
homelab/
├── README.md                 # Main overview, ASCII architecture & stack details
├── networking/               # Cisco Packet Tracer CLI & Switch VLAN/ACL configs
├── security/                 # CrowdSec acquisition config (npm.yaml) & Grafana alert rules
├── containers/               # Container notes & configurations per LXC
└── docs/
    └── images/               # Redacted build photos, switch settings & dashboard screenshots
```

