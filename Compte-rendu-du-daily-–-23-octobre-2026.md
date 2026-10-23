
# Compte rendu du daily – 23 octobre 2026

## 1. ETL et gestion des données

- **ETL :** développement en cours.
- **Technologie retenue :** Pandas avec Python pour le traitement des données.
- **Documentation :** ajout d'un README à prévoir dans le dossier de l'ETL pour documenter son fonctionnement.
- **DVC :** configuration à mettre en place pour assurer le suivi et la gestion des données.


## 2. Back-end et front-end

- **Back-end :** poursuite des tests.
- **Front-end :** correction d'un bug à effectuer.


## 3. Machine Learning

- Développement du modèle de Machine Learning en cours.
- **Algorithme retenu :** Gradient Boosting.
- **Stratégie initiale :** un modèle unique partagé entre tous les sites.
- **Évolution future :** envisager un modèle spécifique par site afin d'améliorer les performances et de mieux prendre en compte les particularités de chaque site.
- L'entraînement du modèle dépend notamment de la disponibilité des patterns identifiés.

## 4. Base de données et migrations

- **Outil de migration retenu :** Dbmate, en remplacement d'Alembic, pour sa simplicité d'utilisation.
- **Préproduction :** TimescaleDB sur la VM.
- **Production :** utilisation d'AWS S3 pour le stockage des données ou des fichiers nécessaires au projet.
- **S3 :** démarrage de la configuration.

## 5. Infrastructure et choix techniques

### Architecture retenue

| Environnement | Infrastructure / technologie |
|---|---|
| Préproduction | VM |
| Base de données de préproduction | TimescaleDB |
| Production | AWS |
| Stockage en production | Amazon S3 |

### Justification des choix

- **Scalabilité :** AWS permet d'adapter les ressources aux besoins de la production.
- **Élasticité :** possibilité d'ajuster les ressources selon la charge, en fonction des services AWS utilisés et de leur configuration.
- **Sécurité :** possibilité de mettre en place des mécanismes de sécurité adaptés à la production.
- **Coûts :** possibilité d'optimiser les dépenses en adaptant les ressources consommées. Les économies dépendent toutefois des services choisis, de leur configuration et de leur durée d'utilisation.
- **Simplicité opérationnelle :** utiliser AWS en production permet de s'appuyer sur des services managés et de limiter certaines contraintes d'administration, même si la configuration initiale reste nécessaire.
- **Préproduction sur VM :** maintien d'un environnement de préproduction maîtrisé, adapté aux besoins actuels du projet.

## 6. Documentation du projet

- Démarrage de la documentation technique globale du projet.
- Création de schémas d'architecture pour représenter les différentes parties du système.
- Centralisation de la documentation dans un document Google Docs.
- Enrichissement progressif de la documentation à partir des README existants et des contextes propres à chaque composant.
- Mise à disposition et organisation de la documentation dans le Wiki du projet.

## 7. Kanban et outils MCP

- Passage du Kanban GitHub en public afin de permettre aux outils MCP d'y accéder.
- Vérification à prévoir pour s'assurer que les outils MCP disposent bien des accès nécessaires.

## 8. Objectifs du jour

- [ ] Clôturer et merger 4 Pull Requests.
- [ ] Poursuivre le développement de l'ETL avec Pandas.
- [ ] Ajouter le README dans le dossier ETL.
- [ ] Configurer DVC.
- [ ] Continuer les tests du back-end.
- [ ] Corriger le bug du front-end.
- [ ] Poursuivre le développement du modèle de ML.
- [ ] Récupérer les patterns identifiés pour alimenter le travail sur le modèle.
- [ ] Continuer la configuration d'AWS S3.
- [ ] Commencer les schémas d'architecture et la documentation globale du projet.

## 9. Synthèse des décisions et statuts

| Sujet | Décision / statut |
|---|---|
| ETL | En cours, avec Pandas et Python |
| Documentation ETL | README à créer |
| Gestion des données | Configuration DVC à réaliser |
| Modèle de ML | Gradient Boosting |
| Stratégie ML | Un modèle commun à tous les sites, avec une évolution possible vers un modèle par site |
| Migrations de base de données | Dbmate retenu à la place d'Alembic |
| Préproduction | VM avec TimescaleDB |
| Production | AWS, avec S3 pour le stockage |
| Kanban GitHub | Passage en public pour l'accès MCP |
| Documentation globale | Démarrage des schémas et de la documentation dans Google Docs et le Wiki |
| Objectif opérationnel | 4 PR à clôturer et merger |
