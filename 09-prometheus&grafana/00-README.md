
---

# **Prometheus & Grafana**

## **1. Introduction to Monitoring**

* (Importance of monitoring in DevOps)
* (Metrics, logs, traces overview)
* (Prometheus and Grafana role in monitoring)
* (Monitoring vs alerting)

## **2. Prometheus Fundamentals**

* (Architecture: server, exporters, alertmanager)
* (Time-series database concept)
* (Scraping metrics)
* (Push vs pull model)
* (Prometheus data model: metrics, labels, timestamps)

## **3. Installing Prometheus**

* (Prometheus standalone installation)
* (Prometheus with Docker)
* (Prometheus in Kubernetes)
* (Configuration files: prometheus.yml)
* (Target configuration)

## **4. Prometheus Metrics**

* (Metric types: Counter, Gauge, Histogram, Summary)
* (Best practices for naming metrics)
* (Labels and relabeling)
* (Using exporters for common services: Node Exporter, cAdvisor, Blackbox Exporter)

## **5. PromQL (Prometheus Query Language)**

* (Basic queries)
* (Selectors and filters)
* (Aggregation operators)
* (Rate, increase, and other time functions)
* (Recording rules)

## **6. Alerting in Prometheus**

* (Alert rules configuration)
* (Alertmanager integration)
* (Routing alerts)
* (Grouping, inhibition, silencing)
* (Sending alerts via email, Slack, PagerDuty)

## **7. Grafana Fundamentals**

* (Grafana overview)
* (Dashboards, panels, and visualizations)
* (Data sources configuration)
* (Grafana UI basics)
* (Variables and templating)

## **8. Grafana Dashboards**

* (Creating dashboards)
* (Custom queries with PromQL)
* (Using panels: graph, table, gauge, heatmap)
* (Panel transformations and overrides)
* (Sharing and exporting dashboards)

## **9. Alerting in Grafana**

* (Grafana alerting system)
* (Alert rules configuration)
* (Notification channels)
* (Alert evaluation and silence)
* (Integration with Prometheus alerts)

## **10. Exporters and Instrumentation**

* (Node Exporter for system metrics)
* (cAdvisor for container metrics)
* (Application instrumentation with client libraries)
* (Blackbox Exporter for probing services)
* (Custom exporters)

## **11. Kubernetes Monitoring**

* (Prometheus Operator for Kubernetes)
* (Scraping metrics from pods, services)
* (Monitoring nodes and cluster resources)
* (Grafana dashboards for Kubernetes)
* (Alerting for cluster health)

## **12. High Availability and Scaling**

* (Prometheus federation)
* (Horizontal scaling strategies)
* (HA setups for Prometheus)
* (Grafana clustering options)
* (Retention and storage optimization)

## **13. Troubleshooting & Optimization**

* (Debugging missing metrics)
* (PromQL query optimization)
* (Performance tuning Prometheus)
* (Managing large dashboards in Grafana)
* (Exporter configuration issues)

## **14. Real-World Projects**

* (Monitor a containerized web application)
* (Kubernetes cluster monitoring with Prometheus & Grafana)
* (Create custom dashboards for business metrics)
* (Setup alerting with Slack/PagerDuty integration)
* (End-to-end monitoring pipeline with Grafana dashboards, Prometheus scraping, and alerting)

---
