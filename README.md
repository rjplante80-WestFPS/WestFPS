# WestFPS

Suivi des FPS et des capteurs pour Windows 11 x64, avec Sensor Panel pour écran secondaire.

## [Télécharger WestFPS 0.26.1 pour Windows x64](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.26.1_x64.zip)

**À partir de WestFPS 0.24.0**, ferme le jeu, ouvre WestFPS, puis clique sur **Mises à jour**. Les fichiers remplacés sont conservés dans le dossier Sauvegardes.

**Installation manuelle** — Quitte WestFPS près de l’horloge, extrais le ZIP au complet et lance WestFPS.exe. Laisse PresentMon.exe dans le même dossier. Les préférences restent dans ton profil Windows.

## Version 0.26.1

### Correctif mémoire vive

- Mon PC affiche le débit DDR en MT/s et l’horloge mémoire en MHz. Le signe ≈ identifie une horloge calculée.
- Davantage de libellés HWiNFO en français et en anglais sont reconnus.
- Sans lecture récente, WestFPS utilise la vitesse configurée signalée par Windows si les barrettes concordent. Sinon, le profil WestFPS est indiqué explicitement.
- Le Sensor Panel et le résumé copié utilisent la même priorité des sources. La vitesse du profil seul est exclue du résumé.

### Mon PC

La roue dentée ouvre les réglages du matériel et des débits. **Copier** prépare un résumé dans le presse-papiers de Windows, avec les FPS, la moyenne et le 1 % low si disponibles. WestFPS ne publie pas ces informations.

### Capteurs CPU

Dans **Sources HWiNFO**, choisis le journal CSV actif. Pour disposer d’une source de secours, publie dans HWiNFO Gadget les capteurs CPU Package (°C), CPU Package Power (W), Vcore (V) et CPU Fan (RPM). Un tiret indique une donnée indisponible.

### Vérification

SHA-256 du ZIP 0.26.1

`67fbdc359e021bed4a8339627040dfc7296d512c71d365eb57dd232692cb9eb6`

[Version précédente 0.26.0](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.26.0_x64.zip)

Ce dépôt distribue uniquement les versions compilées. Le ZIP contient PresentMon et sa licence.
