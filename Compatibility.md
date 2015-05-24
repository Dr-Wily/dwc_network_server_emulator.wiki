**Other languages:** [[中文|Compatibility (中文)]]

There's a complete list of WFC compatible games (Wii, NDS/i) from English regions over at Nintendo's site:
http://www.nintendo.com/consumer/gameslist/en/games-wifi.jsp
  
In addition, Wikipedia contains an outdated list of WFC compatible games from different regions that can be tested: http://en.wikipedia.org/wiki/List_of_Nintendo_DS_Wi-Fi_Connection_games  


  
Please note that any game that require additional game-specific servers will not work or will have missing/limited functionality including but not limited to things such as leaderboards or user-created content. Those are outside of the scope of this server but contributions to include support for those games are more than welcome. Such games will have a note down below.
  
The following games have been tested with varying results.  

Working is defined as matchmaking and friend games being playable.   
  
### **Nintendo DS**  

| Game | Status | Notes|
| ------- | :----: | ----- |
| Advance Wars: Days of Ruin (U) | Working | |
| Big Bang Mini (U/E) | Not Working | Requires additional gamestats server to work. |
| Bomberman Land Touch! 2 (U) | Working | |
| Castlevania: Portrait of Ruin (E) | Working | |
| Club House Games (U) | Working | |
| Cookie & Cream (E) | Working | |
| Custom Robo Arena (U) | Working | Emulator has timing issues (0.9.9) and stops at searching. Real consoles work fine. |
| Dawn of Heroes (U) | Working | |
| Diddy Kong Racing DS (U) | Working | |
| Dragon Quest Monsters Joker 2 (U) | Working | Wifi Battles only, not the World Monster Championship. |
| Dramatic Dungeon - Sakura Taisen - Kimi Aru ga Tame (J) | Working | |
| Elebits: The Adventures of Kai and Zero (U) | Working | |
| Final Fantasy Crystal Chronicles: Echoes of Time (U/E) | Working | WFCReplay 0.5 fails to generate working patch (19/05/2015) | | 
| Final Fantasy Fables: Chocobo Tales (U, E) | Working | |
| Fire Emblem: Shadow Dragon (U) | Working | |
| Fossil Fighters : Champions (U) | Working | Team Battles fail |
| Gauntlet (U, E) | Working | |
| Jet Impulse (J) | Working | |
| Jump Ultimate Stars (J) | Working | Voice chat untested |
| The Legend of Zelda: Phantom Hourglass (U, E) | Working | |
| Mario & Sonic at the Olympic Winter Games | Partialy Working | Rankings are not saved on server. |
| Mario Kart DS (U, E) | Working | Emulators do not work due to timing issues. Works fine with real console |
| Mario vs. Donkey Kong - Mini-Land Mayhem! (U) | Not Working | Uses unemulated server functions to share level editor stages.|
| Metroid Prime Hunters (U, J) | Working | Voice chat untested |
| Monster Rancher DS (U) | Working | |
| Panzer Tactics DS (E) | Working | WFCReplay 0.5 fails to generate working patch (1/07/2014) |
| Picross 3D (U) | Working | |
| Phantasy Star Zero (U) | Working | |
| Planet Puzzle League/Puzzle League DS (U, E) | Working | |
| Pokémon Black, White, Black 2, and White 2 | Partially working | Wi-Fi Club, GTS, Subway and battle videos work. Random Matchup players aren't being matchmade. Game Sync and Rating Battles are not implemented. See https://github.com/mm201/pkmnFoundations for the latest progress. |
| Pokémon Diamond & Pearl | Working | |
| Pokémon Mystery Dungeon Explorers of Time (U, E) | Partially working | (U) version supports Wonder Mail but needs gamestats server for Trade Team.  (E) doesn't seem to be able to connect at all (Error code 52100) |
| Pokémon Platinum, HeartGold & SoulSilver | Partially working | Wi-Fi Plaza and trainer rankings are not implemented. |
| Prey The Stars (U) | Working | |
| Puyo Puyo!! 20th Anniversary (J) | Working | |
| Puzzle Bobble Galaxy (E) | Working | |
| Ragnarok DS (U) | Working | |
| Rune Factory 3 (J) | Not working | Keep 60000 even after rebuilding NWFC settings properly. It's a Wi-Fi score ranking service which requires players uploading scores to server. But it seems that the service doesn't exist on DWC at the moment. |
| Sonic & Sega All-Stars Racing (U) | Working | |
| Sonic Colours (E) | Working | |
| Space Invaders Extreme 2 (U) | Working | |
| Star Fox Command (U) | Working | |
| Steal Princess (U) | Working | |
| Tetris DS (U) | Working | |
| Tony Hawk's American Sk8land (U) | Not working | Community features require additional custom server |
| WarioWare D.I.Y (U) | Working | Can Retrieve games |
| Worms: Open Warfare 2 (U/E) | Working | |
| Yu-Gi-Oh! 5D's World Championship 2009 - Stardust Accelerator (E/U/J) | Working | |
| Yu-Gi-Oh! 5D's World Championship 2011 - Over the Nexus (E/U/J) | Not working | Requires additional gamestats server to work |


Note that *all* DS games (other than the Pokémon GTS) will give error 52200 when attempting to reconnect after exiting. See [#30](https://github.com/polaris-/dwc_network_server_emulator/issues/30).

Another note: All Disney DS games with the DGamer.com service got their online features removed (at least the ones through DGamer) in 2013 when Disney shut it down. (Ex. Alice in Wonderland, Club Penguin etc.)

### **Wii**  
| Game | Status | Notes |
| ------- | :----: | ----- |
| Battalion Wars 2 (U) | Working | | 
| Dragon Ball Z: Budokai Tenkaichi 3 (E) | Working | Seems to be very dependent on low latency between players |
| Eldar Saga (E) | Not Working | Requires further testing (15/03/2015) |
| Endless Ocean (U) | Working | Needs to be tested again |
| Endless Ocean 2: Adventures of the Deep (U) | Working | |
| Mario Kart Wii (E) | Working | |
| Mario Strikers Charged (U) | Not Working | Fails at "getting statistics" with 98020. |
| Raving Rabbids: Travel in Time (U) | Not Working | Fails to connect with 24101. |
| Samurai Warriors 3 (E) | Working | |
| Super Smash Bros: Brawl (U) | Working | |
| Tatsunoko VS. Capcom: Ultimate All Stars (U) | Working | |
| Tetris Party Deluxe (E) | Working | |
| Worms: Battle Islands (U) | Not Working | Fails to connect with 98020. |