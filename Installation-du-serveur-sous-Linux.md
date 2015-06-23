# En utilisant le script d'installation automatique écrit par kyle95wm

Téléchargez le script d'installation ici avec la commande "wget" :

    wget https://raw.githubusercontent.com/kyle95wm/dwc_network_installer/master/install.sh

rendre le script exécutable :

    chmod +x install.sh

Lancez le script :

    sudo ./install.sh

Note : Le script a besoin des droits _ROOT_ pour fonctionner correctement. Il installe divers paquets tel que Apache, Python, Bind... pour que le serveur puisse fonctionner. Il doit également être lancé depuis le répertoire où il a été télécharger (par exemple dans _/root_) sinon il ne fonctionnera pas. Vous devez également avoir l'outil de paquet APT d'installer avec les sources du dépôt du serveur.

Note : avant de tenter de lancer "_master_server.py_" faites un "_ls -l_" sur le répertoire "_dwc_network_server_emulator_" et regardez si le propriétaire est root. Si c'est le cas, il est conseillé de le changer par un nom d'utilisateur qui n'est pas root :

    sudo chown yourusername:yourusername dwc_network_server_emulator/ -R

Ce n'est pas obligatoire si vous ouvrez une console en root et que vous lancez le serveur depuis celle-ci. Mais dans le cas d'un démarrage automatique ou d'un lancement du serveur autre que dans une console root, vous devrez effectuer cette opération.

NOTE 2: le script est maintenu par kyle95wm si vous constatez le moindre bug ou si vous avez des suggestion n'hésitez pas a poster tout ça dans la section "issue" du [dwc_network_installer](https://github.com/kyle95wm/dwc_network_installer).

# Installation manuelle

## Prérequis

Premièrement assurez vous que tout est a jour :

    sudo apt-get update
    sudo apt-get upgrade

Une fois cela fait, il y a besoin d'installer quelques paquets :

    sudo apt-get install git python-2.7 python-twisted apache2 dnsmasq

Note: Selon la version de linux vous aurez peu être besoin de taper des commandes supplémentaires. Les lignes suivantes devraient fonctionner sur Ubuntu et autres "Debian-like" (retirez le `-2.7` pour python). Le plus important est d'installer les paquets suivants :

* Apache
* Dnsmasq
* Python version 2
* The Twisted framework pour Python
* Git pour le dépôt Github

## Téléchargement des script du serveur

Une fois les paquets installés allez dans votre répertoire Homme (ou /root si vous êtes loggé en root) en tapant :

    cd

Ensuite clonez ce dépot Github:

    git clone http://github.com/dr-wily/dwc_network_server_emulator.git

Cela va télécharger une copie du dépôt sur votre machine Linux. Elle sera installée dans le répertoire courant sous le nom de _dwc_network_server_emulator_. Un fois le téléchargement effectué entrez dans le répertoire en tapant :

    cd dwc_network_server_emulator

## Configuration d'Apache

