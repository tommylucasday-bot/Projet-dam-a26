# Revue de Sprint 2 — Mini-Distributeur Automatique RFID

## Bilan de la démonstration

La revue du **Sprint 2** confirme la résolution des principaux écueils matériels et mécaniques identifiés au Sprint 1 : la correction du maintien permanent des moteurs pas à pas, le passage des expandeurs `PCF` aux `MCP23017` et l'amélioration de la porte du mini-distributeur.

---

## Éléments validés

* **Réduction de l'échauffement des moteurs pas à pas :** la gestion de l'alimentation et des séquences de pilotage empêche les bobines de rester constamment sous tension inutilement, limitant ainsi l'élévation thermique.
* **Adoption des expandeurs `MCP23017` :** le remplacement des `PCF` par des `MCP23017` a permis de disposer d'une capacité en courant accrue et d'une extension d'entrées/sorties plus robuste sur le bus I2C.
* **Correction de la porte de distribution :** l'ajustement mécanique de la porte a amélioré l'accessibilité et la fiabilité de la sortie des produits.

---

## Préparation du Sprint 3

* Intégrer le lecteur **RFID (`MFRC522`)** et la logique de paiement.
* Mettre au point la détection de stock vide (absence de friandises) en évaluant une alternative efficace au capteur de distance initialement envisagé.
* Assembler, synchroniser l'ensemble des modules logiciels et préparer le dépôt sur **GitHub** et les supports associés.
