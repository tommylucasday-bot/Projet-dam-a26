# Objectif de produit — Mini-Distributeur Automatique RFID

## Vision globale du produit final

Le produit final visé est un **mini-distributeur automatique autonome à paiement sans contact RFID**, doté d'une architecture matérielle fiable et d'une base logicielle modulaire exécutée sur **Arduino Nano Every**. Il permet à l'utilisateur de sélectionner un article parmi trois rangées (**A**, **B** et **C**) à l'aide de **trois interrupteurs DIP**, de visualiser en temps réel l'état du catalogue et des stocks sur un **écran LCD I2C 20x4**, d'effectuer un règlement par carte **MIFARE Classic 1K** via un lecteur **MFRC522**, puis d'obtenir la distribution mécanique de l'article via **quatre moteurs pas à pas** pilotés par un expandeur d'entrées/sorties **MCP23017**.

---

## Finalités opérationnelles et valeur ajoutée

* **Expérience utilisateur claire et réactive :** présentation structurée et centrée en colonnes (`prdt`, `qte`, `prix`) sur l'écran LCD I2C , accompagnée d'un signalement explicite (`a remplir`) lorsque la quantité disponible d'un rack tombe à zéro.
* **Fiabilité et sécurité transactionnelle :** authentification rigoureuse du secteur `1` (bloc remorque `7`, clé `0xFF`), lecture/écriture du solde dans le **bloc 5**, gestion de deux profils de cartes (carte approvisionnée à `5 000,00 $` via `SOLDE_INITIAL_CARTE = 5000.0f` avec décrémentation persistante, et carte d'essai à `0,00 $` déclenchant l'affichage `SOLDE INSUFFISANT` sans entraînement des moteurs) ainsi que récupération gracieuse lors d'erreurs de lecture ou de cartes incompatibles.
* **Précision mécanique et modularité logicielle :** découplage net des responsabilités entre `VendingSystem` (gestion RFID et affichage LCD) et `MoteurManager` (commande des quatre moteurs pas à pas en séquence demi-pas `step8` via le `MCP23017` à l'adresse `0x20`, incluant la synchronisation et l'arrêt simultané en sens contraires des moteurs `3` et `4`), facilitant la maintenance et l'évolution vers les prochains sprints.
* # Carnet de produit (Product Backlog) — Mini-Distributeur Automatique RFID

Ce carnet de produit recense, par ordre de priorité décroissante, l'ensemble des fonctionnalités requises pour le système : les capacités issues du prototype initial, les consolidations et améliorations déjà intégrées, ainsi que les évolutions planifiées pour les sprints ultérieurs.

---

## Légende de priorité et d'état

* **Priorité :** `P1` (Critique / Cœur du système), `P2` (Élevée / Qualité, sécurité et ergonomie), `P3` (Moyenne / Évolution et optimisation pour les sprints futurs).
* **État :** `Terminé` (intégré et validé), `En cours / À finaliser` (en consolidation documentaire ou validation finale), `Planifié` (prévu pour les sprints suivants).

---

## Liste priorisée des fonctionnalités (Product Backlog)

| ID | Priorité | État | Fonctionnalité / Exigence | Critères d'acceptation |
| :--- | :--- | :--- | :--- | :--- |
| **PB-01** | `P1` | `Terminé` | **Sélection de produit par 3 DIP switchs** | Les trois interrupteurs DIP permettent de sélectionner sans ambiguïté le produit `A`, `B` ou `C` et d'initier la demande d'achat. |
| **PB-02** | `P1` | `Terminé` | **Affichage du catalogue centré sur LCD I2C 20x4 (`0x28`)** | Les colonnes `prdt`, `qte` et `prix` sont alignées sur les lignes dédiées (`0x00`, `0x41`, `0x15`, `0x55`) et tout rack vide affiche `a remplir`. |
| **PB-03** | `P1` | `Terminé` | **Lecture, authentification et écriture RFID (`MFRC522` / bloc `5`)** | Le lecteur SPI authentifie le secteur `1` (trailer bloc `7`, clé `0xFF`), lit/écrit le bloc `5` avec reprises sur erreur et libère proprement le badge. |
| **PB-04** | `P1` | `Terminé` | **Gestion des deux cartes RFID (`5 000,00 $` et `0,00 $`)** \vert{} Le solde initial est configurable via `SOLDE_INITIAL_CARTE = 5000.0f` avec débit réel à l'achat ; une carte à `0,00 $` affiche `SOLDE INSUFFISANT` sans activer les moteurs. |
| **PB-05** | `P1` | `Terminé` | **Pilotage de 4 moteurs pas à pas via `MCP23017` (`0x20`) en `step8`** | Les quatre moteurs exécutent la séquence demi-pas `step8` avec un couple et une vitesse stables, incluant l'arrêt simultané en sens contraires des moteurs `3` et `4`. |
| **PB-06** | `P2` | `Terminé` | **Architecture logicielle modulaire (`VendingSystem` et `MoteurManager`)** | Les responsabilités matérielles et fonctionnelles sont isolées dans des classes/modules distincts facilitant la lecture et la maintenance. |
| **PB-07** | `P2` | `En cours / À finaliser` | **Documentation technique complète et alignement Scrum** | Les fichiers de référence (`README.md`, `documentations/*`, `carnet-de-produit/*` et gabarits de sprints) sont à jour et cohérents avec le code. |
| **PB-08** | `P3` | `Planifié` | **Rechargement et gestion avancée des stocks / soldes** | Permettre la réinitialisation ou le rechargement contrôlé des racks (`a remplir`) et des cartes RFID via une interface dédiée ou commande série. |
| **PB-09** | `P3` | `Planifié` | **Détection de chute / confirmation de distribution** | Ajouter un capteur ou un contrôle d'état confirmant la libération effective de l'article afin de sécuriser la décrémentation de `qte`. |
| **PB-10** | `P3` | `Planifié` | **Robustesse électrique, filtrage des rebonds et télémétrie** | Renforcer l'antirebond des DIP switchs, affiner la régulation d'alimentation des moteurs et enrichir les messages de diagnostic sur le port série. |
