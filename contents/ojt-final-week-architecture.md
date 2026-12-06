---
title: "Wrapping Up OJT at Full Scale: Centralized Monitoring, Docker Microservices, and Self-Hosted Email"
slug: ojt-final-week-architecture
milestone: ojt
date: 2026-11-12
summary: Closing out my final week of OJT by deploying centralized monitoring, Docker container orchestration, microservice mini servers, and an in-house email server.
subjects:
  - OJT
tags:
  - Docker
  - Microservices
  - Centralized Monitoring
  - Mail Server
  - DevOps
---

![Centralized Monitoring Dashboard and Container Health Metrics](/images/4th-ojt-final-centralized-monitoring.png)

For the final week of my **On-the-Job Training (OJT)**, the focus shifted from keeping the lights on to building resilient, production-grade infrastructure. Rather than leaving behind isolated scripts and single-point-of-failure setups, we spent the last stretch modernizing the stack with **centralized monitoring**, **Docker container orchestration**, **microservice mini servers**, and a fully self-hosted **email server**.

### Visibility Through Centralized Monitoring
After dealing with unexpected downtime earlier in the internship, having real-time visibility across every machine became a top priority. We implemented a **centralized monitoring** solution to track server uptime, CPU and memory loads, disk health, and network traffic from a single unified dashboard—catching bottlenecks before they escalate into outages.

### Container Orchestration & Microservice Mini Servers
To keep internal tools modular and easy to maintain after my handover, we standardized deployments around containers and distributed compute:

* **Docker Container Orchestration:** Migrated standalone applications into orchestrated Docker stacks, ensuring reproducible builds, clean network isolation, and automatic service restarts.
* **Mini Servers for Microservices:** Deployed dedicated mini servers to distribute lightweight microservices across separate nodes, reducing resource contention on the main host and improving overall fault tolerance.

![Mini Server Cluster and Self-Hosted Email Architecture](/images/4th-ojt-final-microservices-mail.png)

### Running Our Own Email Server
Capping off the infrastructure upgrade, we configured and deployed our **own self-hosted email server**. Managing DNS records (`MX`, `SPF`, `DKIM`, `DMARC`), mail routing, and secure client access in-house gave the organization complete ownership over internal and external communications without relying on external mail providers.

### Looking Back on 500 Hours
Walking out on my final day felt completely different from day one. Starting with receipt digitization and diskless Linux terminals, surviving a mid-internship server crash, and finishing with orchestrated microservices and self-hosted mail turned my OJT into a true end-to-end systems and DevOps engineering experience.