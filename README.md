# WestFPS

Outil portable de suivi des FPS et des capteurs pour Windows 11 x64, avec Sensor Panel pour écran secondaire.

## [Télécharger WestFPS 0.24.0 pour Windows x64](https://raw.githubusercontent.com/rjplante80-WestFPS/WestFPS/main/downloads/WestFPS_0.24.0_x64.zip)

Quitte WestFPS depuis l’icône près de l’horloge, extrais le ZIP au complet dans un dossier où tu peux écrire et ouvre **WestFPS.exe**. Garde PresentMon.exe à côté. Pour la première mise à niveau depuis la version 0.23.0 ou une version antérieure, utilise le ZIP ci-dessus.

À partir de la version 0.24.0, WestFPS consulte `latest.txt` sur GitHub au démarrage. Clique sur **Mises à jour** pour lire les notes et décider de l’installation. La sauvegarde se trouve dans le dossier **Sauvegardes**. Les réglages restent dans le profil Windows.

## Version 0.24.0

### NOUVEAUTÉS

- Vérification au démarrage et bouton Mises à jour.
- Courbe du débit, progression, volume reçu et temps restant estimé.
- Contrôle SHA-256, sauvegarde et redémarrage après confirmation.

### BOGUES CORRIGÉS

- Le mode auto respecte les jeux mémorisés dont le nom ressemble à celui d’un lanceur.
- Alterner entre deux fenêtres non reconnues ne relance plus la détection en boucle pendant le délai de 30 secondes.

## Vérification

SHA-256 du ZIP

`0e3c97fc24b15de40e872e0d564e70ca05ce15d55081c1a214ee1cd224735ce6`

Le paquet comprend PresentMon et sa licence. Ce dépôt distribue uniquement les versions compilées de WestFPS.
