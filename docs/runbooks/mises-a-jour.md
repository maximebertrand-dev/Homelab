---
title: "Runbook : mettre à jour le parc"
description: Annoncer une maintenance, mettre à jour les machines tout de suite ou à une heure donnée, vérifier le résultat.
tags: [mises-a-jour, maintenance, ansible]
---

# Runbook : mettre à jour le parc

**Quand l'utiliser :** une alerte de la veille (`PaquetsSecuriteEnAttente`, `PaquetsProxmoxEnAttente`,
`RedemarrageEnAttente`) ou une maintenance régulière.
**Durée estimée :** quelques minutes pour programmer ; la fenêtre dure 5 minutes par machine, plus 45 minutes de marge.
**Prérequis :** VPN et poste d'administration, ou agent d'administration ([ADR 0026](../adr/0026-agent-administration.md)).

Le playbook installe les paquets, retélécharge les images Docker **de la même version** et redémarre les VM qui en ont
besoin. Un changement de version d'application passe toujours par le code et un déploiement
([ADR 0023](../adr/0023-mises-a-jour-et-veille.md)).

## Étapes

Dans les commandes, `<inventaire>` désigne l'inventaire privé.

1. **Relire l'annonce** aux membres : avec `envoi=apercu`, rien n'est envoyé.

   ```bash
   ansible-playbook -i <inventaire> playbooks/annoncer.yml -e type=maintenance \
     -e 'titre="Mise à jour du serveur"' -e 'debut="2027-01-10 22:00"' -e 'fin="2027-01-10 23:30"' \
     -e 'message="Photos et drive indisponibles quelques minutes."' -e envoi=apercu
   ```

2. **Publier l'annonce** : la même commande sans `-e envoi=apercu` (e-mail à chacun et bandeau sur la page d'accueil).
3. **Programmer la mise à jour** à l'heure annoncée (heure de Paris). Chaque machine arme sa propre minuterie : le VPN
   n'est plus nécessaire ensuite. Les machines passent l'une après l'autre, et les alertes sont en sourdine pendant la
   fenêtre.

   ```bash
   ansible-playbook -i <inventaire> playbooks/mises-a-jour.yml -e 'quand="2027-01-10 22:00"'
   ```

Autres usages du même playbook :

| Besoin | Options |
|---|---|
| Une machine tout de suite, journal à l'écran | `-e quand=maintenant --limit web01` |
| Espacer davantage les machines (5 minutes par défaut) | `-e pas=10` |
| Inclure l'hyperviseur | `-e hyperviseur=oui` : paquets seulement, **jamais redémarré automatiquement** |

Si l'hyperviseur attend un redémarrage, prévoir une maintenance dédiée : toutes les VM s'arrêtent avec lui. Le
pare-feu se met à jour à la main, dans son interface.

## Vérification

- Sur chaque machine, `journalctl -u mise-a-jour` se termine par un bilan avec « statut 1 » (réussite). Avec
  `quand=maintenant`, ce bilan s'affiche dans la sortie d'Ansible.
- Pas d'alerte `MiseAJourEchouee` après la fenêtre ; `PaquetsSecuriteEnAttente` et `RedemarrageEnAttente` se terminent.
- Le NOC est au vert.

## Retour arrière

- **Avant l'heure prévue** : `-e quand=annuler` retire les minuteries et la sourdine. Prévenir les membres avec
  `annoncer.yml` (`type=info`).
- **Une machine en échec** : lire son journal, corriger, puis relancer avec `-e quand=maintenant --limit <machine>`.
- **Une VM qui ne repart pas** : la restaurer depuis la sauvegarde de la nuit ([runbook des sauvegardes](sauvegardes.md)).
