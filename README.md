# Server Health Monitoring Stack

This Docker Compose setup provides a complete monitoring solution with Prometheus, Node Exporter, and Grafana.

## Services

- **Prometheus** (http://localhost:9090) - Time series database and monitoring system
- **Node Exporter** (http://localhost:9100) - Exports hardware and OS metrics
- **Grafana** (http://localhost:3000) - Visualization and dashboarding

## Quick Start

```bash
# Start the stack
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f

# Stop the stack
docker-compose down
```

## Access

- **Grafana**: http://localhost:3000
  - Username: `admin`
  - Password: `admin`
  - Prometheus datasource is pre-configured

- **Prometheus**: http://localhost:9090
  - Access the Prometheus UI and query metrics

- **Node Exporter**: http://localhost:9100/metrics
  - View raw metrics

## Grafana Setup

1. Log into Grafana at http://localhost:3000
2. The Prometheus datasource is automatically configured
3. Import a Node Exporter dashboard:
   - Go to Dashboards → Import
   - Use dashboard ID: **1860** (Node Exporter Full)
   - Select Prometheus as the datasource
   - Click Import

## Metrics Available

Node Exporter provides system metrics including:
- CPU usage
- Memory usage
- Disk I/O
- Network statistics
- Filesystem usage
- System load

## Data Retention

- Prometheus retains data for 30 days (configurable in docker-compose.yml)
- Data is persisted in Docker volumes

## Customization

- Edit `prometheus/prometheus.yml` to add more scrape targets
- Modify `docker-compose.yml` to adjust ports or settings
- Add custom Grafana dashboards in `grafana/provisioning/dashboards/`
