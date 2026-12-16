# Projet-dam-a26
## Distributeur automatique modulaire :

![image-produit](images/boite-de-face.png)

## 1. Ce que fait le projet

### Contexte et objectifs
Conçu dans le cadre du programme *Technologie du génie électrique : électronique programmable* au Cégep Saint-Jean-sur-Richelieu, ce projet consiste à réaliser un **mini-distributeur automatique autonome** combinant un système de paiement sans contact **RFID**, une gestion des stocks en temps réel et une commande modulaire de moteurs pas à pas en **C/C++** sur **Arduino Nano Every**.

L'objectif est d'offrir un fonctionnement complet, fiable et documenté selon une approche **Agile / Scrum** :
* **Sélection et affichage :** choix d'un produit parmi trois rangées (**A**, **B** et **C**) via **3 DIP switchs**, avec affichage centré en colonnes (`prdt`, `qte`, `prix`) sur un écran **LCD I2C 20x4** (`0x28`, lignes `0x00`, `0x41`, `0x15`, `0x55`) et indication automatique `a remplir` lorsque le stock d'un rack tombe à `0`.
* **Paiement RFID (`MFRC522` sur `SPI`) :** authentification du secteur `1` (trailer bloc `7`, clé `0xFF`) et lecture/écriture du solde dans le **bloc 5** des cartes **MIFARE Classic 1K**.
* **Deux profils de cartes :** une carte approvisionnée (`SOLDE_INITIAL_CARTE = 5000.0f`, soit `5 000,00 $`) qui se décrémente à chaque achat, et une carte de test à `0,00 $` (programmable via `programmerSoldeCarte(0.0f)`) qui affiche `SOLDE INSUFFISANT` sans actionner les moteurs.
* **Motorisation (`MCP23017` à l'adresse `0x20`) :** commande de **4 moteurs pas à pas** en séquence demi-pas (`step8`), incluant l'arrêt simultané en sens contraires des **moteurs 3 et 4**.

### Visuel / Vidéo d'accroche
> *Insérer ici votre photo ou vidéo/GIF de démonstration (`images/image-1.png`, etc.) montrant la sélection par DIP switchs, l'affichage du catalogue sur le LCD 20x4, le passage de la carte RFID à 5 000,00 $ puis à 0,00 $, et la distribution mécanique des produits.*

---

## 2. La structure générale du dépôt

```text
[nom-du-projet-a26]/
│
├── README.md
│   └── Présentation globale du projet
│
├── images/
│   ├── image-1.png
│   ├── image-2.png
│   └── ...
│
├── projet-original/
│   ├── documentations/
│   │   ├── fichier-explications.md
│   │   ├── fichier-montage.md
│   │   ├── BOM.xls
│   │   └── fichiers-electroniques.md
│   │
│   ├── stl-originaux/
│   │   ├── explications.md
│   │   │
│   │   ├── Accessoires/
│   │   │   ├── coin.stl
│   │   │   └── door.stl
│   │   │
│   │   └── Coils/
│   │       ├── coil5.stl
│   │       └── coil6.stl
│
└── scrum/
    ├── carnet-de-produit/
    │   ├── objectif-de-produit.md
    │   └── carnet-de-produit.md
    │       └── À jour
    │
    ├── sprint-1/
    │   ├── objectif-de-sprint.md
    │   ├── carnet-de-sprint.md
    │   ├── revue-de-sprint.md
    │   └── retro-de-sprint.md
    │
    ├── sprint-2/
    │   ├── objectif-de-sprint.md
    │   ├── carnet-de-sprint.md
    │   ├── revue-de-sprint.md
    │   └── retro-de-sprint.md
    │
    └── sprint-3/
        ├── objectif-de-sprint.md
        ├── carnet-de-sprint.md
        ├── revue-de-sprint.md
        └── retro-de-sprint.md
```

---

## 3. Les instructions de démarrage rapide

### Prérequis
* **Matériel :** Arduino Nano Every, lecteur RFID `MFRC522`, 2 cartes `MIFARE Classic 1K`, expandeur `MCP23017` (`0x20`), écran LCD I2C 20x4 (`0x28`), 4 moteurs pas à pas, 3 DIP switchs, pièces imprimées 3D (`projet-original/stl-originaux/`) et alimentation adaptée.
* **Logiciels :** Arduino IDE (avec le support *Arduino megaAVR Boards* pour l'Arduino Nano Every) et les bibliothèques `MFRC522` et `Wire`.

### Prise en main en 4 étapes

1. **Cloner le dépôt**
   ```bash
   git clone [https://github.com/](https://github.com/)<votre-utilisateur>/<nom-du-projet-a26>.git
   cd <nom-du-projet-a26>
   ```

2. **Assembler et raccorder le matériel**
   * Suivez le guide d'assemblage mécanique dans [`projet-original/documentations/fichier-montage.md`](projet-original/documentations/fichier-montage.md) avec les pièces 3D de [`projet-original/stl-originaux/`](projet-original/stl-originaux/).
   * Référez-vous à [`projet-original/documentations/fichiers-electroniques.md`](projet-original/documentations/fichiers-electroniques.md) pour câbler le `MFRC522` (`SPI`, `3,3 V`), le `MCP23017` (`I2C 0x20`), l'écran `LCD 20x4` (`I2C 0x28`) et les `3 DIP switchs`.

3. **Téléverser le code**
   * Ouvrez le projet dans **Arduino IDE**, sélectionnez la carte **Arduino Nano Every** et le port série correspondant, puis cliquez sur **Téléverser**.
   * Ouvrez le **Moniteur série** pour suivre la lecture du bloc `5`, l'état du solde et l'exécution des séquences `step8`.

4. **Tester les scénarios d'utilisation**
   * Ajustez si besoin `SOLDE_INITIAL_CARTE` dans `VendingSystem.cpp`.
   * Sélectionnez un produit avec les **DIP switchs** et testez d'abord la carte à `5 000,00 $` (débit et rotation des moteurs), puis la carte à `0,00 $` (message `SOLDE INSUFFISANT` sans mouvement moteur).
