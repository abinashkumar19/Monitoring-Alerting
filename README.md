<div align="center">

# 📊 Monitoring & Alerting — Prometheus · Grafana · Alertmanager · Node Exporter

### One-shot **bash installers** that set up a full metrics + alerting stack on a Linux host (systemd services), plus a **Node Exporter** installer for the machines you want to monitor

<p>
<img src="https://img.shields.io/badge/Prometheus-Metrics-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"/>
<img src="https://img.shields.io/badge/Grafana-Dashboards-F46800?style=for-the-badge&logo=grafana&logoColor=white"/>
<img src="https://img.shields.io/badge/Alertmanager-Alerts-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"/>
<img src="https://img.shields.io/badge/Node%20Exporter-Host%20Metrics-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"/>
<img src="https://img.shields.io/badge/Bash-Scripts-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white"/>
</p>

</div>

---

## 🎯 Overview

| 📄 Script | 📝 Installs |
|:--|:--|
| [`grafna-promethous.sh`](grafna-promethous.sh) | Prometheus + Grafana + Alertmanager + Node Exporter as **systemd** services (Ubuntu/Debian `apt`) |
| [`node.sh`](node.sh) | Node Exporter only — run on each target host you want to scrape |

Prometheus scrapes host/app metrics → Grafana visualizes them → Alertmanager routes alerts. Run the full stack on a "monitoring" server and `node.sh` on every host you want to observe.

---

## 🏗 How It Fits Together

```mermaid
flowchart LR
    subgraph TARGETS["🖥 Monitored hosts"]
        NE1["📡 node_exporter :9100"]
        NE2["📡 node_exporter :9100"]
    end

    subgraph MON["📊 Monitoring server"]
        PROM["🔥 Prometheus :9090"]
        GRAF["📈 Grafana :3000"]
        AM["🚨 Alertmanager :9093"]
    end

    NE1 -->|"scrape"| PROM
    NE2 -->|"scrape"| PROM
    PROM -->|"datasource"| GRAF
    PROM -->|"fires alerts"| AM
    AM -->|"notify"| NOTIFY["📣 Email / Slack / Telegram"]

    style PROM fill:#E6522C,color:#fff
    style GRAF fill:#F46800,color:#fff
    style AM fill:#E6522C,color:#fff
    style NOTIFY fill:#26A5E4,color:#fff
```

---

## 🚀 Usage

### 1️⃣ On the monitoring server

```bash
chmod +x grafna-promethous.sh
sudo ./grafna-promethous.sh
```

Installs Prometheus (`v2.55.1`), Grafana, Alertmanager and Node Exporter, each as a `systemd` service.

### 2️⃣ On every host you want to monitor

```bash
chmod +x node.sh
sudo ./node.sh
```

### 3️⃣ Access the UIs

| Tool | URL | Notes |
|:--|:--|:--|
| 🔥 Prometheus | `http://<server>:9090` | targets & queries |
| 📈 Grafana | `http://<server>:3000` | default login `admin` / `admin` (change it) |
| 🚨 Alertmanager | `http://<server>:9093` | alert routing |
| 📡 Node Exporter | `http://<host>:9100/metrics` | raw host metrics |

### 4️⃣ Wire it up

- Add each host's `:9100` as a scrape target in `/etc/prometheus/prometheus.yml`, then `sudo systemctl restart prometheus`.
- In Grafana, add Prometheus (`http://localhost:9090`) as a data source and import a Node Exporter dashboard (e.g. ID **1860**).

---

## ⚙️ Managing the services

```bash
sudo systemctl status  prometheus grafana-server alertmanager node_exporter
sudo systemctl restart prometheus
journalctl -u prometheus -f
```

> 🔐 Open ports `9090`, `3000`, `9093`, `9100` only to trusted networks/security groups, and change Grafana's default password on first login.

---

<div align="center">

### ⭐ Prometheus · Grafana · Alertmanager · Node Exporter — one script each

</div>
