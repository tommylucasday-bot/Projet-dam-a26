# Carnet de Sprint 3 (Sprint Backlog) — Mini-Distributeur Automatique RFID

| ID Tâche | Élément lié | Description technique détaillée | Responsable | État |
| :--- | :--- | :--- | :--- | :--- |
| **S3-01** | `PB-03` / `PB-04` | Intégrer le lecteur RFID (`SPI`) et la gestion des cartes dans l'application du mini-distributeur. | Kylian Talom | `Terminé` |
| **S3-02** | `PB-02` / `PB-08` | Remplacer l'approche par capteur de distance par une solution alternative fonctionnelle pour détecter l'absence de friandises. | Kylian Talom | `Terminé` |
| **S3-03** | `PB-06` | Assembler les différents morceaux de code, synchroniser les états et faire fonctionner l'ensemble de la machinerie. | Kylian Talom | `Terminé` |
| **S3-04** | `PB-07` | Structurer et déposer la documentation du projet et les artefacts Scrum sur **GitHub** (et plateformes associées). | Kylian Talom | `En cours` |

## Découpage des tâches et assignation

### Tâche 1 — Finalisation de l'écran d'affichage
* **Responsable :** `[Tommy Lucas-Day]`
* **Statut :** Finit
* **Sous-tâches :**
  * [x] Afficher la liste des produits, les prix et l'écran d'accueil.
  * [ ] Permettre la modification des prix affichés à l'écran.
  * [ ] Faire diminuer automatiquement la quantité en stock selon le produit choisi et afficher le statut « Rupture de stock » lorsque le compteur atteint zéro.

### Tâche 2 — Impression et ajustement des dernières pièces 3D
* **Responsable :** `[Xavier Montpetit]`
* **Statut :** Finit
* **Sous-tâches :**
  * [x] Vérifier l'assemblage des sous-ensembles principaux (boîtier, porte vitrée, bacs).
  * [ ] Imprimer et ajuster les dernières pièces manquantes ou nécessitant un remplacement.
  * [ ] Valider l'alignement mécanique des modules et des spirales (*coils*).

### Tâche 3 — Finalisation des moteurs et de la distribution
* **Responsable :** `[Kylian Tolum]`
* **Statut :** Finit
* **Sous-tâches :**
  * [x] Fixer les moteurs de distribution sur leurs supports et finaliser le câblage de commande.
  * [ ] Ajuster l'angle et le temps de rotation de chaque moteur pour distribuer un seul produit à la fois sans blocage.
  * [ ] Synchroniser le déclenchement des moteurs avec la validation du paiement et le choix du produit.

### Tâche 4 — Documentation et mise à jour du dépôt GitHub
* **Responsable :** `[Félix Gordon et Tommy Lucas-Day]`
* **Statut :** Finit
* **Sous-tâches :**
  * [x] Vérifier la conformité de l'arborescence et le nommage en *kebab-case* de tous les fichiers et répertoires.
  * [ ] Compléter et réviser la documentation technique (`README.md`, `projet-original/`, images `.png` et `BOM.xls`).
  * [ ] Mettre à jour les documents SCRUM (`carnet-de-produit` et `sprint-3`) et pousser la version finale sur GitHub.
