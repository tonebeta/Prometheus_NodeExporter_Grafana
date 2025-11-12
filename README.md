# Server Health Monitoring Stack

This Docker Compose setup provides a complete monitoring solution with Prometheus, Node Exporter, and Grafana.

## Services

- **Prometheus** (http://localhost:9090) - Time series database and monitoring system
- **Node Exporter** (http://localhost:9100) - Exports hardware and OS metrics
- **NVIDIA DCGM Exporter** (http://localhost:9400) - Exports NVIDIA GPU metrics
- **Grafana** (http://localhost:13000) - Visualization and dashboarding

## Prerequisites

**For GPU Monitoring:**
- NVIDIA GPU with driver installed
- NVIDIA Container Toolkit ([installation guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html))
- Docker Compose with GPU support

Install NVIDIA Container Toolkit
```
sudo apt-get install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

Verify GPU access:
```bash
docker run --rm --gpus all nvidia/cuda:12.0.0-base-ubuntu22.04 nvidia-smi
```

## Quick Start

```bash
# Start the stack
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f

# View GPU exporter logs
docker-compose logs -f dcgm-exporter

# Stop the stack
docker-compose down
```

## Access

- **Grafana**: http://localhost:13000
  - Username: `admin`
  - Password: `admin`
  - Prometheus datasource is pre-configured
  - GPU dashboard is automatically provisioned

- **Prometheus**: http://localhost:9090
  - Access the Prometheus UI and query metrics

- **Node Exporter**: http://localhost:9100/metrics
  - View raw system metrics

- **NVIDIA DCGM Exporter**: http://localhost:9400/metrics
  - View raw GPU metrics

## Grafana Setup

1. Log into Grafana at http://localhost:13000
2. The Prometheus datasource is automatically configured
3. Pre-provisioned dashboards:
   - **NVIDIA DCGM Exporter Dashboard** (ID: 12239) - Automatically loaded
   - **Node Exporter Full** - Automatically loaded
   - **Prometheus Stats** - Automatically loaded

All dashboards are automatically available in Grafana's dashboard list after startup.

### Additional Dashboard Information

**NVIDIA DCGM Exporter Dashboard (ID: 12239)** includes:
- GPU Temperature monitoring
- GPU Power Usage
- GPU SM Clocks
- GPU Utilization
- GPU Framebuffer Memory Usage
- Tensor Core Utilization (for supported GPUs)
- Per-GPU metrics with filtering options

**Node Exporter Full Dashboard** includes:
- CPU, Memory, Disk metrics
- Network statistics
- System load and uptime

## Metrics Available

**Node Exporter** provides system metrics including:
- CPU usage
- Memory usage
- Disk I/O
- Network statistics
- Filesystem usage
- System load

**NVIDIA DCGM Exporter** provides GPU metrics including:
- GPU Utilization (DCGM_FI_DEV_GPU_UTIL)
- GPU Memory Usage (DCGM_FI_DEV_FB_USED)
- GPU Temperature (DCGM_FI_DEV_GPU_TEMP)
- GPU Power Consumption (DCGM_FI_DEV_POWER_USAGE)
- GPU Clock Speeds (DCGM_FI_DEV_SM_CLOCK)
- Tensor Core Activity (DCGM_FI_PROF_PIPE_TENSOR_ACTIVE)
- PCIe throughput
- Memory clock speeds
- And many more DCGM metrics

## Data Retention

- Prometheus retains data for 200 hours (configurable in docker-compose.yml)
- Data is persisted in Docker volumes (`prometheus_data` and `grafana_data`)

## Customization

### Prometheus Configuration
- Edit `prometheus/prometheus.yml` to add more scrape targets
- Adjust scrape intervals (currently set to 5s for all jobs)
- Modify retention time in `docker-compose.yml`

### DCGM Exporter Configuration
- Adjust `DCGM_EXPORTER_INTERVAL` in docker-compose.yml (default: 30000ms)
- Modify GPU device selection if needed

### Grafana Configuration
- Change admin password via environment variables in docker-compose.yml
- Add custom dashboards to `grafana/provisioning/dashboards/`
- Modify datasources in `grafana/provisioning/datasources/`

## Troubleshooting

### GPU Not Detected
If GPUs are not showing up:
1. Verify NVIDIA driver: `nvidia-smi`
2. Check Docker GPU access: `docker run --rm --gpus all nvidia/cuda:12.0.0-base-ubuntu22.04 nvidia-smi`
3. Install NVIDIA Container Toolkit if missing
4. Check dcgm-exporter logs: `docker-compose logs dcgm-exporter`

### Metrics Not Appearing
1. Check Prometheus targets: http://localhost:9090/targets
2. Verify all targets are "UP"
3. Check for scrape errors in target status
4. Verify dcgm-exporter is accessible: `curl http://localhost:9400/metrics`

## Architecture

```
┌─────────────────┐
│   Grafana       │
│  (Port 13000)   │◄─────┐
└─────────────────┘      │
                         │
┌─────────────────┐      │
│  Prometheus     │──────┘
│  (Port 9090)    │
└─────────────────┘
         │
         ├──────► Node Exporter (Port 9100)
         │
         └──────► DCGM Exporter (Port 9400) ──► NVIDIA GPUs
```
