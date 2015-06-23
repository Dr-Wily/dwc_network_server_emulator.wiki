Un serveur de test est disponible à l'adresse suivante **104.131.93.87**. Ce serveur est encore en cours de développement et peut être redémarré à tout moment.

Bien que ce dépôt soit une copie de celui de Polaris, il est plus spécialement dédié à Mario Kart Wii (la version de Mario Kart DS possède un mode LAN et n'a donc pas besoin du serveur pour le jeu en local).

Soyez certain d'avoir effacé votre sauvegarde WFC avant de vous connecter. Vous devez créer une nouvelle sauvegarde pour les jeu Wii et un nouveau profile pour les jeux DS. Pour la DS, une Action Replay DS(i), un Linker ou un émulateur est requis. Pour la Wii/Wii U, le Homebrew Channel doit être installé.

### Problèmes / codes d'erreurs 
Si vous rencontré le moindre problème et que vous obtenez un code d'erreur allez voir à la page [[Troubleshooting]].


### Nintendo Wii/Wii U Configuration  
**NOTE :** Vous devez préalablement installé la chaine Homebrew Channel. Sachez que l'installation de cette chaine annule la garantie de votre console. Y comlpris celle de la WiiU avec la Virtual Wii. Il est conseillé d'effectuer un backup de la NAND de votre Wii (la mémoire interne de la console) si vous conservez vos sauvegardes. En effet, vous devez effacer votre sauvegarde de Mario Kart Wii sans quoi vous ne pourez pas vous connecté au serveur WFC. Pour vous connecter au serveur de test :

1. Allez dans les paramètres internet de votre the Wii/Wii U.  
2. Réglez le paramétrage automatique des DNS  sur "non".  
3. Insérez **104.131.93.87** pour le DNS primaire et secondaire.  
4. Sauvegardez les paramètres et effectuez un test de connexion. La Wii devrait un test résussi. Sur la WiiU vous pouvez choisir "Fin" pour passer le test de connexion. Sur Wii le test de connexion est obligatoire pour valider la connexion à utilisée par les jeux.  
5. Installez [brainslug](http://save-nintendo-wifi.com/brainslug.zip) sur votre SD card. Il vous suffit de l'extraire à la racine de votre SD card. (ne fonctionne pas depuis une clef USB). Brainslug va patcher votre jeu à la volée pour désactiver le SSL afin d'utiliser des serveurs WFC alternatif. Brainslug est dédier aux jeu originaux.   
6. Démarrez Brainslug à partir du Homebrew Channel et insérez le DVD du jeu dans la Wii.  

#### USB Loader GX
Brainslug ne sert que pour les jeux originaux sur DVD. Si vous utiliser une clef USB ou une carte SD pour démarrer vos jeux sur la Wii il faudra alors utiliser le patch "_no SSL_" d'USB Loader GX.

USB Loader GX Intègre ce patch qui désactive les transactions SSL, il est désactivé par défaut vous devez l'activer. Soit via la configuration générale du loader ("_paramètre du loader_" s'applique a tous les jeux) soit dans la configuration spécifique au jeu, s'applique à un seul jeu.

Une autre méthode pour désactiver la cryptage SSL consiste à utiliser les code Ocarina (merci à FIX94 de GBAtemp pour avoir trouvé ce code): [Ocarina Code](http://save-nintendo-wifi.com/wii-nossl-ocarina.txt) | [Source](http://save-nintendo-wifi.com/wii-nossl-ocarina.7z)  

La désactivation du cryptage SSL est obligatoire pour que la connexion aux serveurs alternatifs puisse s’effectuer correctement.