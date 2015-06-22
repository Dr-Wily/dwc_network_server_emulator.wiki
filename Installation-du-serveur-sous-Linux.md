# En utilisant le script d'installation automatique écrit par kyle95wm

Téléchargez le script d'installation ici avec la commande "wget" :

    wget https://raw.githubusercontent.com/kyle95wm/dwc_network_installer/master/install.sh

rendre le script exécutable :

    chmod +x install.sh

Lancez le script :

    sudo ./install.sh

Note : Le script a besoin des droits ROOT pour fonctionner correctement. Il installe divers paquets tel que Apache, Python, Bind... pour que le serveur puisse fonctionner. Il doit également être lancé depuis le répertoire où il a été télécharger (par exemple dans /root) sinon il ne fonctionnera pas. Vous devez également avoir l'outil de paquet APT d'installer avec les sources du dépot du serveur.

Note : avant de tenter de lancer "master_server.py" faites un "ls -l" sur le répertoire "dwc_network_server_emulator" et regardez si le propriétaire est root. Si c'est le cas, il est conseillé de le changer par un nom d'utilisateur qui n'est pas root :

    sudo chown yourusername:yourusername dwc_network_server_emulator/ -R

Ce n'est pas obligatoire si vous ouvrez une console en root et que vous lancé le serveur depuis celle-ci. Mais dans le cas d'un démarrage automatique ou d'un lancement du serveur autre que dans une console root, vous devrez effectuer ectte opération.

NOTE 2: le script est maintenu par kyle95wm si vosu constaté le moindre bug ou si vous avez des suggestion n'hésitez pas a poster tout ca dans la section "issue" du dépot dwc_network_installer.

# Installation manuelle

## Prérequis

Premièrement assurez vous que tout est a jour :

    sudo apt-get update
    sudo apt-get upgrade

Une fois cela fait, il y  besoin d'installer quelques paquets :

    sudo apt-get install git python-2.7 python-twisted apache2 dnsmasq

Note: Selon la version de linux vous aurez peu être besoin de taper des commandes suplémentaire. Les lignes suivante devraient fonctionné sur Ubuntu et autre "Debian-like" (retirez le `-2.7` pour python). Le plus important est d'installer les paquets suivants :

* Apache
* Dnsmasq
* Python version 2
* The Twisted framework pour Python
* Git pour le dépôt Github

## Téléchargement des script du serveur

Une fois les paquets installé allé dans votre répertoire Homme (ou /root si vous êtes loggé en root) en tapant :

    cd

Ensuite clonez ce dépot Github:

    git clone http://github.com/dr-wily/dwc_network_server_emulator.git

Cela va télécharger une copie du dépôt sur votre machine Linux. Elle sera installée dans le répertoire courant sous le nom de wc_network_server_emulator. Un fois le téléchargement effectuer entrez dans le répertoire en tapant :

    cd dwc_network_server_emulator

## Configuration d'Apache

Premièrement il faut configurer Apache pour qu'il renvois toute les requète vers le moteur du serveur. Les fichier de conf sont déja fait et utilisable tel quels. Copiez les dans le répertoire d'Apache "sites-available" en tapant (sudo est pour les utilisateurs d'Ubuntu, pas de Debian) :

    sudo cp tools/apache-hosts/* /etc/apache2/sites-available

Après cela, pour éviter qu'Apache vous renvois l'erreur qu'il ne trouve pas un nom de serveur pleinement qualifié (can't find server fully qualified domain name), il y a besoin d'ajouter une ligne au fichier de conf. Ouvrez-le avec votre éditeur préféré ou en tapant directement :

    sudo nano /etc/apache2/apache2.conf

Ajoutez la ligne suivant a la toute fin du fichier (attention c'est sensible à la casse) :

    ServerName localhost

Sortez de nano en tapant "CTRL+X", et confirmé la sauvegarde des modification en tapant "Y".

Ensuite on active la configuration du serveur WWFC que l'on a copier précédemment (le dépôt git). Tapez :

    sudo a2ensite

Vous aurez a choisir quel sont les sites que vous voulez activer. A moins d'avoir une raison particulière, vous pouvez tous les activer en tapant :

    *

Ensuite, il va faloir activé le mode reverse proxy d'apache qui va servir a répondre et à diriger les requêtes des consoles Wii ver le serveur :

    sudo a2enmod proxy proxy_http

Il faut enfin redémarré Apache en tapant :

    sudo service apache2 restart

Il devrait redémarrer sans erreur si tout va bien.

## Installation de DNSmasq

Dnsmasq va servir a rediriger les requète d'URL demandé par les Wii/DS vers votre serveur plutot que vers ceux de Nintendo. Éditez le fichier de configuration de Dnsmasq comme ceci :

    sudo nano /etc/dnsmasq.conf
    
Add the following line somewhere in the file, preferably below the provided example:

    address=/nintendowifi.net/[IP]

Instead of [IP] you should use your server's IP, either the local one if you just want to use the server within your LAN, or your actual external IP if you want people from the internet to connect to it.

For example, if your server's IP was 192.168.0.15, you'd write:

    address=/nintendowifi.net/192.168.0.15

You can find out your local IP by typing:

    hostname -I

Depending on your network and router, it may make sense to configure a static IP for your server. How you set this depends on your Linux distribution. On Debian or Ubuntu the relevant file to edit is `/etc/network/interfaces`.

Once you're done setting up, restart Dnsmasq with:

    sudo service dnsmasq restart

It should restart silently without errors.

## Create Admin Credentials

One last thing you can do before starting the server is create some administrator credentials so you can remotely login and perform actions such as banning. This is optional. To do so, create a file called `adminpageconf.json` next to the server script files.

    cd ~/dwc_network_server_emulator
    nano adminpageconf.json

The file should look like this:

    {"username":"yourusernamehere","password":"yourpasswordhere"}

Change this to whatever you want (as in, change the "yourusernamehere" and the "yourpasswordhere").

## Start the Server

Finally, start the server by typing:

    cd ~/dwc_network_server_emulator
    python master_server.py


Now you can try connecting to your server with any supported game! To do so, you must set your own server's IP (the one we previously used in the Dnsmasq configuration) as the Primary DNS Server in your DS' or Wii's Internet configuration.

Do note that you cannot connect to your own sever with a profile created on the official servers or any other server, and you cannot connect to any other server with a profile created on your server. You must delete your save file and/or the DS WFC profile every time you switch server.

If you run into issues, please ask in the #altwfc IRC channel in Rizon.