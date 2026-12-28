---
title: "Post-mortem : les certificats publics expirés pendant deux jours"
description: Deux renouvellements automatiques en panne pour des raisons différentes, des alertes envoyées mais pas vues ; tous les services inaccessibles aux navigateurs et aux applications du 25 au 27/12.
date: 2026-12-25
tags: [incident, certificats, waf, traefik, supervision]
---

# Post-mortem : les certificats publics expirés pendant deux jours

## Résumé

| | |
|---|---|
| **Impact** | Du 25/12 vers 20 h au 27/12 vers 12 h 10 : navigateurs et applications refusent la connexion (certificat expiré) |
| **Services touchés** | Photos, drive, portail de connexion, NOC, notifications (ntfy) et autres services publiés par le WAF ; outils internes derrière le proxy interne. Aucune donnée perdue |
| **Causes** | 1) WAF : certificats renouvelés mais jamais rechargés, à cause de deux sites retirés ; 2) proxy interne : validation DNS abandonnée au premier refus d'un résolveur |
| **Détection** | Alertes envoyées sur le téléphone, pas remarquées ; panne constatée par l'administrateur le 27/12 |

## Contexte

Les certificats viennent de Let's Encrypt et se renouvellent seuls, par deux chemins indépendants : validation HTTP
sur le WAF (BunkerWeb, certbot) pour les sites publics, validation DNS sur le proxy interne (Traefik, lego) pour les
outils internes. Les deux étaient en panne en même temps, chacun pour sa raison.

## Chronologie

| Quand | Événement |
|---|---|
| Novembre | Quad9, l'un des deux résolveurs de la validation DNS, commence à répondre `REFUSED` à l'adresse de la maison |
| 13/11 | Deux sites retirés du WAF ; leurs certificats restent dans la liste à renouveler |
| À partir du 13/11 | La tâche de renouvellement du WAF finit en erreur chaque nuit |
| 30/11 | Les alertes ne partent plus par e-mail : téléphone (ntfy) et NOC seulement |
| Avant le 25/12 | Alertes d'expiration envoyées par ntfy, pas remarquées (dates d'envoi non relevées) |
| 25/12 ≈ 20 h | Certificats expirés : début de la coupure (heure exacte de chaque certificat non relevée) |
| 27/12 | Panne constatée par l'administrateur |
| 27/12 11 h 15 | Correction enregistrée dans le dépôt, puis déployée |
| 27/12 ≈ 12 h 10 | Services rétablis |

## Causes racines

**Le WAF.** certbot renouvelait bien les certificats des sites en service, mais échouait chaque nuit sur ceux des
deux sites retirés. Une seule erreur suffit à faire échouer toute la tâche, et BunkerWeb ne recharge alors aucun
certificat : les nouveaux étaient sur le disque, les anciens restaient servis.

**Le proxy interne.** La validation DNS interrogeait deux résolveurs, Cloudflare et Quad9. lego s'arrête au premier
refus : le second résolveur, ajouté en secours, était devenu un point de panne de plus.

**La détection.** Les règles existaient (avertissement à moins de 14 jours, critique à moins de 5 jours) et les
alertes sont parties. Depuis la coupure des e-mails, les alertes critiques n'arrivaient plus que par ntfy, et
personne ne les a vues. ntfy est lui-même publié par le WAF : une fois son certificat expiré, l'application du
téléphone ne pouvait sans doute plus recevoir les rappels (déduction, non vérifiée).

## Ce qui a bien marché / moins bien marché

- **Bien** : la supervision mesurait le certificat réellement servi, pas celui du disque ; l'écart du WAF était donc
  visible.
- **Moins bien** : une tâche en échec chaque nuit pendant des semaines, sans alerte propre ; un seul canal pour les
  alertes critiques, qui dépend du service surveillé ; aucune correction possible sans le poste d'administration.

## Actions correctives

- [x] WAF : les certificats des sites retirés sont oubliés (`LETS_ENCRYPT_CLEAR_OLD_CERTS`). Les huit certificats en
  service sont valides jusqu'en février 2027.
- [x] Proxy interne : résolveurs de Cloudflare seulement, qui héberge la zone. Certificat valide jusqu'au 27/03/2027.
- [x] Agent d'administration : il lit l'état du homelab chaque matin et se pilote depuis le téléphone, sans VPN
  ([ADR 0026](../adr/0026-agent-administration.md)).
- [ ] Alerter quand le certificat servi n'est pas le dernier renouvelé, sans attendre l'approche de l'expiration.
- [ ] Fiabiliser l'accès de la supervision au WAF.
- [ ] Prévoir un second canal pour les alertes critiques, indépendant du WAF : décision à prendre (e-mails à
  réactiver, ou SMS, dont le relais est écrit mais pas activé).
