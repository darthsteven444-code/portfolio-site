---
title: "a 10 gig link between two boxes, no switch"
description: "copies between my workstation and my NAS were stuck at gigabit speed. two used 10G cards and one cable later, the big transfers have a lane of their own."
date: 2026-12-09
category: "infrastructure"
tags: ["networking", "10GbE", "NFS", "Proxmox", "TrueNAS"]
status: "Live"
duration: "One evening"
stack: ["Mellanox 10GbE", "Proxmox", "Linux bridge", "TrueNAS SCALE", "NFS"]
outcome: "Measured 9.36 Gbit/s between my workstation and the NAS over the new link, against 941 Mbit/s over the regular network. About ten times faster."
skills: ["Networking", "Storage", "Proxmox networking", "NFS", "Capacity planning"]
---

## the problem

Gigabit tops out around 110 MB/s in real life. My NAS holds about 6 TiB.

Do the math on that. One terabyte is about two and a half hours. The whole pool is more than half a day. Every big copy between my workstation and the NAS turned into a "start it and go to bed" job.

## why no switch

Only two machines actually need the speed: my workstation, and the main Proxmox server where the NAS VM lives. A 10G switch costs more than both cards put together, and I'd be paying for ports nothing would plug into.

So I skipped it. Two used Mellanox 10G cards, one in each machine, and one cable between them. Datacenters get rid of these cards by the box, which is why they're cheap.

## how it's wired

- The link gets its own small private subnet. It isn't one of my VLANs and it doesn't route anywhere. No gateway, no DHCP, both ends set by hand.
- On the Proxmox side the card goes into its own bridge, separate from the bridges my VLANs ride on.
- The NAS VM gets a second virtual network card on that bridge. It keeps its normal address for everything else and picks up a second one that only exists on the fast link.
- The NFS shares allow that subnet, so the workstation can mount them over the fast path.

## the part I had to think about

The NAS has two addresses now. A mount that uses its hostname goes wherever that name resolves, and that's the regular network. The fast link only gets used when you point at it on purpose.

So the mounts on my workstation use the fast address, not the name. It's an easy thing to get wrong and the only symptom is that nothing got faster.

## the numbers

I tested it with iperf3, ten seconds each way, from my workstation to the NAS.

| path | speed |
|---|---|
| regular network | 941 Mbit/s |
| 10G link | 9.36 Gbit/s |

That's the network going about ten times faster. The math on a terabyte goes from about two and a half hours to about a quarter of an hour, as far as the wire is concerned.

The honest catch: the pool on the other end is four spinning disks, and four spinning disks can't keep up with 9.36 Gbit/s. So a real copy now runs as fast as the disks can go, not as fast as the cable can go. That's still the point. The network isn't what I'm waiting on anymore.

## things worth keeping

Buy the switch when you have three things that need the speed, not two.

A faster path only helps traffic that actually takes it. Check which interface the bytes are crossing before you call it done.

Keeping the link off every VLAN and out of routing means storage traffic is the only thing that will ever be on it.
