---
title: "bringing my pwnagotchi back from a dead sd card"
description: "a Raspberry Pi wifi auditing gadget I needed to point at the right network. a script that quit without saying why, a corrupted card, a full reflash, and a lot of USB troubleshooting later, it's back."
date: 2026-12-12
category: "security and monitoring"
tags: ["Raspberry Pi", "wireless security", "Linux", "USB networking", "troubleshooting"]
status: "Running, reachable from anywhere over my tailnet"
duration: "One long night in December"
stack: ["Raspberry Pi Zero 2 W", "Pwnagotchi (jayofelony 64 bit)", "Waveshare e-ink display", "bettercap", "dd", "tcpdump", "Tailscale"]
outcome: "Backed up the config, reflashed a corrupted card, found the USB link problem with tcpdump instead of guessing, and kept my own networks out of the public pwnagotchi grid."
skills: ["Linux", "Embedded devices", "Wireless security", "USB networking", "Packet capture", "Backup before change"]
---

## what it is

A pwnagotchi is a Raspberry Pi Zero with a little e-ink screen and a face. It watches wifi traffic and collects WPA handshakes, which is how I'm learning how wifi authentication actually works instead of just memorizing it for a test.

## the problem

It needed to join the right home network, and it kept showing a different one. Easy fix, I thought: pull the SD card, put it in my workstation, edit the config, done.

## the script that quit without saying why

I wrote a script to do the edit. It stopped halfway and printed nothing.

The cause is a classic bash trap. The script ran with `set -e`, which stops on any failed command. One step used `grep` to look through a wifi scan, the scan came back empty, and `grep` returns a failure code when it finds nothing. So the script did exactly what I told it to: it stopped. It just didn't say why.

The lesson: with `set -e`, anything that can fairly come back empty needs to be handled on purpose, or the script dies in silence.

## the card was the real problem

Looking at the card by hand showed the bigger issue. The system partition was damaged. Editing one file wasn't going to fix that.

So I rebuilt it, in this order:

1. **Backed up the config first.** The name, the plugins, the settings. Five seconds of copying saves an hour of rebuilding from memory.
2. **Downloaded the 64 bit image.**
3. **Flashed it with `dd`,** behind a prompt where I have to type a word to confirm. `dd` will erase whatever disk you point it at, no questions asked, so I make it ask.
4. **Put the saved config back.**

## talking to it over USB

The Pi Zero can act like a network card when you plug it into a computer. Getting that link up took three tries:

- **Wrong port.** The Zero has two micro USB ports. One is power only. The other carries data. I was in the power one.
- **Wrong cable.** Moved ports and still nothing. Turns out the cable was charge only, with no data wires inside. Swapped it.
- **No address on my side.** The link came up, but pings still failed. Instead of guessing, I ran `tcpdump` on the new interface and watched what the Pi was actually sending. It was talking from its default address, and my workstation had no address on that network to answer from. I added one, and it answered.

That last one is the habit I want to keep. Watch the traffic before you change things.

## using it

It runs a small web page for its settings. I use that to set which networks to ignore, and I added mine to both the whitelist and the grid exclude list. The pwnagotchi grid is a public map people upload to, and I don't want my own networks on it.

It lives plugged into my workstation. When I'm not home, I reach the web page through an SSH tunnel over my Tailscale network from my laptop. Nothing is exposed to the internet.

One small leftover: its clock is off, because there's no time server it can reach over USB. It doesn't break anything, it just makes the logs harder to read. That's next on the list.

## things worth keeping

Back up before you rebuild. Every time.

`set -e` stops on empty results too. Plan for it.

Check the cable and the port before you blame the software.

When a link is up and nothing answers, capture the traffic and look.
