---
title: "A graphics card, fewer services, and two agents"
description: From October to December, a graphics card for photos and videos, a lighter platform, certificates expired at Christmas, and administration agents that propose before acting.
date: 2026-12-28
tags: [journal, gpu, sobriety, certificates, ai, monitoring]
---

# A graphics card, fewer services, and two agents

## A graphics card for the photos

A GeForce GTX 1050 joined the server on 19/10. Handed over whole to the applications VM, it handles photo recognition
and video conversion, which used to saturate the processor during imports
([ADR 0024](../adr/0024-carte-graphique.md)).

## More reliable logs and WAF

- Some machines could no longer send their logs: the log server accepted only four senders at a time. It now has one
  slot per machine, and an alert points out any machine that goes quiet.
- The WAF's scheduler got stuck on backup nights, when the disk is under heavy load. A timer restarts it.
- CrowdSec was queried on every request and did not always answer in time. The WAF now keeps its decisions in memory.

The vulnerability watch did its job too: several services it flagged in October were updated through the code.

## Fewer services, more memory

On 13/11, NetBox and Semaphore were removed: they demonstrated a practice more than they served a need. Every VM was
resized to its measured consumption. The WAF stays at 2 GB: the increase to 3 GB considered in September was not
adopted ([ADR 0025](../adr/0025-allegement-memoire.md)).

## Christmas without certificates

From 25 to 27/12, the services were unreachable: expired certificates, renewals broken for weeks and alerts that went
unnoticed. The details are in the [post-mortem of 25/12](../postmortems/2026-12-25-certificats-expires.md).

## Two agents that propose before acting

That outage showed the need to act without the admin workstation. A small VM now hosts Claude Code, then Codex, both
driven from the phone. A report arrives every morning; every change waits for approval
([ADR 0026](../adr/0026-agent-administration.md)).

## A killed process now sends a notification

The last decision pending from the [post-mortem of 12/10](../postmortems/2026-10-12-waf-memoire-disque-plein.md): a
process killed for lack of memory sends a notification, instead of only showing on the dashboard.
