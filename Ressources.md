<!-- sync-wiki: généré depuis docs/ressources.md, ne pas modifier ici -->
> Page générée depuis [`docs/ressources.md`](https://github.com/projet-piscine-eadl-enervision/smart-energy-optimizer/blob/main/docs/ressources.md). Pour la modifier, ouvrir une pull request sur le dépôt.

# Ressources

Schémas et captures de l'application et des outils, pris le 28/10/2026. Ils complètent les pages d'exploitation et de qualité.

## Schémas

### Cycle d'une modification

![Cycle d'une modification, de la branche à la production](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/rapport-collectif/devops/cycle-modification.png)

Dix étapes, de la branche courte à la production. Le retour arrière redéploie un tag déjà publié, sans repasser par les étapes 1 à 9.

### Contrôles d'une pull request

![Contrôles d'une pull request](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/rapport-collectif/devops/controles-pr.png)

Contrôles de forme, tests des modules touchés, sécurité et qualité, tous résumés par `ci-ok`, que la règle de `main` exige. Détail : [contrôles de la CI](Qualité-et-sécurité-de-la-CI).

### Environnements et circulation des images

![Environnements et circulation des images](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/rapport-collectif/devops/environnements.png)

Du poste de développement à la production AWS en passant par GitHub et le staging. La production n'utilise aucun secret AWS de longue durée. Détail : [environnements techniques](Environnements-techniques).

### Release et retour arrière

![Release et retour arrière](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/rapport-collectif/devops/release-et-retour-arriere.png)

Trois vérifications avant toute release (commit annoncé par le staging, CI verte, au moins un `feat` ou un `fix`), puis approbation et déploiement. Procédure : [mise en production](Mise-en-production).

### Des données au modèle

![Des données au modèle, de l'ETL à MLflow](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/schema-flux-etl-ml.png)

Des sources de l'ETL aux expériences MLflow, avec les tables lues et écrites par le ML.

## Base de données

### Schémas, tables et clés

![Schémas, tables et clés](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/donnees-schemas-tables-cles.png)

Huit schémas, 21 tables et 5 vues du schéma `analytics`, issus des migrations dbmate au 28/10. Les couleurs distinguent les données brutes, les mesures, les référentiels, l'application et le ML. Les migrations sont décrites dans [migrations de la base](Migrations-de-la-base).

### Modèle détaillé

![Modèle de données détaillé](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/donnees-modele-detaille.png)

Les mêmes schémas avec toutes les colonnes, les droits de chaque rôle de base (sans connexion) et les vues de suivi du modèle lues par Grafana et l'API.

### Contenu des schémas

![Schéma raw](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/dbeaver-raw.png)

`raw.api_response` conserve chaque réponse de l'API Mock avec son point d'accès, son état HTTP, la date de collecte et le contenu JSON, avant toute transformation.

![Schéma core](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/dbeaver-core.png)

Dans `core`, `sensor_status` garde les pannes de capteurs (site, capteur, début, fin prévue), à côté des mesures et des alertes.

![Schéma ref](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/dbeaver-ref.png)

Dans `ref`, les référentiels : ici les 23 recommandations types, rattachées à un type de site et à une règle de déclenchement (seuil, pic, plateau, chute, coupure, anomalie, capteur).

## Livraison et suivi

### CI

![Exécution de la CI sur main](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/ci-execution.png)

Une exécution complète de `ci.yml`. `changes` détecte les modules touchés, les contrôles utiles s'enchaînent, `ci-ok` regroupe le résultat exigé par la règle de `main`, puis `publish` construit les cinq images.

![Résultat des tests Cypress](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/ci-cypress.png)

Fin du job `e2e` : cinq fichiers de scénarios (garde d'authentification, tableau de bord, connexion, navigation, inscription), 26 tests passés en 18 secondes.

### Kanban

![Kanban de l'organisation](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/kanban.png)

Le projet « Kanban Enervision » de l'organisation, de Backlog à Done, avec une colonne Abandonned. Les cartes sont les tickets du dépôt, étiquetés par module.

![Vue exportée du Kanban](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/rapport-collectif/img.png)

Vue exportée du même Kanban, avec les filtres par personne et par étiquette (état au 28/10).

### SonarQube Cloud

![Synthèse SonarQube Cloud](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/sonarqube-synthese.png)

Synthèse du projet : porte de qualité passée, couverture de 96,2 % sur l'ensemble du code, 0 % de duplication, note de sécurité A, 13 problèmes de sécurité fermés sur 30 jours pour un délai de correction moyen de 2,5 jours.

![Qualité du code dans SonarQube Cloud](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/sonarqube-code-global.png)

Onglet « Overall Code » : note A en sécurité, fiabilité et maintenabilité, 96,2 % de couverture sur 2,5 k lignes à couvrir, 0 % de duplication sur 6,6 k lignes, 9 risques de dépendances (note C).

![Risques de dépendances dans SonarQube Cloud](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/sonarqube-risques.png)

Vue « Dependency risks » d'une branche : chaque risque indique le paquet, la gravité, le score CVSS et le type de dépendance.

## Tests

### Tous les modules en une commande

![Tests de l'API avec couverture](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/tests-api.png)

`infra/scripts/test-all.sh` lance ruff, les tests et la couverture de chaque module. Ici l'API : 175 tests collectés, couverture de 87 % ; les tests qui demandent une base réelle sont ignorés tant qu'elle n'est pas démarrée.

![Récapitulatif des tests](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/tests-recapitulatif.png)

Fin de l'exécution : le frontend passe 112 tests en 17 fichiers (98 % des instructions couvertes), puis le récapitulatif par module : API 87 %, ETL 94 %, ML 82 %, frontend 99 %.

### Dépendances figées

![Compilation des dépendances](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/requirements-lock.png)

`infra/scripts/compile-requirements.sh` régénère les fichiers `requirements.txt` et `requirements-dev.txt` de l'API, de l'ETL et du ML.

## Développement local

![Conteneurs en local](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/docker-desktop.png)

La pile locale dans Docker Desktop : base TimescaleDB, MLflow, `migrate` (qui s'arrête une fois les migrations appliquées), API, frontend et ETL.

## Wiki

![Page Contribuer du wiki](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/wiki-contribuer.png)

Une page générée depuis `CONTRIBUTING.md`, avec son bandeau d'origine et la barre latérale par sections. Mécanisme : `docs/wiki-map.toml` et `infra/scripts/sync-wiki.py`.

## Supervision

### Cibles de Prometheus

![Cibles de Prometheus](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/prometheus-cibles.png)

Page *Status > Target health* de Prometheus : chaque job collecté (Alertmanager, API, sondes du frontend, de l'API et de l'ETL…) est à l'état `UP`, avec la date de la dernière collecte et sa durée. Voir la [supervision](Supervision-de-la-production) et [`monitoring/README.md`](Supervision).

### Hôte

![Dashboard Grafana de l'hôte](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/grafana-hote.png)

Dashboard « Hôte (Node Exporter Full) » sur 24 heures, pour l'instance de production (2 cœurs, 8 Gio de mémoire, disque de 63 Gio) : pression, charge CPU, mémoire, disque racine et réseau. Pas de swap, d'où la jauge `N/A`.

### Conteneurs

![Dashboard Grafana des conteneurs](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/grafana-conteneurs.png)

Dashboard « Conteneurs (cAdvisor) » : 13 conteneurs en marche, 3,70 Gio de mémoire utilisée sur 7,66 Gio, puis le CPU, la mémoire et le réseau de chaque conteneur sur 24 heures (base, API, ETL, collecteur, frontend, supervision).

### Base de données

![Dashboard Grafana de PostgreSQL](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/grafana-postgresql.png)

Dashboard « PostgreSQL » (postgres-exporter) sur une heure : requêtes par seconde, lignes lues, renvoyées, insérées, modifiées et supprimées, tampons, conflits et interblocages (aucun), taux de cache à 100 % et connexions actives.

### Sondes HTTP

![Dashboard Grafana des sondes HTTP](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/grafana-sondes-http.png)

Dashboard « Sondes HTTP (Blackbox) » : le frontend et les `/health` de l'API et de l'ETL répondent `200` (`UP`), avec leur temps de réponse sur 6 heures, de l'ordre de quelques millisecondes en moyenne.

### Tâches planifiées

![Dashboard Grafana des tâches planifiées](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/grafana-taches-planifiees.png)

Dashboard « Tâches planifiées » en production : les trois minuteurs du module ML sont actifs ; le dernier lancement de `monitor-ml-production.service` est en échec (code 2 : dérive du modèle détectée), la prévision et l'entraînement sont `OK`. En dessous, le dernier déclenchement de chaque minuteur et l'historique des lancements.

### Alertes dans Teams

![Alertes de supervision dans Teams](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/teams-alerte-derive-modele.png)

Le canal Teams des alertes, alimenté par Alertmanager : `TachePlanifieeEnEchec` sur la surveillance du modèle (`monitor-ml`), au staging puis en production, avec la commande à lancer et la signification du code 2 (dérive). Le message vert annonce la résolution de l'alerte du staging.

### CI et livraisons

![Dashboard Grafana de la CI et des livraisons](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/grafana-ci-livraisons.png)

Dashboard « CI et livraisons », lu dans l'API GitHub, du 19 au 28/10 : 572 runs de CI, dont 383 réussis (67 %) et 95 en échec, pour une durée moyenne de 2 min 33 s ; les derniers runs par branche, les déploiements staging et production et les PR mergées.

### Modèle ML

![Dashboard Grafana du modèle ML](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/grafana-modele-ml.png)

Dashboard « Modèle ML » : état du modèle, délai depuis la dernière prévision, pénalités évitées sur 7 jours, version championne, contrôles de dérive par site et versions entraînées. Voir la [supervision](Supervision-de-la-production).

## Application

### Tableau de bord

![Tableau de bord d'un site](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/front-tableau-de-bord.png)

Pour un site : prévision des 24 prochaines heures avec les pics en rouge, historique des mesures et recommandations chiffrées.

### Pics prévus

![Page des pics prévus](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/front-pics-prevus.png)

Les heures où la consommation prévue dépasse le seuil du site : synthèse en haut, une case par heure dans la vue d'ensemble, détail par jour en dessous.

### Alertes

![Page des alertes](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/front-alertes.png)

Alertes actives d'un site, classées par gravité (`medium`, `high`, `critical`), avec la valeur mesurée et le seuil.

## Cloud

### Console AWS

![Console AWS](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/aws-console.png)

Accueil de la console du compte de production : services utilisés (EC2, Systems Manager) et coût du mois en cours, dominé par le calcul EC2.

### Instance EC2

![Instance EC2 de production](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/aws-ec2.png)

L'unique instance de production : `t3.large` en cours d'exécution, 3 vérifications sur 3 réussies, zone `eu-west-3c`, aucune alarme ni événement. Identifiant et adresses masqués.

### Stockage S3

![Compartiments S3](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/aws-s3.png)

Deux compartiments en région Paris : les données de la production (remote DVC de production) et l'état Terraform. Voir [données et DVC](Données-et-DVC).

## Mascotte

![Mojo](https://raw.githubusercontent.com/projet-piscine-eadl-enervision/smart-energy-optimizer/main/docs/ressources/mojo.jpg)

Mojo, relecteur silencieux du projet. Sur fond sombre, il ne reste que les yeux : aucun risque de fuite d'information.
