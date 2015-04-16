-----Script updated as of April 15, 2015 with some improvements-----
This is my first writeup so forgive me if this page looks un-organized.

This page is basically going to discuss my recent script I wrote which essentially allows you to set up an ALTWFC based server on your very own Linux box. I've tested with a FRESH (yes this is the keyword to make this script work) install of Ubuntu, and even Raspbian Wheezy. This script is constantly being updated.

To get started make sure the git package is installed by running "apt-get install git"

Once you've installed git, you have to grab the repo that's hosting it (which includes the apache-host directory and it's files)
type:  

    git clone http://github.com/kyle95wm/dwc_network_server_emulator.git

You should see a file named "server-setup.sh" but you can't run it so type


    chmod +x server-setup.sh
then


    sudo chown root:root server-setup.sh

Now you're good to go!
Just call the script by typing 

    path/to/server-setup.sh 

however if you're already inside dwc_network_server_emulator then type


    ./server-setup.sh 
and follow the onscreen instructions and test

A fair word of warning: This script is still in it's testing stages so it might not work or some things might be broken. Please contact me if you're having problems. Remember, you must be on a FRESH/CLEAN installation of your favourite Linux flavour.









DOING IT ALL MANUALLY





So you wanna do it all manually as in hardcore? You got it!

Note that a lot of the steps here are actually what the script is doing, but a few things will be slightly different too since we're going off the official repo of the server maintained by Nagato


First order of business (you can just copy/paste these commands) you MUST be running an OS that supports apt-get (at least thats what I prefer) if you know how to work your own package manager, feel free to follow along.

Update the repos

    sudo apt-get update

Now you COULD perform a system upgrade, but I guess it really depends on you

    sudo apt-get upgrade



Once you've gotten your updates and upgrades out of the way, you need to install a few packages. Type:


    sudo apt-get install git python-2.7 python-twisted apache2 dnsmasq -y


Once the installation is completed go to your ~ directory (we call it the home folder)


    cd


The cd alone will bring you to your home folder FYI. Next type:



    git clone <insert address of github repo here>


So for example if we wanted to clone Nagato's repo we type

    git clone http://github.com/polaris-/dwc_network_server_emulator.git


if typed correctly you should see a bunch of text and eventually when done, you do an ls and find a folder with the name of the repository.

    cd dwc_network_server_emulator

is the command you need to type. From here go to the tools directory and then the apache-hosts by typing


    cd tools/apache-hosts/


The reason we're in apache-hosts is we need to copy all the files from that folder to /etc/apache2/sites-available. I won't put the commands EXACTLY because theres currently a pull request to change the file names to add a .conf extension onto the end of them to make them work with Apache. For example if there was a file called bans.nintendowifi.net.conf we type (the file name is obviously made yp)

    cp bans.nintendowifi.net.conf /etc/apache2/sites-available/bans.nintendowifi.net.conf


Keep typing that above command but substitute the name of each file (gamestats2, gamestats.etc)


Once we've copied the files, the next thing I like to tackle is the "nagging apache fqdn error". To do this we need to edit Apache's conf file and add a line at the bottom of it to tell Apache that our server is localhost. Don't worry I'll give you all the commands you need to type


    sudo nano /etc/apache2/apache2.conf


You can use whatever editor you want but nano is the easiest to use.

Add the line at the bottom of the file and have it say:


    ServerName localhost

THE LINE ABOVE IS CASE SENSITIVE!!!

Assuming you're using nano hit ctrl+x then y then enter to save and close the file


From here type

    sudo service apache2 restart


to restart Apache for the first time. You should see that it restarts fine without errors. However we're not even close to being done yet. We've only just gotten our foot in the door.


Next we need to type in a few commands to get Apache to work with our Nintendo sites we copied over earlier.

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


But wait, you're not done yet. Make sure that the script runs without error then open your internet browser on your localhost (it has to be done on the local host and not another computer) and go to 


    localhost:9009/banhammer

and put your login info you set a while ago. From here go to the whitelist page and put in whatever you want as the user ID, put the game ID whatever you want like (RMCJ) and the MAC to whatever you want without : so for example aaaaaaaaaaaaaa (the length doesn't matter) just make sure you can add SOMETHING to the white list database because its a bug in the current source code.


Now try connecting a console to the server by setting the DNS to the IP of your server and try connecting with a new profile for a supported game like Mario Kart Wii. It should not return any errors. If you're having problems please post an issue and we'll help walk you through it all