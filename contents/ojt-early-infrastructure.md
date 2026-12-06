---
title: "Day One in the Trenches: Nextcloud NAS, Receipt Digitization, and Diskless Linux Terminals"
slug: ojt-early-infrastructure
milestone: ojt
date: 2026-08-04
summary: Stepping into my On-the-Job Training—digitizing company receipts onto a self-hosted Nextcloud NAS and working inside a diskless Linux terminal infrastructure.
subjects:
  - OJT
tags:
  - Internship
  - Nextcloud
  - NAS
  - Linux
  - Diskless Setup
---

![Nextcloud NAS Dashboard and Digitized Receipt Archive](/images/4th-ojt-early-nextcloud-nas.png)

Starting my **On-the-Job Training (OJT)** immediately threw me into real-world IT operations and open-source infrastructure. Instead of sitting on the sidelines, my early weeks focused on streamlining physical document workflows and getting hands-on with an all-Linux, diskless workstation environment.

### Receipt Digitization & Nextcloud as a Central NAS
One of my first assignments was helping transition physical paper receipts into an organized, searchable digital archive. Rather than relying on expensive proprietary cloud storage, the company utilizes **Nextcloud** configured as an internal **Network-Attached Storage (NAS)** solution:

* **Structured Document Archiving:** Scanning, categorizing, and indexing physical receipts into standardized folders for quick auditing and retrieval.
* **Self-Hosted Control:** Leveraging Nextcloud to keep sensitive financial records on-premises with role-based access permissions and automated sync.
* **Paperless Workflow:** Reducing clutter and retrieval time by ensuring every transaction had a verifiable digital backup accessible across departments.

![Diskless Linux Terminal Lab Setup](/images/4th-ojt-early-diskless-linux.png)

### Working on a Diskless Linux Infrastructure
What stood out most about the office environment was its workstation architecture. Every terminal runs **Linux** in a **diskless setup**—meaning the client machines boot directly over the network without local hard drives storing the operating system:

* **Centralized OS Management:** Updates, packages, and system configurations are maintained on the central server rather than individually on dozens of machines.
* **Hardware Longevity & Security:** Without local storage drives on the endpoints, terminals boot cleanly from network images, minimizing hardware failure points and local data leaks.
* **Linux-First Operations:** Navigating daily tasks, file transfers, and troubleshooting directly within a lightweight Linux desktop environment.

### Early Takeaways from OJT
Seeing Nextcloud and diskless Linux terminals running in daily production proved how powerful open-source infrastructure can be when properly architected. Those early weeks set the foundation for deeper systems administration and network engineering tasks throughout the rest of my internship.