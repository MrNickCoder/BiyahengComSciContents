---
title: "Server Down! Rebuilding the Diskless Infrastructure and Deploying Self-Hosted Services"
slug: ojt-mid-server-recovery
milestone: ojt
date: 2026-09-01
summary: Stepping up during a mid-OJT diskless server crash—configuring static IPs, rebuilding the netboot server, deploying self-hosted services, and mastering the Linux CLI.
subjects:
  - OJT
tags:
  - Linux
  - Diskless Server
  - Networking
  - Self-Hosted
  - SysAdmin
---

![Terminal Diagnostics During Diskless Server Recovery](/images/4th-ojt-mid-server-crash-recovery.png)

By the midpoint of my **On-the-Job Training (OJT)**, daily maintenance turned into real production crisis management. Right in the middle of operations, the company's **diskless boot server crashed** and began throwing critical network boot errors—bringing terminal workstations to a standstill. Jumping into the troubleshooting and recovery process became the biggest turning point of my internship.

### Diagnosing and Rebuilding the Diskless Server
When a diskless environment goes down, every terminal loses its lifeline to the operating system. Working through the logs and boot sequence errors, I helped bring the infrastructure back online from the ground up:

* **Static IP Allocation:** Configured dedicated static IP addresses across the server and critical network nodes to eliminate DHCP lease conflicts and keep netboot routing predictable.
* **Diskless Server Re-setup:** Rebuilt and reconfigured the network boot services, restoring clean OS image delivery so every workstation terminal could boot reliably over LAN again.
* **Service Verification:** Tested concurrent terminal boots to ensure stability under normal office load without packet drops or mount timeouts.

![Self-Hosted Services Architecture and Network Topology](/images/4th-ojt-mid-selfhosted-services.png)

### Deploying Self-Hosted Services
Once the core boot infrastructure was stabilized, my responsibilities expanded into deploying and maintaining internal **self-hosted services**. Running services on-premises gave the team full control over internal tools, file sharing, and network utilities without relying on recurring third-party subscriptions.

### Mastering the Linux Command Line
Living inside SSH sessions and terminal windows during recovery forced me to level up fast. Navigating filesystems, inspecting `journalctl` and `dmesg` logs, managing `systemd` services, configuring network interfaces, and troubleshooting permissions on the fly turned **Linux CLI commands** from something I memorized for class into second nature.

### Turning Outages into Confidence
Nothing teaches systems administration faster than fixing a broken production server under pressure. Surviving the diskless crash—and coming out the other side with a cleaner network setup and newly deployed self-hosted tools—bridged the gap between student theory and real IT infrastructure engineering.