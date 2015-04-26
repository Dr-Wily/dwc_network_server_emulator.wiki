# Using the automated installer script

Grab a copy of the installer script:

    wget https://raw.githubusercontent.com/kyle95wm/dwc_network_installer/master/install.sh

Flag the script as executable:

    chmod +x install.sh

And run the script:

    sudo ./install.sh

Note: The script needs to run as root, as it has the capability to install various software necessary to run the server.

# Installing manually

## Installing the Prerequisites

To use the commands listed here as-is, you need to use a Linux distribution that uses APT as its package manager. If you want to use a different distribution you'll need to figure out how to install software yourself.

First make sure everything is up-to-date:

    sudo apt-get update
    sudo apt-get upgrade

Once you've gotten your updates and upgrades out of the way, you need to install a few packages:

    sudo apt-get install git python-2.7 python-twisted apache2 dnsmasq

## Downloading the Server Scripts

Once the installation is completed go to your home directory by just typing:

    cd

Then clone this repository:

    git clone http://github.com/polaris-/dwc_network_server_emulator.git

This downloads a copy of the current state of the server scripts. It'll create a directory with the same name of the repository, so enter that with:

    cd dwc_network_server_emulator

## Setting up the Server

First, we'll set up Apache to forward all relevant requests to our server. There are some pre-made config files that you can use. Copy them to your Apache's sites-available dir by typing:

    cp tools/apache-hosts/* /etc/apache2/sites-available

After that, to prevent a problem with Apache complaining about not being able to find the server's fully qualified domain name, we need to add a line into Apache's config file. Open it by typing:

    sudo nano /etc/apache2/apache2.conf

Add a line at the bottom of the file. Warning, this is case-sensitive!

    ServerName localhost

Exit by pressing CTRL+X, then confirm your edits with Y and Enter.

Restart Apache with:

    sudo service apache2 restart

It should silently restart without errors.

Next, we need to type in a few commands to get Apache to work with our Nintendo sites we copied over earlier.

    a2ensite

and

    a2enmod


are the 2 main commands but theres more to them than that.


First, just like the copy command, substitute the different site names in when entering the command for a2ensite. The beauty now is that you can throw all the sites into one line in the CLI and it will activate all 4 hosts at once

    a2ensite site1 site2 site3 site4

etc etc. Hell you could just copy/paste the "list" apache gives you when you don't enter anything after a2ensite. However you do it is up to you.


Now we're halfway there. We need to use 

    a2enmod

to enable some modules to make Apache restart without errors. I don't want to get into the technical details, but these sites are a "reverse proxy" if that means anything to you technically educated in Apache.

    a2enmod proxy proxy_http

This should enable all the modules required for the server to work.


Hold on! You think we're done?!?!? Think again! We still need to set up............. our DNS server.

This one is actually REALLY easy, but it took me a few times to figure out in the beginning.


Edit the

    /etc/dnsmasq.conf

file and add the line to the bottom of the file that says:

    address=/nintendowifi.net/$IP

replace $IP (this was actually copy/pasted from one of the lines in the script) with EITHER your public IP (the one your ISP gives you) or your local machine's IP if you choose to only plan this server on your LAN

For example if my IP was 12.34.56.78 then my line in the file would look like:

    address=/nintendowifi.net/12.34.56.78



Now to top everything off restart all your services

    sudo service apache2 restart

    sudo service dnsmasq restart

You shouldn't get any errors.


One LAST thing you need to do is go back to your dwc_network_server_emulator folder located in ~

    cd

    cd dwc_network_server_emulator

You need to create a file in that folder named "adminpageconf.json" and it should look like

    {"username":"yourusernamehere","password":"yourpasswordhere"}

Change this to whatever you want (as in change the yourusernamehere and the yourpasswordhere parts)


Now for the fun part,

    python master_server.py

Now try connecting a console to the server by setting the DNS to the IP of your server and try connecting with a new profile for a supported game like Mario Kart Wii. It should not return any errors. If you're having problems please post an issue and we'll help walk you through it all