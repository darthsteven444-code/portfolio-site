---
title: "a free kubernetes cluster in the cloud, until oracle took it back"
description: "I built a second Kubernetes cluster on Oracle's free tier with Terraform, wired it back into my homelab for metrics, logs, security alerts and offsite backups, served this site from both at once, and then lost it."
date: 2026-12-12
category: "cloud and delivery"
tags: ["Oracle Cloud", "Kubernetes", "Terraform", "hybrid cloud", "observability", "disaster recovery"]
status: "Cluster reclaimed by Oracle, a retry script is still trying to get it back"
duration: "Built over three days in August, lost in the fall"
stack: ["Oracle Cloud Always Free", "OKE", "Terraform", "k3s", "Tailscale", "Prometheus", "Grafana Alloy", "Loki", "Wazuh", "Velero", "Cloudflare Tunnel", "GitHub Actions"]
outcome: "Ran a real managed Kubernetes cluster for $0, connected it to my homelab monitoring, SIEM and backups, and served this site from two clusters at once until the free capacity was taken back."
skills: ["Infrastructure as code", "Managed Kubernetes", "Hybrid networking", "Observability", "Offsite backups", "Troubleshooting"]
---

## the idea

Everything in my lab lives in one house. If I'm going to apply for jobs that mention cloud, I wanted to have actually run something in one, not just read about it.

The catch: I'm a student, so the budget was zero. Oracle's free tier lets you run two small ARM servers forever, and their managed Kubernetes service has a free control plane. Two nodes at 1 CPU and 6 GB each is exactly the free cap, so that's what I built.

## building it with terraform

No clicking around in the console. The whole thing is a Terraform module: the network, the permissions, the cluster and the node pool. If it's in code, I can tear it down and build it again the same way.

It took a few tries. These are the ones that cost me time:

- **The cluster needs its own permission.** Being the account admin isn't enough. Oracle's Kubernetes service needs a policy that lets *it* manage resources, and on a brand new account that policy doesn't exist. I create it first, wait a minute for it to spread, then build everything else.
- **The lookups went blank mid build.** The data sources that pick the Kubernetes version and node image would sometimes return nothing while the cluster was still being created, which broke the whole run. I stopped auto discovering and pinned both.
- **Load balancer subnets can't hold nodes.** Oracle won't put worker nodes in a subnet that's also set aside for load balancers. The fix was a second subnet just for the workers.
- **"Forbidden" right after it came up.** kubectl said I didn't have permission to list my own nodes. I did. Oracle just needs a few minutes to sync permissions after a new cluster comes up. Waiting fixed it.

That last one is the kind of thing that eats an hour if you start changing things instead of checking what you have.

## same kubernetes, different cluster

My homelab runs k3s. Oracle runs its own managed setup. Same Kubernetes version, same kubectl, and they still behave differently:

| | homelab (k3s) | oracle (OKE) |
|---|---|---|
| control plane | a node I can SSH into | hidden, Oracle runs it |
| container runtime | containerd | cri-o |
| storage | local path on the node | block volumes that can move |
| LoadBalancer service | faked with pods on host ports | a real cloud load balancer (that costs money) |
| ingress | Traefik included | nothing included |

The runtime difference bit me right away. My manifests used short image names like `prom/prometheus`. k3s quietly assumes Docker Hub. Oracle's runtime refuses to guess and errors out. Writing out the full registry name fixed it, but it means the same YAML isn't automatically portable between the two.

## the finding that mattered

The storage row is the one I'll remember.

Earlier this year one of my k3s nodes went down and took my SIEM manager with it. Kubernetes didn't move it to a healthy node, and I didn't understand why at the time. This build answered it: k3s's default storage keeps a pod's data on the node's own disk, so the pod is pinned to that node. If the node dies, the pod waits for it.

Oracle's block storage detaches from a dead node and reattaches to a healthy one, so the same pod could have moved. Same Kubernetes, same manifests, completely different behavior when something breaks. I only figured that out because I had a real outage to compare against.

## wiring it back home

A second cluster isn't worth much if I can't see it. So I connected it to everything the homelab already runs:

- **Networking.** Both cloud nodes joined my Tailscale network, so they reach my homelab without opening anything to the internet.
- **Metrics.** A Prometheus agent on the cloud side sends its metrics home to my Prometheus. Grafana can now filter by cluster.
- **Logs.** Grafana Alloy ships the cloud pods' logs to my Loki. It reads them through the Kubernetes API, so one copy covers both nodes and doesn't need privileged access to the host.
- **Security.** Wazuh agents went on both cloud nodes, so they report to the same SIEM as the rest of the lab.
- **Offsite backups.** Velero got a second backup location in Oracle's object storage. That's the "1 offsite" in 3-2-1, for free.

The backups had the best gotcha. The first try failed with a "signature does not match" error that reads like a bad password. It wasn't. Velero sends a checksum header that Oracle's storage doesn't accept. Turning that header off fixed it. Error messages tell you where it failed, not always why.

## serving this site from both

The site's image was built for regular Intel and AMD servers only, and the cloud nodes are ARM. So I changed the CI pipeline to build for both. Then I put a second Cloudflare tunnel connector inside the cloud cluster, joined to the same tunnel as the homelab.

That made it active active, not a standby. Cloudflare spreads visitors across both, so for a while about half the people reading this site were served from Phoenix. Which also means every release had to go to both clusters, or people would get different versions depending on which side they landed on.

## then oracle took it back

In the fall the free capacity got reclaimed and the cluster was gone. Free tier means free when they have room.

I tried making a second account to rebuild. Oracle didn't allow it, so the original account is the only way back. Now a script on my lab box keeps running Terraform and rotating through Oracle's data centers. Hundreds of attempts so far, almost all coming back "Out of host capacity."

Even the retry script had a bug in it, just not in the script. It kept timing out, and the cause was my own firewall. A rule I'd added to block encrypted DNS servers had Oracle's API addresses on its block list. An exception above that rule fixed it. Then I cut the request down to a single node to improve the odds.

## things worth keeping

Free tier is great for learning and bad for anything you need tomorrow.

Write it in Terraform. When it disappears, the code is still there.

Two clusters running the same Kubernetes can still fail differently. Know which storage you're on.

Read the whole error, then check the boring stuff, like your own firewall.
