# WestFPS

Suivi des FPS et des capteurs pour Windows 11 x64, avec Sensor Panel pour écran secondaire.

## [Télécharger WestFPS 0.26.0 pour Windows x64](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.26.0_x64.zip)

**Depuis WestFPS 0.24.0 ou 0.25.0**, ferme le jeu, ouvre WestFPS, puis clique sur **Mises à jour**. Les fichiers remplacés sont conservés dans le dossier Sauvegardes.

**Installation manuelle** — Quitte WestFPS près de l’horloge, extrais le ZIP au complet et lance WestFPS.exe. Laisse PresentMon.exe dans le même dossier. Les préférences restent dans ton profil Windows.

## Version 0.26.0

### NOUVEAUTÉS

- Les réglages des composants et des débits sont sous la roue dentée de Mon PC.
- Les boutons Sensor Panel, Affichage et Skins occupent toute la rangée.
- Copier place la configuration et les mesures de jeu disponibles dans le presse-papiers. Le mode démo exclut les valeurs simulées.

### CORRECTIFS ET AFFICHAGE

- Le démarrage de HWiNFO est signalé en gris. L’avertissement orange apparaît après 10 secondes sans mesure récente si un CSV est configuré.
- Sans CSV ni données Gadget, Mon PC indique Mode natif.

### Mon PC

La roue dentée ouvre les réglages du matériel et des débits. **Copier** prépare un résumé dans le presse-papiers de Windows, avec les FPS, la moyenne et le 1 % low si disponibles. WestFPS ne publie pas ces informations.

### Capteurs CPU

Dans **Sources HWiNFO**, choisis le journal CSV actif. Pour disposer d’une source de secours, publie dans HWiNFO Gadget les capteurs CPU Package (°C), CPU Package Power (W), Vcore (V) et CPU Fan (RPM). Un tiret indique une donnée indisponible.

### Vérification

SHA-256 du ZIP 0.26.0

`f6a317a329ecc51e104ba5f922d95a8e379a4ba94368ec1d8dae88b5279438cd`

[Version précédente 0.25.0](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.25.0_x64.zip)

Ce dépôt distribue uniquement les versions compilées. Le ZIP contient PresentMon et sa licence.
