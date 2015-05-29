# Using the automated installer script

Grab a copy of the installer script:

    wget https://raw.githubusercontent.com/kyle95wm/dwc_network_installer/master/install.sh

Flag the script as executable:

    chmod +x install.sh

And run the script:

    sudo ./install.sh

Note: The script needs to run as root, as it has the capability to install various software necessary to run the server. It must also be run in your pwd (present working directory) otherwise the script will not let you run it. Your OS must support apt as a package manager for the script to run as well.

Note: Before attempting to run the master_server.py do an "ls -l" outside of the directory "dwc_network_server_emulator" and see if the git is being owned by root. If it IS you'll have to change this so that it is owned by you by typing:

    sudo chown yourusername:yourusername dwc_network_server_emulator/ -R

What this will do is recursively make every file inside of that directory owned by you and the group you're in (usually your username)

NOTE 2: The script is being maintained by me (kyle95wm) so please go to the dec_network_installer repo and post any issues you may have, or suggestions for new enhancements to the script.

# Installing manually

## Installing the Prerequisites

First make sure everything is up-to-date:

    sudo apt-get update
    sudo apt-get upgrade

Once you've gotten your updates and upgrades out of the way, you need to install a few packages:

    sudo apt-get install git python-2.7 python-twisted apache2 dnsmasq

Note: Depending on your Linux distribution, you may need one or more different commands here. The above line should work on Ubuntu, and can be used with very minor modifications on Debian (remove the `-2.7` on python). The important thing is that you end up installing:

* Apache
* Dnsmasq
* Python version 2
* The Twisted framework for Python
* Git

## Downloading the Server Scripts

Once the installation is completed go to your home directory by just typing:

    cd

Then clone this repository:

    git clone http://github.com/polaris-/dwc_network_server_emulator.git

This downloads a copy of the current state of the server scripts. It'll create a directory with the same name of the repository, so enter that with:

    cd dwc_network_server_emulator

## Setting up Apache

First, we'll set up Apache to forward all relevant requests to our server. There are some pre-made config files that you can use. Copy them to your Apache's sites-available dir by typing:

    sudo cp tools/apache-hosts/* /etc/apache2/sites-available

After that, to prevent a problem with Apache complaining about not being able to find the server's fully qualified domain name, we need to add a line into Apache's config file. Open it by typing:

    sudo nano /etc/apache2/apache2.conf

Add the following line at the bottom of the file. Warning, this is case-sensitive!

    ServerName localhost

Exit by pressing CTRL+X, then confirm your edits with Y and Enter.

Next, we'll enable the config files we copied over before. To do that, type:

    sudo a2ensite

It'll give you a list of choices and ask you which to enable. Unless you have any specific reason not to, you can most likely just enable all of them by answering with:

    *

Then, type:

    sudo a2enmod proxy proxy_http

This enables the reverse proxy functionality of Apache, which is needed for it to forward requests to and answers from our server.

Once all that is done, we can restart Apache with:

    sudo service apache2 restart

It should silently restart without errors.

## Setting up Dnsmasq

Edit Dnsmasq's config file with:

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