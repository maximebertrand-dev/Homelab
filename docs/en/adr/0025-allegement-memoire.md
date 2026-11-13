---
title: "ADR 0025: Slimming the platform to give memory back to useful services"
description: NetBox and Semaphore are removed, each VM is sized on its measured use, and a VM that only works at night is only powered on at night; the freed memory goes to the applications and the disk cache.
date: 2026-11-13
status: accepté
tags: [proxmox, memory, sobriety, ansible]
---

# ADR 0025: Slimming the platform to give memory back to useful services

## Context

The single server ([ADR 0010](0010-serveur-unique.md)) has 32 GB of memory. In November 2026, the VMs reserved
25.6 GB for about 12 GB actually used: without a balloon driver (impossible for the VM that receives the graphics
card, and useless for those whose memory is shared through virtiofs), each VM keeps its whole reservation. Result:
the compressed fallback memory (zram) was full, the ZFS disk cache had dropped to 2 GiB out of 4, and reading large
files stuttered.

Several services had been added to show a practice more than to use it every day: NetBox (source of truth,
duplicating OpenTofu and the documentation) and Semaphore (running playbooks, little used: deployments start from
the admin workstation).

## Options considered

1. **Add memory** (two free slots): the real long-term fix, but a purchase; it does not remove the need to tidy up.
2. **Memory ballooning and KSM**: little gain here, the graphics card and the virtiofs shares pin the memory.
3. **Remove what is superfluous and size on measurements**: each VM according to its 7-day peak, with more headroom
   for what the family uses.

## Decision

Option 3, while waiting for option 1:

- **NetBox and Semaphore are removed.** The internal tools VM only keeps the internal proxy (0.75 GB instead of
  2.5). Playbooks run from the admin workstation; fleet updates and member announcements remain playbooks
  ([ADR 0023](0023-mises-a-jour-et-veille.md)). Semaphore's SSH key is revoked on every machine
  (`common_cles_retirees`) and its vault access (AppRole) deleted; the OpenBao vault stays, for administrators
  ([ADR 0016](0016-coffre-openbao.md)).
- **Each VM is sized on its measured use** (7-day peak), the freed memory going to the applications VM and the
  disk cache.
- **A VM that only works at night is only powered on at night**: the hypervisor starts it at a fixed time
  (`hyperviseur_allumages`), it powers itself off once its job is done. With no autostart and stopped, monitoring
  treats it as "intentionally off": no `MachineInjoignable` alert, no error on the NOC.

## Consequences

- About 5 GB given back to the host during the day, and 3 GB more while the night VM is off.
- The infrastructure's source of truth is OpenTofu again (machines, network, firewall) plus the documentation; there
  is no synchronisation to maintain any more.
- No web interface to run Ansible any more: deploying needs the admin workstation (and the VPN).
- This decision supersedes [ADR 0015](0015-semaphore-ansible.md). Adding memory is still planned; it will also make
  room for the password manager under consideration.
