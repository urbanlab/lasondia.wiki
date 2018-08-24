## Prérequis:
* Python 3.6 et supérieur (et gestionnaire de paquets pip associé)
* NodeJS
* Git
* Mozilla Firefox
* Eventuellement Linux (lasondia a été créée et testée sous Ubuntu 16.04, il n'est pas garanti que tout fonctionne sous un autre OS).

## Installation (ligne de commande):
1. Cloner le répertoire Github sur son ordinateur:
   * `git clone https://github.com/urbanlab/lasondia.git lasondia`
2. Télécharger les node-modules nécessaires pour faire fonctionner l'application:
   * `cd lasondia/Node`
   * `npm install`
3. Télécharger les dépendances Python de *pyAudioAnalysis*:
   * `pip install numpy matplotlib scipy sklearn hmmlearn simplejson eyed3 pydub`
4. Installer la version de *pyAudioAnalysis* utilisée par lasondia:
   * `cd python_code/pyAudioAnalysis`
   * `pip install -e .`
5. Relancer la console. Le projet devrait maintenant être installé avec succès.

## Configuration de l'adresse IP
Dans lasondia,l'adresse IP du serveur est codée en dur dans les pages web clientes. Pour utiliser cette application sur un nouvel ordinateur, il faut modifier ces adresses pour qu'elles correspondent à l'IP de la nouvelle machine-serveur:

* Ouvrir `lasondia/Node/src/all_pages/navbar.html` dans un éditeur de texte. Relever l'adresse IP qui y figure sur les liens (exemple: `192.168.71.183`). Soit IP_precedente cette adresse.
* Relever l'adresse IP de l'ordinateur en utilisant la commande `ifconfig` . Soit IP_suivante cette adresse.
* Se rendre dans le dossier `lasondia/Node` et entrer: `./adapt_IP.sh IP_precedente IP_suivante` (il pourra être nécessaire de rendre adapt_IP.sh exécutable avec `chmod +x adapt_IP.sh`).

## En cas de problème lors de l'installation:
* Vérifier que la version de Python utilisée est bien Python3: `python --version`, `pip --version`. Le cas échéant utiliser pip3 au lieu de pip pour installer les modules, et régler la version de Python par défaut sur Python3.
* Tenter d'utiliser `sudo` pour les commandes pip
* A l'étape 3, vérifier pour chaque module s'il est déjà installé (normalement, pour Python3, les modules numpy, matplotlib et scipy sont installés nativement, tenter de les réinstaller peut échouer). Installer les modules 1 par 1.

