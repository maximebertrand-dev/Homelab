---
title: "Runbook: updating the fleet"
description: Announce a maintenance, update the machines right away or at a given time, check the result.
tags: [updates, maintenance, ansible]
---

# Runbook: updating the fleet

**When to use it:** an alert from the watch (`PaquetsSecuriteEnAttente`, `PaquetsProxmoxEnAttente`,
`RedemarrageEnAttente`) or regular maintenance.
**Estimated time:** a few minutes to schedule; the window lasts 5 minutes per machine, plus a 45-minute margin.
**Prerequisites:** VPN and admin workstation, or the administration agent
([ADR 0026](../adr/0026-agent-administration.md)).

The playbook installs packages, pulls the Docker images again **at the same version** and restarts the VMs that need
it. A change of application version always goes through the code and a deployment
([ADR 0023](../adr/0023-mises-a-jour-et-veille.md)).

## Steps

In the commands, `<inventory>` stands for the private inventory.

1. **Review the announcement** to the members: with `envoi=apercu` (preview), nothing is sent.

   ```bash
   ansible-playbook -i <inventory> playbooks/annoncer.yml -e type=maintenance \
     -e 'titre="Mise à jour du serveur"' -e 'debut="2027-01-10 22:00"' -e 'fin="2027-01-10 23:30"' \
     -e 'message="Photos et drive indisponibles quelques minutes."' -e envoi=apercu
   ```

2. **Publish the announcement**: the same command without `-e envoi=apercu` (an email to everyone and a banner on the
   home page).
3. **Schedule the update** at the announced time (Paris time). Each machine arms its own timer: the VPN is no longer
   needed afterwards. The machines go one after the other, and alerts are silenced during the window.

   ```bash
   ansible-playbook -i <inventory> playbooks/mises-a-jour.yml -e 'quand="2027-01-10 22:00"'
   ```

Other uses of the same playbook:

| Need | Options |
|---|---|
| One machine right away, log on screen | `-e quand=maintenant --limit web01` |
| More time between machines (5 minutes by default) | `-e pas=10` |
| Include the hypervisor | `-e hyperviseur=oui`: packages only, **never restarted automatically** |

If the hypervisor is waiting for a restart, plan a dedicated maintenance: every VM stops with it. The firewall is
updated by hand, in its own interface.

## Verification

- On each machine, `journalctl -u mise-a-jour` ends with a report showing "statut 1" (success). With
  `quand=maintenant`, that report appears in Ansible's output.
- No `MiseAJourEchouee` alert after the window; `PaquetsSecuriteEnAttente` and `RedemarrageEnAttente` clear.
- The NOC is green.

## Rolling back

- **Before the scheduled time**: `-e quand=annuler` removes the timers and the silence. Tell the members with
  `annoncer.yml` (`type=info`).
- **A machine that failed**: read its log, fix, then run again with `-e quand=maintenant --limit <machine>`.
- **A VM that does not come back**: restore it from last night's backup ([backup runbook](sauvegardes.md)).
