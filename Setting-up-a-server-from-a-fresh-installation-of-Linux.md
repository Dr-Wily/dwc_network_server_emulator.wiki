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


TO COME SOON - a tutorial for doing all this manually if you're so interested in learning how this works or if you already have a configured system with other things on it