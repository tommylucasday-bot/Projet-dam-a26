# Revue de Sprint 3 — Mini-Distributeur Automatique RFID

## Bilan de la démonstration finale

La revue du **Sprint 3** évalue l'intégration complète du **mini-distributeur automatique RFID** : ajout du lecteur RFID, mise en place de l'alternative au capteur de distance pour détecter l'absence de friandises, assemblage/synchronisation de l'ensemble du code et préparation du dépôt sur **GitHub**.

---

## Fonctionnalités atteintes et points critiques

* **Quasi-totalité des fonctionnalités atteintes :** malgré les contraintes techniques rencontrées en cours de déploiement, la quasi-totalité des fonctionnalités prévues a été validée et la machinerie fonctionne de manière globale.
* **Détection de l'absence de friandises :** la piste initiale reposant sur un capteur de distance ayant présenté des limites, une alternative fonctionnelle a été adoptée et validée pour signaler s'il reste des friandises ou non.
* **Intégration et synchronisation du code :** l'assemblage des différents modules logiciels a constitué le défi technique majeur de ce sprint, nécessitant une synchronisation rigoureuse entre la lecture RFID, la vérification du stock, l'affichage et la commande des moteurs via `MCP23017`.
* **Déploiement documentaire sur GitHub :** les documents techniques et de suivi de projet sont structurés pour être déposés sur **GitHub** et les environnements associés.
