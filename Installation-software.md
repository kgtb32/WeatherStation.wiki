1. télécharger l'image os de raspbian lite pour raspberry https://www.raspberrypi.com/software/operating-systems/
Attention: L'image est à décompresser
2. brancher la carte sd dans le pc
3. formater la carte sd
Bien vérifier que toute la carte SD est bien modifiée
4. flasher l'image os dans la carte sd avec balenaetcher https://www.balena.io/etcher/
5. brancher la carte sd dans le raspberry pi
6. brancher le raspberry pi a un clavier et un écran
7. lancer le raspberry pi se connecter
> Nom d'utilisateur : pi

> mot de passe : raspberry

/!\ ATTENTION: Le clavier est en QWERTY (par défaut)
8. Pour changer la configuration du clavier executez la commande suivante 
> sudo dpkg-reconfigure keyboard-configuration
9. Il faut maintenant redémarrer le raspberry pi 
> sudo reboot
10. Il faut maintenant se connecter à internet pour pouvoir télécharger les paquets et utilitaires nécessaires
Pour se connecter :
> sudo raspi-config > System Options > Wireless-LAN > Entrez votre SSID (nom du réseau) et le PASSPHRASE (mot de passe)
11. Il faut ensuite activer certains paramètres sur votre pi.

> sudo raspi-config > interface > i2c > yes

> sudo raspi-config > system options > boot auto login > console autologin

Redémarrez votre pi

12 Il faut maintenant installer les utilitaires utiles au hotspot wifi
> cd /usr/local/sbin

> sudo wget https://raw.githubusercontent.com/rudiratlos/hotspot/master/hotspot

> sudo chmod +x hotspot

13 Il faut maintenant télécharger tous les paquets nécessaires pour faire fonctionner l'ensemble de la station météo.
> sudo apt update && sudo apt upgrade > y

> sudo apt install git python3-pip network-manager golang > y

14 Clonez ce dépot dans le dossier WeatherStation sur le dossier home de pi 
le chemin doit être le suivant : 
> /home/pi/WeatherStation
15. Installation de la librairie firebase
> cd /tmp

> git clone https://github.com/sgarciac/fuego.git

> cd fuego

> go build 

> cp fuego ~/WeatherStation/raspberry/
16. Installation des librairies python
> sudo pip3 install dht11 board Adafruit_CircuitPython_BMP280 flask
17. Mise en place des services
> sudo cp ~/WeatherStation/raspberry/hotspot-wifi/weatherstation.service /lib/systemd/system/

> sudo cp ~/WeatherStation/raspberry/hotspot-wifi/ButtonService.service /lib/systemd/system/

> sudo cp ~/WeatherStation/raspberry/hotspot-wifi/hotspot-wifi.service /lib/systemd/system/

> sudo systemctl daemon-reload

> sudo systemctl enable ButtonService

18. Mise en place de la configuration du hotspot wifi
> sudo hotspot setup

vous pouvez modifier la configuration du hotspot wifi (nom / mot de passe ...) en modifiant le fichier hostapd.conf
> sudo nano /etc/hostapd/hostapd.conf 

## Installation par méthode dd
La méthode d'installation par la commande `dd` sera utilisée si vous disposez d'un blocage lors de l'installation ou si vous ne souhaitez pas installer par vous même la station météo.
Cette méthode à été testée sous **linux** avec un **raspberry pi 3b+**



1. Téléchargez votre image disque depuis ce github
2. repérez l'uid de votre carte micro SD. 
> lsblk
3. executez la commande suivante en remplaçant <UID> par l'ui de votre disque.
> sudo dd if=<image disque> of=/dev/<uid> bs=4M

ATTENTION ! Avant d'executer cette commande, veillez à bien utiliser le bon disque dur (vérifiez 3x au minimum)