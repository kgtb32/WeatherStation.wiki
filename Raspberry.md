1. télécharger l'image os de raspbian lite pour raspberry https://www.raspberrypi.com/software/operating-systems/
Attention: L'image est à décompresser
2. brancher la carte sd dans le pc
3. formater la carte sd
Bien vérifier que toute la carte SD est bien modifiée
4. flasher l'image os dans la carte sd avec balenaetcher https://www.balena.io/etcher/
5. brancher la carte sd dans le raspberry pi
6. brancher le raspberry pi a un clavier et un écran
7. lancer le raspberry pi se connecter
Nom d'utilisateur : pi
mot de passe : raspberry
8. taper sudo raspi-config puis aller dans les réglage pour se connecter au wifi
System Options > Wireless LAN
9. installer les paquets suivants : git, network-manager python3-pip
> sudo apt install git network-manager python3-pip 
10. verifier la version de python
> python3 --version 
Python doit être au moins en version > 3.7.3
11. Installer les dépendances de python nécessaires au fonctionnement des capteurs 
> pip3 install gpio(pour contrôler les pine individuellement)

> pip3 install Adafruit_DHT(pour gérer le capteur qui gère la température et l'humidité)

> pip3 install Adafruit_BMP.BMP280(pour le capteur qui gère la pression, la température et altitude)
