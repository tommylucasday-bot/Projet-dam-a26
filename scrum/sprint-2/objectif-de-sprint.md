# Objectif de Sprint 2 — Mini-Distributeur Automatique RFID

## Objectif principal

Résoudre l'alimentation permanente et l'échauffement des bobines des moteurs pas à pas, remplacer les expandeurs `PCF` par des expandeurs `MCP23017` plus performants en courant et fiabiliser le mécanisme de la porte du mini-distributeur automatique.

---

## Résultats attendus à l'issue du Sprint 2

* **Maîtrise thermique et énergétique des moteurs pas à pas :** élimination de l'état constamment excité des bobines au repos afin de réduire l'échauffement des enroulements.
* **Migration matérielle vers le `MCP23017` (`I2C`) :** substitution des composants `PCF` par des expandeurs d'entrées/sorties `MCP23017` offrant une capacité en courant supérieure et une commande I2C fiable.
* **Fiabilisation mécanique de la porte :** correction des jeux, frottements ou contraintes de la porte de la machine distributrice pour assurer une ouverture et une fermeture régulières.
