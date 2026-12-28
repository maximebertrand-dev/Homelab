---
title: "ADR 0026: A remotely driven administration agent (Claude Code) that proposes before acting"
description: A small dedicated VM runs Claude Code with the admin workstation's tools; the administrator talks to it from claude.ai or a phone through Remote Control, with no VPN and no open port, and approves every action.
date: 2026-12-27
status: accepted
tags: [ai, administration, security, ansible]
---

# ADR 0026: A remotely driven administration agent (Claude Code) that proposes before acting

## Context

The homelab is administered from a single workstation, over the VPN, with Claude Code as an assistant
([AI in this project](/en/ia/)). In December 2026 the public certificates expired for two days before anyone noticed
in time: the alerts did go out, but the administrator was away from the workstation, and nothing could be fixed
without it. The administrator wants to keep control over every change while being able to handle a problem from a
phone, without bringing up the VPN.

## Options considered

1. **Stay on the admin workstation**: no new risk, but nothing moves while the workstation is off.
2. **A home-made chat page exposed behind the WAF and SSO**: reachable anywhere, but one more administration door on
   the Internet, and more code to maintain.
3. **Claude Code on a dedicated VM, driven through Remote Control**: the session runs permanently inside the homelab
   and is driven from claude.ai or the Claude app; the VM opens no port, it only connects outwards.

## Decision

Option 3, on a small dedicated VM (2 GB, taken from the memory of a retired VM), in its own network zone:

- **Access**: the same as the admin workstation over the VPN (SSH, HTTPS of the internal tools, Proxmox and OPNsense
  APIs), with an SSH key of its own, accepted on each machine **from the VM's address only**. Internet egress over
  HTTPS only (Anthropic, GitHub, packages).
- **It proposes, the administrator approves**: any action that changes something asks for permission in the
  conversation; remotely, Claude Code offers no way to bypass permissions. The house rules (no deletion without
  explicit approval, nothing private in the public repository, documentation kept up to date) are in the agent's
  instructions.
- **Daily report**: every morning the agent reads the homelab's state with a read-only report (the only command it
  may run on its own) and sends its findings and proposals through ntfy; the administrator answers in the
  conversation.
- **Secrets**: copied by the administrator from the workstation over SSH (SOPS age key, OpenTofu tokens); the agent
  does not read them directly (permission rule) and never displays them. The repositories are synchronised through
  GitHub, with a fine-grained token limited to the two repositories.

## Consequences

- A problem can be handled from the phone, and the agent reports drift before an alert fires.
- **New risk**: the administrator's Claude account gives control over the homelab. Mitigations: two-factor
  authentication on the account, Remote Control's "trusted devices" option, human approval of every action, SSH
  access limited to the VM's address, the VM's logs centralised like the others.
- The session and the report use the administrator's Claude subscription (one report a day, cheap).
- In server mode, Claude Code stops after about ten minutes without network: a launcher restarts it.

## Addendum, 28 December 2026: a second agent, Codex

At the administrator's request, Codex CLI (OpenAI) is installed on the same VM and under the same account, with the
same scope. It is driven from the ChatGPT app (`codex remote-control`, still experimental on Linux). Its safeguards are
enforced by a system file it cannot modify (`/etc/codex/requirements.toml`): read-only sandbox without network, human
approval to leave it, secrets and keys unreadable inside the sandbox. Limit: an approved command runs outside the
sandbox, with all the agent's rights. The administrator's ChatGPT account therefore also gives control over the homelab:
two-factor authentication is required.
