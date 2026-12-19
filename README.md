# FrameVigie (anciennement WestFPS)

Suivi des FPS et des capteurs pour Windows 11 x64, avec Sensor Panel pour écran secondaire.

## [Télécharger FrameVigie 0.28.6 pour Windows x64](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.28.6_x64.zip)

Le tableau de bord ajoute le 0,1 % Low à côté du 1 % Low et de la moyenne. La valeur apparaît après 1 000 images valides dans la capture. Affichage vérifié dans PAYDAY 3 sous Windows. Le SensorPanel et les préférences restent inchangés.

[Version précédente 0.28.5](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.28.5_x64.zip) · SHA-256 du ZIP 0.28.6 : `a5f83781946748897923b7cc9cc6f06cfadfc29683abed6350bb398dcb0094af`

**À partir de WestFPS 0.24.0**, ferme le jeu, ouvre WestFPS, puis clique sur **Mises à jour**. Les fichiers remplacés sont conservés dans le dossier Sauvegardes.

**Installation manuelle** — Quitte WestFPS près de l’horloge, extrais le ZIP au complet et lance WestFPS.exe. Laisse PresentMon.exe dans le même dossier. Les préférences restent dans ton profil Windows.

## Version 0.28.3

La fenêtre principale retrouve une taille utilisable quand on la rouvre depuis l’icône près de l’horloge. Le bouton − masque la fenêtre sans la réduire auparavant lorsque l’option est activée. Les capteurs et le Sensor Panel sont inchangés. Le paquet et la logique de réouverture ont été vérifiés hors Windows; les gestes − et X restent à confirmer en conditions réelles.

### Correctifs conservés depuis la 0.28.2

**Si Windows refuse de lancer la version 0.28.1**, télécharge la 0.28.2 et extrais-la dans un nouveau dossier. Ouvre WestFPS.exe depuis ce dossier. La 0.28.2 rétablit le manifeste Windows de la 0.27.2. Le manifeste et les icônes ont été comparés aux originaux. Le démarrage sous Windows reste à confirmer.

Lors des prochaines mises à jour, la 0.28.2 attend la libération de WestFPS.exe avant le remplacement des fichiers. Après une erreur, Réessayer vérifie à nouveau la version disponible.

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

SHA-256 du ZIP 0.28.3

`1b99e3ce8b42b44150f2751f48c65c5908f85e590d28a8d4b79ed6f8942c3651`

[Version précédente 0.28.2](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.28.2_x64.zip)

Ce dépôt distribue uniquement les versions compilées. Le ZIP contient PresentMon et sa licence.
