# Rétrospective de Sprint 2 — Mini-Distributeur Automatique RFID

## Ce qui a bien fonctionné

* Le remplacement des `PCF` par des expandeurs `MCP23017` a apporté une meilleure capacité en courant et une commande plus fiable des moteurs pas à pas.
* La correction du maintien continu des bobines et l'ajustement de la porte ont nettement assaini le comportement électromécanique de la machine.

## Difficultés rencontrées

* L'identification précise de la cause de l'échauffement des bobines et le réglage mécanique de la porte ont nécessité plusieurs itérations de test.
* La cohérence entre les modifications matérielles sur le bus I2C et les routines de pilotage des moteurs a demandé une mise au point attentive.

## Actions d'amélioration pour le Sprint 3

* Procéder à une intégration progressive des nouveaux modules (lecteur RFID, détection de stock et affichage) afin d'isoler plus facilement les éventuels conflits logiciels.
* Documenter rigoureusement l'architecture matérielle et logicielle en vue du dépôt sur **GitHub**.
