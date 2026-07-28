Projet : Les Chroniques d’Asteria

Un jeu d’aventure en vue du dessus inspiré des anciens Zelda, avec exploration, combats, donjons, objets, quêtes et sauvegarde en ligne.

Concept

Le joueur incarne un aventurier chargé de restaurer quatre cristaux élémentaires dispersés dans plusieurs régions :

forêt ;
désert ;
montagne ;
marais ;
village principal ;
donjons avec boss.

Chaque zone est créée avec Tiled. Le joueur doit explorer la carte, parler aux personnages, récupérer des objets, résoudre des énigmes et combattre des monstres.

Technologies
JavaScript

JavaScript gère le jeu dans le navigateur avec une bibliothèque comme Phaser.js :

déplacements du joueur ;
collisions ;
animations ;
combats ;
inventaire ;
affichage des cartes Tiled ;
dialogues ;
changement de zone ;
interface utilisateur.
Python

Python sert à créer l’API backend avec Flask ou FastAPI :

inscription et connexion ;
sauvegarde de la partie ;
gestion des quêtes ;
gestion de l’inventaire ;
classement des joueurs ;
récupération des données depuis MySQL ;
vérification des actions importantes.
MySQL

MySQL conserve les données du jeu :

comptes joueurs ;
progression ;
position actuelle ;
points de vie ;
objets ;
quêtes terminées ;
ennemis vaincus ;
temps de jeu ;
scores.
Tiled

Tiled permet de construire les cartes du jeu :

sols ;
murs ;
maisons ;
obstacles ;
coffres ;
portes ;
zones de téléportation ;
ennemis ;
personnages non joueurs ;
entrées de donjon.

Les cartes peuvent être exportées en format .json, puis chargées avec Phaser.

Fonctionnalités principales
Déplacement et exploration

Le personnage se déplace dans quatre directions avec les touches du clavier.

Il peut :

changer de carte ;
entrer dans des maisons ;
ouvrir des coffres ;
activer des interrupteurs ;
déplacer certains blocs ;
franchir des passages secrets.
Système de combat

Le joueur possède :

une épée ;
un bouclier ;
un arc ;
des bombes ;
des potions.

Les ennemis ont plusieurs comportements :

poursuite du joueur ;
déplacement aléatoire ;
attaque à distance ;
attaque au contact ;
protection temporaire.
Donjons

Chaque donjon contient :

plusieurs salles ;
des clés ;
des portes verrouillées ;
des énigmes ;
un mini-boss ;
un boss final ;
un objet spécial.

Exemple : dans le donjon de la forêt, le joueur obtient un grappin permettant d’atteindre de nouvelles zones.

Quêtes

Les personnages du village proposent des missions :

retrouver un objet perdu ;
vaincre un groupe de monstres ;
livrer une potion ;
sauver un personnage ;
explorer une grotte ;
récupérer une ressource rare.
Sauvegarde

À chaque point de sauvegarde, JavaScript envoie les données à l’API Python.













Organisation du projet

asteria-game/
│
├── backend/
│   ├── app.py
│   ├── config.py
│   ├── models/
│   ├── routes/
│   │   ├── auth.py
│   │   ├── saves.py
│   │   ├── inventory.py
│   │   └── quests.py
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   ├── src/
│   │   ├── main.js
│   │   ├── scenes/
│   │   │   ├── BootScene.js
│   │   │   ├── MenuScene.js
│   │   │   ├── WorldScene.js
│   │   │   └── DungeonScene.js
│   │   ├── entities/
│   │   │   ├── Player.js
│   │   │   ├── Enemy.js
│   │   │   └── NPC.js
│   │   ├── systems/
│   │   │   ├── CombatSystem.js
│   │   │   ├── InventorySystem.js
│   │   │   └── SaveSystem.js
│   │   └── api/
│   │       └── api.js
│   │
│   └── assets/
│       ├── maps/
│       ├── tilesets/
│       ├── sprites/
│       ├── sounds/
│       └── music/
│
└── database/
    └── schema.sql











Objets à placer dans Tiled

Ground
Decoration
Walls
Objects
Enemies
NPCs
Chests
Doors
Transitions
Collisions




Soro Michel
Assa JEAN
Yapi Franck

Depohi Elie

Soro a dragué Monica 