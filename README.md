# FrameVigie (anciennement WestFPS)

Suivi des FPS et des capteurs pour Windows 11 x64, avec SensorPanel pour écran secondaire.

## [Télécharger FrameVigie 0.32.1 pour Windows x64](https://github.com/rjplante80-WestFPS/WestFPS/blob/main/downloads/FrameVigie_0.32.1_x64.zip?raw=true)

### Version officielle 0.32.1 — Cyber Command Optimization Update

- SensorPanel Cyber Command : Cyber Blue, Red Devil et Stealth, visuels matériels 2D/2.5D, cadrans, graphiques et tuiles personnalisables. Présentation classique conservée.
- Ultra Gaming Eco : cadence visuelle adaptative en jeu et capture FPS séparée du rafraîchissement graphique.
- Self Monitor : consommation de FrameVigie, historique et couverture des mesures disponibles.
- Diagnostic des capteurs, reconnexion espacée aux sources compatibles, continuité visuelle des cadrans jusqu'à trois secondes avec indicateur ~.
- Mesures CPU + GPU, températures SSD et DDR5, ressources, historiques, benchmarks et rapports de bug privés.
- FrameVigie Remote n'est pas inclus.

**Limite connue : Frame Generation.** Les FPS AMD/affichés capturés et les FPS de présentation sont distingués. « FG probable · non typé » indique une signature compatible avec le FG, sans confirmation explicite du pilote. Avec FG actif, les 1 % et 0,1 % Low de présentation ne représentent pas nécessairement toutes les images affichées générées. Les lows du flux affiché FG ne sont pas entièrement validés. Les mesures inconnues ne sont pas inventées.

**Mises à jour intégrées** : depuis les versions utilisant `FrameVigie.exe`, ferme le jeu, ouvre **Mises à jour → Vérifier à nouveau → Installer**. S'il s'agit de la Beta 4 de 0.32.1, elle porte déjà le même numéro de version logicielle : télécharge le ZIP officiel manuellement pour obtenir l'en-tête final.

**Migration depuis WestFPS.exe (0.30.14 et antérieures)** : quitte entièrement le logiciel près de l’horloge, conserve une sauvegarde du dossier précédent, extrais le nouveau ZIP dans un dossier distinct et lance `FrameVigie.exe`. Cette migration manuelle ne se fait qu'une fois. L'ancien canal reste inchangé pour ne pas proposer un exécutable incompatible.

**Validation :** promotion autorisée de la Beta 4, avec la limite FG documentée. Tests automatisés de parité de capture, continuité des cadrans, capteurs, dispositions et Eco effectués hors Windows. Les objectifs d'impact CPU/GPU/RAM/FPS ne sont pas certifiés sur toutes les configurations. Les mesures de Self Monitor peuvent être partielles; le sous-total CPU + GPU n'est pas une mesure à la prise.

SHA-256 du ZIP : `21a9cd32e68eddd6a07edf61fca4ac6fcd03a09f75a4d2d75911700770ed6ada`

### Versions précédentes

- [FrameVigie 0.30.35 (archive)](https://github.com/rjplante80-WestFPS/WestFPS/blob/main/downloads/FrameVigie_0.30.35_x64.zip?raw=true)
- [WestFPS / FrameVigie 0.30.14 (migration historique)](https://github.com/rjplante80-WestFPS/WestFPS/blob/main/downloads/WestFPS_0.30.14_x64.zip?raw=true)

Ce dépôt distribue uniquement les versions compilées. Le ZIP contient PresentMon et sa licence. Les illustrations matérielles sont originales ou génériques.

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
