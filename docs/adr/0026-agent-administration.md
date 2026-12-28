---
title: "ADR 0026 : Un agent d'administration (Claude Code) piloté à distance, qui propose avant d'agir"
description: Une petite VM dédiée fait tourner Claude Code avec les outils du poste d'administration ; l'administrateur lui parle depuis claude.ai ou son téléphone par Remote Control, sans VPN ni port ouvert, et valide chaque action.
date: 2026-12-27
status: accepté
tags: [ia, administration, securite, ansible]
---

# ADR 0026 : Un agent d'administration (Claude Code) piloté à distance, qui propose avant d'agir

## Contexte

Le homelab est administré depuis un seul poste, par le VPN, avec Claude Code comme assistant
([L'IA dans ce projet](/ia/)). En décembre 2026, les certificats publics ont expiré deux jours sans que personne
le voie à temps : les alertes partaient bien, mais l'administrateur n'était pas devant son poste, et rien ne
pouvait être corrigé sans lui. L'administrateur veut garder la main sur chaque changement tout en pouvant traiter un
problème depuis son téléphone, sans monter le VPN.

## Options envisagées

1. **Rester sur le poste d'administration** : aucun nouveau risque, mais rien ne bouge quand le poste est éteint.
2. **Page de discussion maison exposée derrière le WAF et le SSO** : accessible partout, mais une porte
   d'administration de plus sur Internet, et du code à maintenir.
3. **Claude Code sur une VM dédiée, piloté par Remote Control** : la session tourne en permanence dans le homelab et
   se pilote depuis claude.ai ou l'appli Claude ; la VM n'ouvre aucun port, elle se connecte vers l'extérieur.

## Décision

Option 3, sur une petite VM dédiée (2 Go, prise sur la mémoire d'une VM retirée), dans sa propre zone réseau :

- **Accès** : les mêmes que le poste d'administration par le VPN (SSH, HTTPS des outils internes, API de Proxmox
  et d'OPNsense), avec une clé SSH propre à l'agent, acceptée sur chaque machine **depuis l'adresse de la VM
  seulement**. Sortie Internet en HTTPS seulement (Anthropic, GitHub, paquets).
- **Il propose, l'administrateur valide** : toute action qui modifie quelque chose demande une autorisation dans la
  conversation ; à distance, Claude Code ne permet pas de contourner les autorisations. Les règles de la maison
  (aucune suppression sans accord explicite, rien de privé dans le dépôt public, documentation à jour) sont dans les
  consignes de l'agent.
- **Bilan quotidien** : chaque matin, l'agent lit l'état du homelab avec un relevé en lecture seule (seule commande
  qu'il peut lancer seul) et envoie ses constats et propositions par ntfy ; l'administrateur répond dans la
  conversation.
- **Secrets** : copiés par l'administrateur depuis son poste par SSH (clé age de SOPS, jetons d'OpenTofu) ; l'agent ne
  les lit pas directement (règle d'autorisation) et ne les affiche jamais. Le dépôt est synchronisé par GitHub, avec
  un jeton à grain fin limité aux deux dépôts.

## Conséquences

- Un problème peut être traité depuis le téléphone, et l'agent signale ce qui dérive avant qu'une alerte ne tombe.
- **Nouveau risque** : le compte Claude de l'administrateur donne la main sur le homelab. Parades : double
  authentification sur le compte, option « appareils de confiance » de Remote Control, validation humaine de chaque
  action, accès SSH limités à l'adresse de la VM, journaux de la VM centralisés comme les autres.
- La session et le bilan consomment l'abonnement Claude de l'administrateur (un bilan par jour, peu coûteux).
- En mode serveur, Claude Code s'arrête après une dizaine de minutes sans réseau : un lanceur le relance.

## Complément du 28/12/2026 : un second agent, Codex

À la demande de l'administrateur, Codex CLI (OpenAI) est installé sur la même VM et sous le même compte, avec le même
périmètre. Il se pilote depuis l'appli ChatGPT (`codex remote-control`, encore expérimental sous Linux). Ses garde-fous
sont imposés par un fichier système qu'il ne peut pas modifier (`/etc/codex/requirements.toml`) : bac à sable en lecture
seule et sans réseau, accord humain pour en sortir, secrets et clés illisibles dans le bac à sable. Limite : une commande
approuvée s'exécute hors du bac à sable, avec tous les droits de l'agent. Le compte ChatGPT de l'administrateur donne
donc lui aussi la main sur le homelab : double authentification requise.
