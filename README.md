# WestFPS

Suivi des FPS et des capteurs pour Windows 11 x64, avec Sensor Panel pour écran secondaire.

## [Télécharger WestFPS 0.28.1 pour Windows x64](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.28.1_x64.zip)

**À partir de WestFPS 0.24.0**, ferme le jeu, ouvre WestFPS, puis clique sur **Mises à jour**. Les fichiers remplacés sont conservés dans le dossier Sauvegardes.

**Installation manuelle** — Quitte WestFPS près de l’horloge, extrais le ZIP au complet et lance WestFPS.exe. Laisse PresentMon.exe dans le même dossier. Les préférences restent dans ton profil Windows.

## Version 0.28.1

La version 0.28.1 corrige le numéro de version du fichier Windows qui empêchait l’installation automatique de la 0.28.0. Tu peux passer directement de 0.27.2 à 0.28.1.

### Capteurs CPU en direct

- Dans les réglages de HWiNFO64, active Shared Memory Support et garde les capteurs ouverts.
- Température CPU, puissance, Vcore et ventilateur CPU fonctionnent sans CSV. Les colonnes CPU du CSV sont ignorées.
- WestFPS réessaie automatiquement et complète les valeurs manquantes avec HWiNFO Gadget si configuré.
- Appuie sur C dans le Sensor Panel. HWiNFO direct 4/4 confirme les quatre mesures en mémoire partagée.
- Tests sur mémoire simulée. Validation sur PC Windows avec HWiNFO64 à effectuer.

Si une valeur manque, vérifie qu’elle existe dans HWiNFO64. Dans les paramètres des capteurs, onglet **HWiNFO Gadget**, coche **Enable reporting to Gadget**, puis **Report value in Gadget** pour CPU Package, CPU Package Power, Vcore et CPU Fan selon leur disponibilité. Une valeur conservée expire au bout de 8 secondes. Les autres mesures peuvent toujours utiliser le CSV.

### Mon PC

La roue dentée ouvre les réglages du matériel et des débits. **Copier** place un résumé dans le presse-papiers de Windows. WestFPS ne publie pas ces informations.

### Vérification

SHA-256 du ZIP 0.28.1

`cd837dbbd4fa6e88bcc6e784f479b92d330e3f690aacd8c5a5dd82cee9c56d6e`

[Version précédente 0.27.1](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.27.1_x64.zip)

Ce dépôt distribue uniquement les versions compilées. Le ZIP contient PresentMon et sa licence.
