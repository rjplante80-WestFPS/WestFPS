# FrameVigie (anciennement WestFPS)

Suivi des FPS et des capteurs pour Windows 11 x64, avec SensorPanel pour écran secondaire.

## [Télécharger FrameVigie 0.30.7 pour Windows x64](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.30.7_x64.zip)

- Tableau de bord rafraîchi : palette ardoise/cyan, chiffres plus grands et grille de temps d’image plus discrète.
- Dans le SensorPanel, le nouveau skin **Ardoise** se sélectionne sous **Skins du panneau → Verre et glace**. Les 21 autres looks restent disponibles. Rien ne change à la disposition des tuiles.
- Le bouton **Windows**, sous les cadrans, active ou désactive le lancement de FrameVigie à la prochaine ouverture de session. L’option de démarrage du SensorPanel reste séparée.
- Aucun changement au calcul des FPS, à la capture PresentMon ou à la lecture AMD.

**Mise à jour intégrée** : ferme le jeu, ouvre **Mises à jour → Vérifier à nouveau**, puis choisis **Installer**. Les réglages et l’historique restent dans ton profil Windows.

**Installation manuelle** : quitte FrameVigie près de l’horloge, extrais tout le ZIP et lance `WestFPS.exe`.

[Version précédente 0.30.2](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.30.2_x64.zip) · SHA-256 du ZIP 0.30.7 : `78d8290b53f9ad175d78eb269b35d080d546a769bfa3880ed98600aefa4809b5`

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
