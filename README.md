# FrameVigie (anciennement WestFPS)

Suivi des FPS et des capteurs pour Windows 11 x64, avec SensorPanel pour écran secondaire.

## [Télécharger FrameVigie 0.30.35 pour Windows x64](https://github.com/rjplante80-WestFPS/WestFPS/blob/main/downloads/FrameVigie_0.30.35_x64.zip?raw=true)

### Version officielle 0.30.35

- Nouveau logo FV, skins graphiques du tableau de bord, fenêtre adaptative et légendes modernisées.
- SensorPanel : premier plan avec protection Peek, horloge 3D, titre du jeu seul, sélection des mesures, pictogrammes originaux.
- Mesures individuelles des cœurs CPU, VRAM, températures DDR5 et SSD si capteurs disponibles, débits lecture/écriture regroupés avec les SSD.
- Gaming Eco Mode : rafraîchissement graphique réduit en jeu, capture et calcul des statistiques conservés.
- Rapport de bug privé avec aperçu avant envoi.

**Mises à jour intégrées** : à partir des versions utilisant `FrameVigie.exe`, ferme le jeu, ouvre **Mises à jour → Vérifier à nouveau → Installer**. Le canal de mise à jour de FrameVigie est actif.

**Migration depuis WestFPS.exe (0.30.14 et antérieures)** : quitte entièrement le logiciel près de l’horloge, conserve une sauvegarde du dossier précédent, extrais le nouveau ZIP dans un dossier distinct et lance `FrameVigie.exe`. Cette migration manuelle ne se fait qu’une fois. Les réglages du profil Windows sont conservés. L'ancien canal est conservé pour ne pas proposer un exécutable incompatible.

**Tests** : le correctif Peek a été confirmé sous Windows sur écran AOC dans la 0.30.34. Les tests automatisés de la 0.30.35, notamment des statistiques de capture, des données de capteurs, du paquet et du retour arrière, sont réussis. Les nouveaux détails graphiques de la 0.30.35 et les performances sur d'autres configurations restent à confirmer en conditions réelles.

SHA-256 du ZIP : `73253924ede89ca1b6070580a50ccec099b33b23d4400c0b716ba41d6fdddd10`

[Version historique 0.30.14](https://github.com/rjplante80-WestFPS/WestFPS/blob/main/downloads/WestFPS_0.30.14_x64.zip?raw=true)

Ce dépôt distribue uniquement les versions compilées. Le ZIP contient PresentMon et sa licence. Les noms des fabricants sont utilisés pour identifier le matériel; les badges sont des illustrations originales FrameVigie.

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
