---
title: "ADR 0025 : Alléger la plateforme pour rendre la mémoire aux services utiles"
description: NetBox et Semaphore sont retirés, chaque VM est dimensionnée sur sa consommation mesurée, et une VM qui ne travaille que la nuit n'est allumée que la nuit ; la mémoire libérée va aux applications et au cache disque.
date: 2026-11-13
status: accepté
tags: [proxmox, memoire, sobriete, ansible]
---

# ADR 0025 : Alléger la plateforme pour rendre la mémoire aux services utiles

## Contexte

Le serveur unique ([ADR 0010](0010-serveur-unique.md)) a 32 Go de mémoire. En novembre 2026, les VM en réservaient
25,6 Go pour environ 12 Go réellement utilisés : sans pilote de ballon (impossible pour la VM qui reçoit la carte
graphique, et inutile pour celles dont la mémoire est partagée par virtiofs), chaque VM garde toute sa réservation.
Résultat : mémoire de secours compressée (zram) pleine, cache disque ZFS tombé à 2 Gio sur 4, et des lectures de
gros fichiers qui hachaient.

Plusieurs services avaient été ajoutés pour montrer une pratique plus que pour s'en servir au quotidien : NetBox
(source de vérité, en double d'OpenTofu et de la documentation) et Semaphore (lancement des playbooks, peu utilisé :
les déploiements partent du poste d'administration).

## Options envisagées

1. **Ajouter de la mémoire** (deux emplacements libres) : la vraie solution à terme, mais un achat ; elle ne dispense
   pas de faire le ménage.
2. **Ballon mémoire et KSM** : peu de gain ici, la carte graphique et les partages virtiofs fixent la mémoire.
3. **Retirer le superflu et dimensionner sur la mesure** : chaque VM selon son pic sur 7 jours, plus de marge pour
   ce qui sert à la famille.

## Décision

Option 3, en attendant l'option 1 :

- **NetBox et Semaphore sont retirés.** La VM des outils internes ne garde que le proxy interne (0,75 Go au lieu de
  2,5). Les playbooks se lancent depuis le poste d'administration ; la mise à jour du parc et l'annonce aux membres
  restent des playbooks ([ADR 0023](0023-mises-a-jour-et-veille.md)). La clé SSH de Semaphore est révoquée sur toutes
  les machines (`common_cles_retirees`) et son accès au coffre (AppRole) supprimé ; le coffre OpenBao reste, pour
  les administrateurs ([ADR 0016](0016-coffre-openbao.md)).
- **Chaque VM est dimensionnée sur sa consommation mesurée** (pic sur 7 jours), la mémoire libérée allant à la VM
  des applications et au cache disque.
- **Une VM qui ne travaille que la nuit n'est allumée que la nuit** : l'hyperviseur l'allume à heure fixe
  (`hyperviseur_allumages`), elle s'éteint d'elle-même une fois son travail fait. Sans démarrage automatique et
  arrêtée, elle est « éteinte exprès » pour la supervision : ni alerte `MachineInjoignable`, ni erreur au NOC.

## Conséquences

- Environ 5 Go rendus à l'hôte en journée, et 3 Go de plus quand la VM de nuit est éteinte.
- La source de vérité de l'infrastructure redevient OpenTofu (machines, réseau, pare-feu) et la documentation ; il
  n'y a plus de synchronisation à entretenir.
- Plus d'interface web pour lancer Ansible : il faut le poste d'administration (et le VPN) pour déployer.
- Cette décision remplace l'[ADR 0015](0015-semaphore-ansible.md). L'ajout de mémoire reste prévu ; il permettra
  aussi d'accueillir le gestionnaire de mots de passe envisagé.
