# WestFPS

Suivi des FPS et des capteurs pour Windows 11 x64, avec Sensor Panel pour écran secondaire.

## [Télécharger WestFPS 0.27.0 pour Windows x64](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.27.0_x64.zip)

**À partir de WestFPS 0.24.0**, ferme le jeu, ouvre WestFPS, puis clique sur **Mises à jour**. Les fichiers remplacés sont conservés dans le dossier Sauvegardes.

**Installation manuelle** — Quitte WestFPS près de l’horloge, extrais le ZIP au complet et lance WestFPS.exe. Laisse PresentMon.exe dans le même dossier. Les préférences restent dans ton profil Windows.

## Version 0.27.0

### NOUVEAUTÉS

- La capture automatique remplace la liste des processus sur l’écran principal. La touche J ouvre le choix manuel au besoin.
- Mon PC indique les cœurs physiques et les threads détectés par Windows. Les P-Cores et les E-Cores ont chacun leur fréquence en GHz.
- La fiche graphique distingue les fréquences du GPU et de la VRAM en MHz, la mémoire dédiée totale et son utilisation si disponible.
- Le bouton Copier inclut les nombres de cœurs et de threads ainsi que la capacité de VRAM détectée.

### CORRECTIFS

- WestFPS ne présélectionne plus la première fenêtre Windows au lancement.
- L’affichage des fréquences GPU peut compléter une lecture HWiNFO partielle avec les données du pilote AMD.

### Mon PC

La roue dentée ouvre les réglages du matériel et des débits. **Copier** place un résumé dans le presse-papiers de Windows. WestFPS ne publie pas ces informations.

### Capteurs CPU

Dans **Sources HWiNFO**, choisis le journal CSV actif. Pour disposer d’une source de secours, publie dans HWiNFO Gadget les capteurs CPU Package (°C), CPU Package Power (W), Vcore (V) et CPU Fan (RPM). Un tiret indique une donnée indisponible.

### Vérification

SHA-256 du ZIP 0.27.0

`18a318402d798476f83c2550f2908d1083f75a2bbf0eb7f01883c0fcab860b2b`

[Version précédente 0.26.1](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.26.1_x64.zip)

Ce dépôt distribue uniquement les versions compilées. Le ZIP contient PresentMon et sa licence.
