
# EC2 Monitoring with Grafana, Prometheus

Monitor your EC2 server (or any Linux server) using Prometheus and Grafana, all deployed via Docker Compose.

![EC2 Monitoring](./image/ec2-monitoring.gif)

## 🚀 Tech Stack
- AWS EC2
- Prometheus – Scrapes metrics from Node Exporter
- Grafana – Visualizes metrics on dashboards
- Node Exporter – Exposes system metrics on EC2
- Docker Compose – Manages Prometheus & Grafana stack