Premièrement il faut configurer Apache pour qu'il renvois toute les requêtes vers le moteur du serveur. Les fichiers de conf sont déjà fait et utilisables tel quels (présent dans le répertoire _tools/apache-hosts_ de _dwc_network_server_emulator_. Copiez les dans le répertoire d'Apache "_sites-available_" en tapant (sudo est pour les utilisateurs d'Ubuntu, pas de Debian) :

    sudo cp tools/apache-hosts/* /etc/apache2/sites-available

Après cela, pour éviter qu'Apache vous renvois l'erreur qu'il ne trouve pas un nom de serveur pleinement qualifié (_can't find server fully qualified domain name_), il y a besoin d'ajouter une ligne au fichier de conf. Ouvrez-le avec votre éditeur préféré ou en tapant directement :

    sudo nano /etc/apache2/apache2.conf

Ajoutez la ligne suivant a la toute fin du fichier (attention c'est sensible à la casse) :

    ServerName localhost

Sortez de nano en tapant "CTRL+X", et confirmez la sauvegarde des modification en tapant "Y".

Ensuite on active la configuration du serveur WFC que l'on a copié précédemment (le dépôt git). Tapez :

    sudo a2ensite

Vous aurez à choisir quel sont les sites que vous voulez activer. A moins d'avoir une raison particulière, vous pouvez tous les activer en tapant :

    *

Ensuite, il va falloir activer le mode reverse proxy d'Apache qui va servir à répondre et à diriger les requêtes des consoles Wii ver le serveur :

    sudo a2enmod proxy proxy_http

Il faut enfin redémarrer Apache en tapant :

    sudo service apache2 restart

Il devrait redémarrer sans erreur si tout va bien.

## Installation de DNSmasq

Dnsmasq va servir à rediriger les requêtes d'URL demandées par les Wii/DS vers votre serveur plutôt que vers ceux de Nintendo. Éditez le fichier de configuration de Dnsmasq comme ceci :

    sudo nano /etc/dnsmasq.conf
    
Ajoutez la ligne suivante dans le fichier de conf, de préférence comme l’exemple ci-après :

    address=/nintendowifi.net/[IP]

_[IP]_ est à remplacer par l'adresse IP de votre serveur si vous désirez l'utiliser pour le jeu en LAN, ou par votre adresse IP externe (celle fourni par votre FAI) si vous prévoyez d'en faire un serveur pour du jeu Online. ( dans ce cas, n'oubliez pas d'ouvrir les port nécessaires pour que les clients Wii ou DS puissent joindre votre serveur depuis l’extérieur)

par exemple, si l'adresse IP de votre serveur est 192.168.0.15, vous devez mettre dans le fichier dnsmasq.conf :

    address=/nintendowifi.net/192.168.0.15

Pour connaitre l'IP de votre serveur (si vous ne l'avez pas configurée et qu'elle est attribuée par DHCP) :

    hostname -I

Il est conseillé d'éditer le fichier `/etc/network/interfaces` qui est le fichier de configuration du réseau sous Debian/Ubuntu, pour y régler une adresse IP fixe. Sinon, à chaque changement d'IP le serveur WFC ne sera pas en mesure de router correctement le trafique réseau.

Une fois que DNSmasq est configuré, redémarrez le :

    sudo service dnsmasq restart

Il devrait redémarrer sans erreur.

## Création de l'accès administrateur

La dernière chose a faire avant de démarrer le serveur est de créer les accès administrateur pour utiliser le système de bannissement et observer les connexions via un navigateur Web. Ce n'est pas obligatoire pour le bon fonctionnement du serveur WFC, mais c'est tout de même bien pratique pour voir qui/quoi est connecté.
Vous devez créer un fichier nommé _adminpageconf.json_ qui sera placé dans le répertoire _/dwc_network_server_emulator_. Pour cela :

    cd ~/dwc_network_server_emulator
    nano adminpageconf.json

Le contenu du fichier _adminpageconf.json_ doit être le suivant :

    {"username":"votre_nom_d_utilisateur","password":"votre_mot_de_passe"}

Adaptez ces paramètres avec ce que vous voulez (changez le champs "votre_nom_d_utilisateur" et le champs "votre_mot_de_passe").

## Démarrage du serveur

A présent, vous pouvez démarrer votre serveur WFC en tapant :

    cd ~/dwc_network_server_emulator
    python master_server.py

Pour vérifier que votre serveur fonctionne correctement, vous devez aller dans les paramètres Internet de la Wii. Pour cela réglez une connexion avec une adresse IP dans le même sous réseau que votre serveur. Si par exemple votre serveur WFC à l'iP suivante : 192.168.0.15

Vos Wii devront avoir une IP de ce genre 192.168.0.xxx (xxx compris entre 1 et 254, en excluant 15). Les DNS de la Wii devront être réglés sur l'IP de votre serveur (ici 192.168.0.15). Voici une configuration type sur une Wii :

*IP : 192.168.0.20
*Masque : 255.255.255.0
*Passerelle : 192.168.0.15
*DNS1 : 192.168.0.15
*DNS2 : 192.168.0.15

Une fois les paramètres réseaux configurés sur la Wii vous pouvez effectuer un test de connexion. Pour que le test soit concluant soyez sur de ne PAS être connecté à Internet.

Regardez les logs de votre serveur, lors du test de connexion vous devriez voir apparaitre le paquet de test de connexion de la Wii. Si c'est le cas, la Wii vous renverra un test de connexion réussi. Dans le cas contraire vérifiez la connexion Wifi et/ou vos paramètres réseau. (il est préférable de faire un test sur une connexion câblée avec l’adaptateur réseau Wii USB a RJ-45).
  
ATTENTION : vous ne pouvez pas vous connectez à votre serveur WFC avec un profile de sauvegarde créé sur les serveurs de Nintendo. Vous devez effacer votre sauvegarde (Wii) / profile (sur DS) et en créer un nouveau.