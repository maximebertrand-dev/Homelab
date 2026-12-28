---
title: "Une carte graphique, moins de services, et deux agents"
description: D'octobre à décembre, une carte graphique pour les photos et les vidéos, une plateforme allégée, des certificats expirés à Noël et des agents d'administration qui proposent avant d'agir.
date: 2026-12-28
tags: [journal, gpu, sobriete, certificats, ia, supervision]
---

# Une carte graphique, moins de services, et deux agents

## Une carte graphique pour les photos

Une GeForce GTX 1050 a rejoint le serveur le 19/10. Confiée en entier à la VM des applications, elle fait la
reconnaissance des photos et la conversion des vidéos, qui saturaient le processeur pendant les imports
([ADR 0024](../adr/0024-carte-graphique.md)).

## Des journaux et un WAF plus fiables

- Certaines machines n'arrivaient plus à envoyer leurs journaux : le serveur de journaux n'acceptait que quatre
  envois à la fois. Il a maintenant une place par machine, et une alerte signale celle qui se tait.
- Le planificateur du WAF se bloquait les nuits de sauvegarde, quand le disque est très sollicité. Une minuterie
  le relance.
- CrowdSec était interrogé à chaque requête et ne répondait pas toujours à temps. Le WAF garde désormais ses
  décisions en mémoire.

La veille des failles a aussi fait son travail : plusieurs services signalés en octobre ont été mis à jour par le code.

## Moins de services, plus de mémoire

Le 13/11, NetBox et Semaphore ont été retirés : ils montraient une pratique plus qu'ils ne servaient. Chaque VM a été
redimensionnée sur sa consommation mesurée. Le WAF reste à 2 Go : la hausse à 3 Go envisagée en septembre n'a pas été
retenue ([ADR 0025](../adr/0025-allegement-memoire.md)).

## Noël sans certificats

Du 25 au 27/12, les services étaient inaccessibles : certificats expirés, renouvellements en panne depuis des
semaines et alertes passées inaperçues. Le détail est dans le
[post-mortem du 25/12](../postmortems/2026-12-25-certificats-expires.md).

## Deux agents qui proposent avant d'agir

Cette panne a montré qu'il fallait pouvoir agir sans le poste d'administration. Une petite VM héberge désormais
Claude Code, puis Codex, pilotés depuis le téléphone. Un bilan arrive chaque matin ; toute modification attend une
validation ([ADR 0026](../adr/0026-agent-administration.md)).

## Un processus tué prévient maintenant

Dernière décision en suspens du [post-mortem du 12/10](../postmortems/2026-10-12-waf-memoire-disque-plein.md) : un
processus tué faute de mémoire envoie une notification, au lieu de s'afficher seulement sur le tableau de bord.
