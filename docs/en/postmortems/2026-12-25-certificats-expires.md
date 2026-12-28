---
title: "Post-mortem: public certificates expired for two days"
description: Two automatic renewals broken for different reasons, alerts sent but not seen; every service refused by browsers and apps from 25 to 27/12.
date: 2026-12-25
tags: [incident, certificates, waf, traefik, monitoring]
---

# Post-mortem: public certificates expired for two days

## Summary

| | |
|---|---|
| **Impact** | From 25/12 around 8 pm to 27/12 around 12:10 pm: browsers and apps refuse to connect (expired certificate) |
| **Services affected** | Photos, drive, sign-in portal, NOC, notifications (ntfy) and the other services published by the WAF; internal tools behind the internal proxy. No data lost |
| **Causes** | 1) WAF: certificates renewed but never reloaded, because of two removed sites; 2) internal proxy: DNS validation abandoned at the first refusal from a resolver |
| **Detection** | Alerts sent to the phone, not noticed; outage found by the administrator on 27/12 |

## Context

Certificates come from Let's Encrypt and renew by themselves, along two independent paths: HTTP validation on the WAF
(BunkerWeb, certbot) for the public sites, DNS validation on the internal proxy (Traefik, lego) for the internal
tools. Both were broken at the same time, each for its own reason.

## Timeline

| When | Event |
|---|---|
| November | Quad9, one of the two resolvers used for DNS validation, starts answering `REFUSED` to the home address |
| 13/11 | Two sites removed from the WAF; their certificates stay on the renewal list |
| From 13/11 | The WAF's renewal job ends in error every night |
| 30/11 | Alerts are no longer sent by email: phone (ntfy) and NOC only |
| Before 25/12 | Expiry alerts sent through ntfy, not noticed (sending dates not recorded) |
| 25/12 ≈ 8 pm | Certificates expired: start of the outage (exact time for each certificate not recorded) |
| 27/12 | Outage found by the administrator |
| 27/12 11:15 am | Fix committed to the repository, then deployed |
| 27/12 ≈ 12:10 pm | Services back |

## Root causes

**The WAF.** certbot did renew the certificates of the live sites, but failed every night on those of the two removed
sites. A single error is enough to fail the whole job, and BunkerWeb then reloads no certificate at all: the new ones
were on disk, the old ones were still being served.

**The internal proxy.** DNS validation queried two resolvers, Cloudflare and Quad9. lego stops at the first refusal:
the second resolver, added as a backup, had become one more point of failure.

**Detection.** The rules existed (warning below 14 days, critical below 5 days) and the alerts were sent. Since emails
had been turned off, critical alerts only arrived through ntfy, and nobody saw them. ntfy is itself published by the
WAF: once its certificate had expired, the phone app could probably no longer receive the reminders (a deduction, not
verified).

## What went well / less well

- **Well**: monitoring measured the certificate actually served, not the one on disk, so the WAF's gap was visible.
- **Less well**: a job failing every night for weeks with no alert of its own; a single channel for critical alerts,
  which depends on the service being monitored; no way to fix anything without the admin workstation.

## Corrective actions

- [x] WAF: the certificates of removed sites are forgotten (`LETS_ENCRYPT_CLEAR_OLD_CERTS`). The eight certificates in
  service are valid until February 2027.
- [x] Internal proxy: Cloudflare's resolvers only, as Cloudflare hosts the zone. Certificate valid until 27/03/2027.
- [x] Administration agent: it reads the homelab's state every morning and is driven from the phone, without a VPN
  ([ADR 0026](../adr/0026-agent-administration.md)).
- [ ] Alert when the certificate served is not the latest one renewed, without waiting for expiry to come close.
- [ ] Make monitoring's access to the WAF more reliable.
- [ ] Provide a second channel for critical alerts, independent of the WAF: decision pending (turn emails back on, or
  SMS, whose relay is written but not enabled).
