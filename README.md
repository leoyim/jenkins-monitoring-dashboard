# Jenkins Monitoring Dashboard

Jenkins Observability Grafana Dashboard Based on Prometheus Plugin.

![Dashboard Preview](img/example1.jpeg)

## Overview

This project provides a comprehensive Grafana dashboard for monitoring Jenkins CI/CD pipelines using metrics exported by the Prometheus plugin. The dashboard is optimized for **Grafana 10.x** and provides real-time insights into Jenkins service health, build performance, queue status, and resource utilization.

## Features

### 🔴 Service Stability
- Jenkins service online/offline status
- Node availability monitoring
- Online executors count
- Job health score gauge
- Total jobs count
- Jenkins version display

### ⚡ Core Queue & Concurrency
- Queue waiting tasks trend
- Concurrent builds rate (per minute)
- Blocked tasks in queue
- Job average wait duration
- Executor status (busy/idle stacked view)
- Executor utilization percentage

### 📈 Parallel Build Status
- Daily build count
- Build duration statistics (avg/max/min)
- Build success rate (per 10 minutes)
- Build result rate by status (SUCCESS/FAILURE/etc.)

### 💾 Resource Status
- CPU usage percentage and trend
- JVM heap memory usage
- Total JVM memory consumption
- Disk usage percentage

## Prerequisites

- **Grafana** 10.x or later
- **Prometheus** as data source
- **Jenkins Prometheus Plugin** installed and configured

## Installation

### Step 1: Import the Dashboard

1. Log in to your Grafana instance
2. Navigate to **Dashboards** → **Import**
3. Click **Upload dashboard JSON file**
4. Select `prometheus_grafana_dashboard.json` from this repository
5. Choose your Prometheus data source
6. Click **Import**

### Step 2: Configure Variables

The dashboard uses the following template variables:

| Variable | Description |
|----------|-------------|
| `datasource` | Prometheus data source UID |
| `instance` | Jenkins instance (e.g., `localhost:8080`) |

Ensure these variables are properly configured in your Grafana instance.

### Step 3: Verify Metrics

Make sure your Jenkins instance is exporting metrics via the Prometheus plugin. Common metrics used in this dashboard include:

- `default_jenkins_up`
- `default_jenkins_nodes_online`
- `default_jenkins_executors_online`
- `default_jenkins_builds_duration_milliseconds_summary_count`
- `jenkins_queue_buildable_value`
- `jvm_memory_bytes_used`
- `process_cpu_seconds_total`

## Dashboard Demo
* 📈 Parallel Build Status
![Dashboard Preview](img/example2.jpeg)
* 💾 Resource Status
![Dashboard Preview](img/example3.jpeg)
* 💿 Disk Details & 🌐 HTTP Request Statistics
![Dashboard Preview](img/example4.jpeg)

## Metrics Reference

| Panel | Key Metrics |
|-------|-------------|
| Jenkins Service Status | `default_jenkins_up` |
| Node Status | `default_jenkins_nodes_online` |
| Online Executors | `default_jenkins_executors_online` |
| Job Health Score | `default_jenkins_builds_health_score` |
| Queue Waiting Tasks | `jenkins_queue_buildable_value` |
| Build Duration | `default_jenkins_builds_duration_milliseconds_summary` |
| CPU Usage | `process_cpu_seconds_total` |
| Memory Usage | `jvm_memory_bytes_used` |

## Troubleshooting

### No Data Showing

1. Verify the Prometheus data source is correctly configured
2. Check that the Jenkins Prometheus plugin is installed and enabled
3. Ensure the `instance` variable matches your Jenkins endpoint
4. Confirm metrics are being scraped by Prometheus

### Grafana Version Compatibility

This dashboard is designed for **Grafana 10.x**. If you're using an older version, some panel types or features may not be available.

## License

See the [LICENSE](LICENSE) file for details.

## Contributing

Feel free to submit [issues](https://github.com/leoyim/jenkins-monitoring-dashboard/issues) or [pull requests](https://github.com/leoyim/jenkins-monitoring-dashboard/pulls) to improve this Dashboard.
 

## Star History

<a href="https://www.star-history.com/?repos=leoyim%2Fjenkins-monitoring-dashboard.git&type=timeline&logscale=&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/image?repos=leoyim/jenkins-monitoring-dashboard.git&type=timeline&theme=dark&logscale&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/image?repos=leoyim/jenkins-monitoring-dashboard.git&type=timeline&logscale&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/image?repos=leoyim/jenkins-monitoring-dashboard.git&type=timeline&logscale&legend=top-left" />
 </picture>
</a>