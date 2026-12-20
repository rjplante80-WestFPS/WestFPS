# FrameVigie (anciennement WestFPS)

Suivi des FPS et des capteurs pour Windows 11 x64, avec Sensor Panel pour écran secondaire.

## [Télécharger FrameVigie 0.30.2 stable pour Windows x64](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.30.2_x64.zip)

- Le SensorPanel essaie automatiquement de lire les FPS du pilote AMD pour le jeu détecté, sans activer la journalisation Adrenalin. Il revient au compteur de capture si le pilote ne fournit pas de mesure.
- Le 1 % Low et les autres statistiques **CAPT.** restent basés sur la capture PresentMon. Le libellé **FPS AMD** identifie la source du compteur; il n’indique pas si le Frame Gen est actif.
- La 0.30.2 a fonctionné avec et sans Frame Gen sur le PC du propriétaire. Les résultats dépendent du jeu et du pilote.

**Depuis une version plus ancienne** : quitte le jeu, ouvre **Mises à jour → Vérifier à nouveau**, puis installe la 0.30.2 proposée. Ce paquet contient le lecteur AMD intégré afin de rester compatible avec l’ancien installateur; la capture et le SensorPanel n’ont pas été modifiés.

**Si tu as déjà la 0.30.2**, rien à réinstaller. Pour une installation manuelle, quitte le logiciel complètement, extrais tout le ZIP dans un dossier séparé et lance `WestFPS.exe`. Les réglages restent dans ton profil Windows.

SHA-256 du paquet compatible avec le menu : `a0655d8d927cbe603cbf59bdd6e1a52c3ce5bd1d0fc8d1c02bb56b4e4f00d62c`.

[ZIP manuel original 0.30.2, conservé à l’identique](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.30.2_x64_manuel.zip) · [Version précédente 0.28.6](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.28.6_x64.zip)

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
