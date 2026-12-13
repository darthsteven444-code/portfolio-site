---
title: "the second box that ended up running half my lab"
description: "a used office PC started out as a spare. a few months later it runs my standby firewall, my monitoring, my backups, my git server and a kubernetes node, and my main server isn't the only thing holding the lab up anymore."
date: 2026-12-11
category: "infrastructure"
tags: ["Proxmox", "virtualization", "high availability", "migration", "Kubernetes"]
status: "Live, clustering the two hosts is next"
duration: "September to December, one piece at a time"
stack: ["Proxmox VE 9", "Lenovo ThinkCentre M75s", "LVM thin", "LXC", "k3s", "Proxmox Backup Server"]
outcome: "The standby firewall, monitoring, backups, git server, demo environment and a fourth Kubernetes node all run on a second host, so one dead server no longer takes all of it down."
skills: ["Virtualization", "Workload placement", "Migration planning", "High availability", "Storage", "Linux containers"]
---

## the problem

For most of this year everything ran on one Dell workstation. The firewall, the domain, the Kubernetes nodes, the monitoring, the backups. One power supply and one motherboard between me and the whole lab going dark at the same time.

## the box

A used Lenovo ThinkCentre M75s with a Ryzen 5 PRO. Small, quiet, cheap.

The hardware side has its own story. I found a bad RAM stick in it, flashed the BIOS and redid the thermal paste, and that's all on [the hardware bench page](/projects/hardware-bench/) and [the RAM hunt](/projects/ram-hunt/). The short version for this page: it got reinstalled clean on a 256 GB NVMe I pulled out of an old tablet, the original drive had bad sectors and got pulled, and it ended up with 32 GB of RAM plus a 750 GB drive and a 1 TB drive for VM storage.

## what moved, and why there

I didn't just move things to balance the load. Each one landed there for a reason.

- **The standby firewall.** Two firewalls on the same host only moves the single point of failure from the firewall to the host. The whole build is on [the CARP pair page](/projects/carp-pair/).
- **Monitoring.** Prometheus, Grafana and Alertmanager moved off a VM on the main server and into a container here. Which also means when the main server goes down, the thing that tells me it went down is still up.
- **The backup server.** Backups on the same box as the VMs they protect are only half a backup.
- **A fourth Kubernetes node.** The other three are VMs on the main server. With one here, the cluster isn't living entirely on one machine.
- **My git server**, the netboot server, and the demo environment: the practice domain controller, the domain joined desktop, the helpdesk, and the lab's Linux box I do most of my work from.

## how the moves went

Same pattern every time. Copy it over, boot it there, make sure it actually works, and only then delete the original. Never the other way around.

One didn't cooperate. The demo domain controller came over stuck in Windows automatic repair, and its backup failed the exact same way. I could have spent a night fighting a broken image. Instead I rebuilt it clean: Windows installed by hand, then the rename, the domain promotion and the rest done from the command line. Knowing when to stop repairing and start over is part of the job.

## the 1 TB drive

The newest piece. Before touching it I checked the model number in the same command that was about to wipe it, so if the drive letters had shifted since I last looked, the command would refuse instead of erasing the wrong disk. It's now a 927 GB thin pool for VMs.

## still to do

The two hosts aren't a Proxmox cluster yet. A two node cluster can't safely decide which side is alive when they lose sight of each other, so it needs a third vote first. That's the next piece.

## things worth keeping

Spreading things out is only half of it. Put each workload where its failure hurts least.

The thing that reports an outage shouldn't live on the box that's having one.

Copy, boot, verify, then delete. In that order, every time.
