---
title: "giving my lab a memory"
description: "my notes were scattered across chats, terminals and my own head. now the whole lab lives in a markdown vault on a git server I run, and the AI tools I use read it before they answer, with one rule I had to add after one of them made something up."
date: 2026-12-11
category: "infrastructure"
tags: ["documentation", "Forgejo", "Obsidian", "git", "AI", "self-hosting"]
status: "Live, the reference library rebuilds itself every week"
duration: "A few nights in December"
stack: ["Forgejo", "Obsidian", "Git", "Python", "systemd timers", "Hermes Agent", "Claude Code"]
outcome: "112 notes covering every host, service and runbook, a 10,807 note security reference library that rebuilds itself weekly, and local AI tools that answer from my real docs instead of guessing."
skills: ["Documentation", "Git administration", "Self-hosting", "Python", "Automation", "AI tooling"]
---

## the problem

I kept solving the same problem twice.

The answer from last time was in an old chat, or my shell history, or my head at 1am. None of those are places you can search three months later. The lab had gotten big enough that I couldn't keep it all in my head anymore, and I'd stopped pretending I could.

## a git server of my own

First I needed somewhere to put it that I trust. I run Forgejo, a self-hosted git server, in a small container on my second Proxmox box. It's only reachable over my tailnet, nothing about it faces the internet.

Two private repos live on it. One is the lab. The other is personal notes, kept completely separate so the two never mix.

## the vault

The lab repo is an Obsidian vault, which is just a folder of markdown files that link to each other. It's split into hosts, services, runbooks, study notes and projects. 112 notes right now.

Every host has a page. Every service has a page. Every runbook has the commands I actually ran, not the ones I meant to run. There's a backlog note for what's still open, and a read only audit script that re-checks the lab and tells me what drifted.

Because it's git, every change has a history. I can see when a decision changed and why.

## the reference library

The second repo is generated, not written. A Python script pulls three public security references, MITRE ATT&CK, LOLBAS and GTFOBins, and turns them into 10,807 linked markdown notes. A systemd timer rebuilds it every Sunday morning.

The first version had a dumb problem. The ATT&CK notes came out in a slightly different order every run, so git thought thousands of files changed every week when nothing had. The fix was pinning Python's hash seed so the output comes out in the same order every time. Generated files have to be repeatable or version control just turns into noise.

## pointing the AI at it

At the root of the vault is an operating manual. It has a map of my machines, how I want commands written, the gotchas I've already been burned by, and what never goes in the vault.

Two AI tools read it before they answer anything about the lab: Hermes Agent running local models on my own GPU, and Claude Code. Both are blocked from reading my personal vault, my SSH keys and the file where my local agent keeps its secrets.

## the time it made something up

The first real test, I asked Hermes about my CCNA study plan. It answered from the right note and got the facts right, then told me which labs I'd already built.

I hadn't built them. That note had a column of lab ideas, and it read the ideas as finished work.

So I fixed both sides. The column is now labeled "lab idea (not built yet)", and the manual has a new rule: a plan, an idea or an unchecked box is not a fact. If it isn't confirmed somewhere, say it's a plan.

## what never goes in

No passwords, no tokens, no keys. The vault says where a secret lives, never the secret itself. If the whole repo leaked tomorrow, nobody gets into anything.

## things worth keeping

If you solved it once, write it down where you'll look next time.

An AI reading your docs is only as honest as your docs. Label plans as plans.

Anything a script generates has to come out the same way every run, or git can't tell you what actually changed.
