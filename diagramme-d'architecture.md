![image](https://github.com/siwar142001/DEV2-2023/assets/72788299/5e4c99cd-6d51-4527-bd94-41cfc1b0b165)


Le schéma d'architecture du projet "Park Mètre" repose sur une approche flexible et modulaire, permettant à l'utilisateur d'interagir avec le système de gestion de parking à travers deux interfaces distinctes : une Interface Graphique Utilisateur (GUI) et une Interface Console. Ces deux interfaces communiquent directement avec le cœur du système, le "Système de Gestion de Parking", qui coordonne les opérations et la logique métier du projet.

## Stockage des Données :

Les données du système, telles que les informations sur les places, les réservations, et les utilisateurs, sont stockées dans des fichiers JSON. Cette approche offre une simplicité et une flexibilité dans la gestion des données sans nécessiter une base de données complexe.

## Avantages de l'Architecture :

* La séparation claire entre l'interface utilisateur, le système de gestion, et le stockage des données offre une modularité, une maintenabilité, et une extensibilité accrues.
* L'utilisation de fichiers JSON pour stocker les données simplifie la persistance tout en permettant une gestion efficace de la configuration du système.

Ce schéma d'architecture vise à répondre aux besoins variés des utilisateurs, offrant une expérience utilisateur intuitive tout en permettant aux administrateurs d'effectuer des opérations avancées via la console. La combinaison de l'interface graphique, de la console, et du stockage de données JSON contribue à créer un système flexible et robuste pour le projet "Park Mètre".