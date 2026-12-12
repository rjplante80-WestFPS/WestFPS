# WestFPS

Suivi des FPS et des capteurs pour Windows 11 x64, avec Sensor Panel pour écran secondaire.

## [Télécharger WestFPS 0.25.0 pour Windows x64](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.25.0_x64.zip)

**Depuis WestFPS 0.24.0**, ferme le jeu, ouvre WestFPS, puis clique sur **Mises à jour**. Les fichiers remplacés sont conservés dans le dossier Sauvegardes.

**Installation manuelle** — Quitte WestFPS près de l’horloge, extrais le ZIP au complet et lance WestFPS.exe. Laisse PresentMon.exe dans le même dossier. Les préférences restent dans ton profil Windows.

## Version 0.25.0

### NOUVEAUTÉS

- Nouveau tableau de bord avec cadrans latéraux et courbe centrale du temps par image.
- Mon PC affiche le CPU, la carte mère, le BIOS, la RAM, le GPU et les disques.
- Fréquences P/E, BCLK, RAM, GPU et VRAM selon les capteurs disponibles.
- Accès direct aux sources HWiNFO et au diagnostic du CPU.

### BOGUES CORRIGÉS

- Le cadran CPU revient à la charge si la température expire, puis retrouve la température à son retour.
- Lecture de la ligne précédente si la fin du CSV est incomplète et la mesure encore récente.
- Secours par HWiNFO Gadget si les capteurs y sont publiés. Les valeurs anciennes sont signalées.

### Capteurs CPU

Dans **Sources HWiNFO**, choisis le journal CSV actif. Pour disposer d’une source de secours, publie dans HWiNFO Gadget les capteurs CPU Package (°C), CPU Package Power (W), Vcore (V) et CPU Fan (RPM). Un tiret indique une donnée indisponible. Les fréquences estimées par Windows sont signalées par le symbole ~.

### Vérification

SHA-256 du ZIP 0.25.0

`74f6b978084f335f2df9d49a2ba07d46b995d93897d0ca9cb8927dc12a58c126`

[Version précédente 0.24.0](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.24.0_x64.zip)

Ce dépôt distribue uniquement les versions compilées. Le ZIP contient PresentMon et sa licence.
