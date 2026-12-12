# WestFPS

Suivi des FPS et des capteurs pour Windows 11 x64, avec Sensor Panel pour écran secondaire.

## [Télécharger WestFPS 0.27.1 pour Windows x64](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.27.1_x64.zip)

**À partir de WestFPS 0.24.0**, ferme le jeu, ouvre WestFPS, puis clique sur **Mises à jour**. Les fichiers remplacés sont conservés dans le dossier Sauvegardes.

**Installation manuelle** — Quitte WestFPS près de l’horloge, extrais le ZIP au complet et lance WestFPS.exe. Laisse PresentMon.exe dans le même dossier. Les préférences restent dans ton profil Windows.

## Version 0.27.1

### CORRECTIFS DU SENSOR PANEL

- Si le journal HWiNFO se fige, WestFPS cherche dans le même dossier un CSV récent avec exactement les mêmes colonnes et des mesures CPU. Le fichier choisi reprend la priorité dès son retour.
- Le secours HWiNFO Gadget vérifie aussi les données publiées pour le PC et réessaie si une écriture est en cours.
- Lecture de formats de date et d’heure supplémentaires.

### DIAGNOSTIC

- Appuie sur C dans le Sensor Panel pour suivre les valeurs CPU et le journal de relève. Le diagnostic se rafraîchit chaque seconde.
- Si le journal s’arrête et qu’aucun secours ne fournit les mesures, relance la journalisation HWiNFO ou sélectionne le CSV actif.

### Mon PC

La roue dentée ouvre les réglages du matériel et des débits. **Copier** place un résumé dans le presse-papiers de Windows. WestFPS ne publie pas ces informations.

### Capteurs CPU

Dans **Sources HWiNFO**, choisis le journal CSV actif. Pour disposer d’une source de secours, publie dans HWiNFO Gadget les capteurs CPU Package (°C), CPU Package Power (W), Vcore (V) et CPU Fan (RPM). Un tiret indique une donnée indisponible.

### Vérification

SHA-256 du ZIP 0.27.1

`7425d14711c039fc22964678a4c66372fc7458a8a818f237190304e11f5035d3`

[Version précédente 0.27.0](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.27.0_x64.zip)

Ce dépôt distribue uniquement les versions compilées. Le ZIP contient PresentMon et sa licence.
