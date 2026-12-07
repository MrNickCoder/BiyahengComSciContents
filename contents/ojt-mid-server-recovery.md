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
coverImage: /images/arcane.jpg
---

```terminal
Welcome to Ubuntu 24.04.5 LTS (GNU/Linux 7.0.0-44-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro
Last login: Mon Dec  7 20:25:36 2026 from 10.0.0.3
anonsystems@anonsystems:~$ ls -lh /docker
total 48K
drwxrwxr-x 11 anonsystems anonsystems 4.0K Dec  6 23:50 ai
drwxrwxr-x  2 anonsystems anonsystems 4.0K Nov 25 15:05 assets
drwxrwxr-x  8 anonsystems anonsystems 4.0K Dec  2 14:35 core-infra
drwxrwxr-x  8 anonsystems anonsystems 4.0K Nov 23 08:59 databases
drwxrwxr-x  5 anonsystems anonsystems 4.0K Nov 23 11:01 development
drwxrwxr-x  2 anonsystems anonsystems 4.0K Dec  7 00:07 env
drwxrwxr-x 12 anonsystems anonsystems 4.0K Nov 25 13:48 mail
drwxrwxr-x  3 anonsystems anonsystems 4.0K Nov 25 10:18 network-services
drwxrwxr-x  5 anonsystems anonsystems 4.0K Nov 12 13:07 nextcloud
-rwxrwxr-x  1 anonsystems anonsystems 1.1K Nov 24 02:01 stack-development.yaml
-rwxrwxr-x  1 anonsystems anonsystems 6.6K Nov 24 01:55 stack-nextcloud.yaml
anonsystems@anonsystems:~$ ls -lh /etc/netplan
total 4.0K
-rw------- 1 root root 224 Nov 22 14:43 01-network-manager-all.yaml
anonsystems@anonsystems:~$
```

By the midpoint of my **On-the-Job Training (OJT)**, daily maintenance turned into real production crisis management. Right in the middle of operations, the company's **diskless boot server crashed** and began throwing critical network boot errors—bringing terminal workstations to a standstill. Jumping into the troubleshooting and recovery process became the biggest turning point of my internship.

### Diagnosing and Rebuilding the Diskless Server
When a diskless environment goes down, every terminal loses its lifeline to the operating system. Working through the logs and boot sequence errors, I helped bring the infrastructure back online from the ground up:

* **Static IP Allocation:** Configured dedicated static IP addresses across the server and critical network nodes to eliminate DHCP lease conflicts and keep netboot routing predictable.
* **Diskless Server Re-setup:** Rebuilt and reconfigured the network boot services, restoring clean OS image delivery so every workstation terminal could boot reliably over LAN again.
* **Service Verification:** Tested concurrent terminal boots to ensure stability under normal office load without packet drops or mount timeouts.

![Self-Hosted Services Architecture](/images/arcane.jpg)

### Deploying Self-Hosted Services
Once the core boot infrastructure was stabilized, my responsibilities expanded into deploying and maintaining internal **self-hosted services**. Running services on-premises gave the team full control over internal tools, file sharing, and network utilities without relying on recurring third-party subscriptions.

### Mastering the Linux Command Line
Living inside SSH sessions and terminal windows during recovery forced me to level up fast. Navigating filesystems, inspecting `journalctl` and `dmesg` logs, managing `systemd` services, configuring network interfaces, and troubleshooting permissions on the fly turned **Linux CLI commands** from something I memorized for class into second nature.

### Turning Outages into Confidence
Nothing teaches systems administration faster than fixing a broken production server under pressure. Surviving the diskless crash—and coming out the other side with a cleaner network setup and newly deployed self-hosted tools—bridged the gap between student theory and real IT infrastructure engineering.