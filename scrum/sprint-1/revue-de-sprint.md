# Revue de Sprint 1 — Mini-Distributeur Automatique RFID

## Synthèse de la démonstration

La revue du **Sprint 1** porte sur la validation initiale des quatre moteurs pas à pas commandés par boutons poussoirs sur le **mini-distributeur automatique RFID**, ainsi que sur l'analyse des problématiques matérielles et thermiques observées lors des essais.

---

## Réalisations validées

* **Commande initiale des quatre moteurs pas à pas :** l'activation des quatre actionneurs via des boutons poussoirs a été réalisée avec succès, permettant de vérifier la commande directionnelle et le déplacement de base des axes.

---

## Problématiques identifiées et impacts techniques

* **Maintien permanent de l'alimentation des bobines :** les moteurs pas à pas demeuraient constamment alimentés après l'actionnement, ce qui maintenait le courant dans les enroulements.
* **Échauffement thermique des bobines :** cette excitation continue des phases a provoqué un échauffement notable des bobines des moteurs pas à pas, posant un enjeu de dissipation thermique, d'efficacité énergétique et de fiabilité à long terme.
* **Limitations matérielles d'interface :** les premières expérimentations ont mis en évidence la nécessité de fiabiliser l'étage d'extension d'entrées/sorties (notamment face au passage des expandeurs de type `PCF` vers des expandeurs `MCP23017` offrant une meilleure capacité en courant) et de perfectionner la mécanique de la porte.

---

## Orientations retenues pour le Sprint 2

* Corriger le comportement des moteurs pas à pas restant alimentés en permanence afin de limiter l'échauffement des bobines.
* Remplacer les expandeurs `PCF` par des circuits `MCP23017` capables de fournir un courant plus important et plus adapté aux besoins des actionneurs.
* Ajuster et fiabiliser le mécanisme de la porte du mini-distributeur.
