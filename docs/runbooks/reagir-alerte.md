---
title: "Runbook : réagir à une alerte"
description: Où arrivent les alertes, et les premiers gestes pour chacune.
tags: [supervision, alertes, prometheus]
---

# Runbook : réagir à une alerte

**Quand l'utiliser :** à la réception d'une alerte (e-mail, notification sur le téléphone) ou devant un voyant
rouge du NOC.
**Durée estimée :** quelques minutes pour qualifier ; le reste dépend de l'alerte.
**Prérequis :** VPN d'administration (Grafana, Alertmanager et SSH n'existent que derrière lui).

Règles : `infra/ansible/roles/supervision/files/alertes.yml`. Choix de la supervision :
[ADR 0014](../adr/0014-supervision-noc.md) ; journaux : [ADR 0020](../adr/0020-journaux-centralises.md).

## Où arrivent les alertes

| Gravité | Destination | Rappel |
|---|---|---|
| critique | e-mail + notification prioritaire sur le téléphone (ntfy) + NOC | toutes les 6 h tant que ça dure, puis un message de fin |
| avertissement | NOC (et Grafana) ; `ProcessusTuesFauteDeMemoire` envoie aussi une notification | — (12 h pour celle-ci) |
| sécurité | e-mail + notification, une par machine | toutes les 12 h |
| veille (mises à jour, failles connues) | e-mail + notification, regroupées | chaque semaine |
| info | notification discrète | une fois par jour |
| admin (règles venues du dépôt privé) | e-mail + notification, jamais sur le NOC | toutes les 12 h, puis un message de fin |

**Ici, seules les alertes critiques partent aussi par e-mail** (`supervision_emails_gravites: [critique]`) ; les
autres gravités n'arrivent que sur le téléphone et le NOC. Tous les e-mails étaient coupés depuis le 30/11/2026, et la
[panne des certificats](../postmortems/2026-12-25-certificats-expires.md) a montré qu'il fallait un second canal : ntfy
est publié par le WAF, l'e-mail n'en dépend pas. Un message par type d'alerte, rappelé une fois par jour. Pour tout
couper : `supervision_alertes_email: false`, puis redéployer `mon01`.

