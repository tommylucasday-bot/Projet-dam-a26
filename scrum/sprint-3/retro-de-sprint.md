# Rétrospective de Sprint 3 — Mini-Distributeur Automatique RFID

## Synthèse globale du projet

Le **Sprint 3** conclut le cycle de réalisation du **mini-distributeur automatique RFID** en réunissant l'ensemble des sous-systèmes matériels et logiciels et en préparant la publication de la documentation sur **GitHub**.

---

## Ce qui a bien fonctionné

* La capacité à pivoter rapidement lorsque la solution par capteur de distance s'est avérée moins adaptée, en adoptant une alternative fonctionnelle pour la détection de stock.
* L'atteinte de la quasi-totalité des fonctionnalités attendues sur la machinerie complète après les corrections matérielles des sprints précédents (`MCP23017`, gestion de l'alimentation des bobines et porte).

## Difficultés majeures rencontrées

* **Assemblage et synchronisation des morceaux de code :** réunir toutes les briques logicielles développées séparément a représenté la difficulté principale du Sprint 3, en raison des interactions temporelles, des variables d'état et des accès aux bus de communication.
* **Validation de la détection de stock :** le passage d'un capteur de distance vers une autre solution a exigé des essais complémentaires pour fiabiliser l'indication de présence ou d'absence de friandises.
* Temps considérable dans le déploiement de l'impression 3D (plus de 70 h)

## Leçons apprises et préparation GitHub

* Concevoir les interfaces entre modules (entrées/sorties, structures de données, états) dès le départ simplifie grandement l'assemblage final du code.
* Le dépôt sur **GitHub** (et les outils associés) permet de centraliser l'historique des sprints, l'architecture matérielle et la documentation technique de façon pérenne.