Une alerte critique en cours fait taire les avertissements de la même machine (règle d'inhibition) : traiter la
critique d'abord.

## Premiers gestes

| Alerte | Premiers gestes |
|---|---|
| `MachineInjoignable` | Console de la VM dans Proxmox ; si c'est l'hyperviseur lui-même : accès de secours par la carte de gestion à distance |
| `VMArretee` | `qm status <vmid>` puis `qm start <vmid>` ; lire `journalctl -b -1` dans la VM au redémarrage |
| `ServicePublicIndisponible` | Tester depuis le VPN ; `docker compose ps` sur la VM du service ; journaux du WAF si seul le WAF répond en erreur ([exemple](../postmortems/2026-09-30-coupures-du-waf.md)) |
| `PoolZFSDegrade` | `zpool status -x` ; identifier le disque par son numéro de série ; **ne rien détacher** avant d'avoir le disque de remplacement |
| `DisqueEnEchecSMART`, `DefautsDisqueEnHausse` | `smartctl -a /dev/<disque>` ; noter l'évolution ; commander un disque si elle continue ; vérifier que le pool est sain |
| `EspaceDisqueFaible`, `EspaceDisqueCritique` | `df -h` puis `docker system df` ; purger les images inutiles |
| `StockageDonneesPresquePlein`, `StockagePoolPresquePlein` | Grafana « Stockage et e-mails » ; `zfs list -o name,used,refer,usedbysnapshots,quota` ; instantanés et zones de transit d'abord ; au-delà de 80-90 %, ZFS ralentit |
| `CarteGraphiqueAbsente` | `nvidia-smi` dans la VM des applications ; `dkms status` (module à reconstruire après un nouveau noyau) ; carte en panne : retirer la demande de carte des applications pour repartir sur le processeur ([ADR 0024](../adr/0024-carte-graphique.md)) |
| `CarteGraphiqueChaude` | `nvidia-smi -q -d TEMPERATURE,PERFORMANCE` ; flux d'air du serveur, poussière, ventilateur de la carte |
| `MemoireSaturee`, `ProcessusTuesFauteDeMemoire`, `ProcesseurSature` | `docker stats` pour trouver le conteneur ; `journalctl -k \| grep -i oom` ; revoir les ressources de la VM si c'est durable |
| `CertificatBientotExpire`, `CertificatExpireImminent` | Journaux du renouvellement (HTTP-01 sur le WAF, DNS-01 sur le proxy interne). Certificat renouvelé mais ancien encore servi : le WAF ne recharge rien si un seul renouvellement échoue ([exemple](../postmortems/2026-12-25-certificats-expires.md)) |
| `Sauvegarde…` | [Runbook des sauvegardes](sauvegardes.md) : contrôle à la demande (`verifier-sauvegarde.yml`) |
| `MiseAJourEchouee`, `PaquetsSecuriteEnAttente`, `RedemarrageEnAttente` | Journal de la mise à jour sur la machine ; relancer avec `mises-a-jour.yml` ([runbook des mises à jour](mises-a-jour.md)) |
| `CourrielsEnEchec`, `CourrielsReleveImpossible` | Console du relais d'e-mails (activité, rejets) ; vérifier SPF, DKIM et DMARC du domaine |
| `OutilInterneIndisponible`, `CibleDeCollecteInjoignable` | `docker compose ps` et journaux du service concerné |
| `JournauxNonRecus` | Sur la machine : `systemctl status systemd-journal-upload` ; côté supervision : le conteneur VictoriaLogs |
| `JournauxNonEnvoyes` | Une machine n'envoie plus son journal depuis 30 min : `journalctl -u systemd-journal-upload -n 20` sur la machine. 504 : VictoriaLogs refuse un envoi de plus (une place par machine, `supervision_journaux_envois_simultanes`) ; 413 : relais d'entrée ; rien de nouveau dans `journalctl` : journal local bloqué (disque plein). Sans curseur sauvegardé, l'envoi repart du début du journal |
| `PlanificateurWafBloque` | Le planificateur de BunkerWeb s'est marqué « base en lecture seule » et n'en sort pas : tâches (certificats, listes de blocage, GeoIP, sauvegarde) au hasard. Arrive les nuits de sauvegarde (forte charge disque). La minuterie `waf-planificateur` (toutes les 10 min) relance déjà le planificateur ; si l'alerte dure : `journalctl -t waf-planificateur`, vérifier la base, puis `docker exec waf-bunkerweb-1 supervisorctl restart scheduler` (nginx n'est pas relancé) |
| `ConnexionsTentativesAdresseInconnue` | Échecs de connexion depuis une adresse jamais vue réussir, sans succès dans les 15 min : Grafana « Connexions » (adresse, opérateur, comptes visés). Isolé et sans suite : rien à faire (le WAF et Authelia limitent les essais) ; répété ou ciblé sur un compte : prévenir la personne, vérifier son mot de passe |
| `ConnexionsMotDePasseSansSecondFacteur` | Mot de passe accepté mais second facteur raté ou jamais validé. Si ce n'est pas un nouveau membre en train d'enregistrer sa double authentification : **changer le mot de passe du compte** et fermer ses sessions (Authelia) |
| `ConnexionsNouvellesAdresses` (résumé du matin) | Nouvelles adresses connues depuis la veille : vérifier que l'opérateur et le service sont plausibles pour la famille |
| `VeilleConnexionsArretee` | `docker logs supervision-connexions-1` sur la machine de supervision ; VictoriaLogs joignable ? Les journaux du WAF arrivent-ils (`JournauxNonEnvoyes` sur le WAF) ? |

## Chercher dans les journaux

Grafana → tableau **« Journaux »** (volume et vraies erreurs par machine, lignes filtrables par machine, conteneur et
recherche LogsQL), ou **Explore** → source **Journaux** pour une requête libre (30 jours d'historique). L'interface
de VictoriaLogs elle-même, en lecture seule, est publiée derrière le proxy interne (VPN et SSO des
administrateurs), pratique pour suivre des journaux en direct.

Une ligne écrite sur la sortie d'erreur d'un conteneur n'est pas une erreur : Docker la classe en priorité 3 quoi
qu'elle dise. Le tableau ne compte que les vrais niveaux d'erreur (priorité des services systemd, `level=error`,
`[error]` de nginx, paniques).

| Besoin | Requête |
|---|---|
| Vraies erreurs de la dernière heure, par machine | `_time:1h ("level=error" OR "[error]" OR (PRIORITY:<=3 !CONTAINER_NAME:*)) \| stats by (_HOSTNAME) count()` |
| Connexions SSH de la semaine | `_time:7d _SYSTEMD_UNIT:ssh.service Accepted` |
| Paquets refusés par le pare-feu | `_time:15m app_name:filterlog block` |
| Un conteneur précis | `_time:30m CONTAINER_NAME:<nom>` |

## Mettre une alerte en sourdine

Pendant une maintenance prévue : Alertmanager → *New Silence*, en ciblant l'instance, pour une durée bornée. Ne
jamais désactiver une règle dans le code pour faire taire une alerte : corriger la règle ou la cause.

## Vérification

L'alerte passe à « résolue » (message de fin pour les critiques) et le NOC revient au vert. Si la cause n'est pas
évidente ou si le service a été coupé, ouvrir un [post-mortem](../postmortems/).

## Tester la chaîne de notification

Envoyer à Alertmanager une alerte factice de gravité critique, qui expire seule au bout de cinq minutes
(`POST /api/v2/alerts`) : l'e-mail et la notification doivent arriver en moins d'une minute.
