## Skills

```
"name": "nom de la compétence",
"stats":
[
  0,   // bonus ability
  0    // bonus stamina
]
```

## Objects

```
"name": "nom de l'objet",
"type": "inventory",        // "special", type d'inventaire de destination
"data":
[
  0,                        // bonus ability
  0,                        // bonus stamina
  0,                        // bonus gold
  0                         // bonus meal
]
```

## Button

Le bouton créé ici est un bouton sans options supplementaires. Pour plus d'infos, rendez-vous dans la partie CONDITIONS et EFFETS. Les textes générés sont adaptés en HTML, les balises de formatage sont donc aussi disponibles (<\i>, <\b>, <\u>, etc...).

```
"text": "texte du bouton",
"goToIndex": 1  ,            // OPTIONNEL, index du dialogue à jouer si ce bouton est cliqué (si null, -> suivant)
"sound": ["url", volume]     // OPTIONNEL, se lance une fois après un clic
```

## Dialogs

Les textes générés sont adaptés en HTML, les balises de formatage sont donc aussi disponibles (<\i>, <\b>, <\u>, etc...).

```
"title": "Nom du personnage",               // OPTIONNEL
"body": "Corps du dialogue",
"action": "Choisissez quoi lui répondre",   // OPTIONNEL
"music": ["url", volume],                   // OPTIONNEL
"buttons":
[
  // objet Button
],
"img": "img/isaac.png",                     // OPTIONNEL, image au milieu de l'écran
"background": "img/house.jpg",              // image de fond
"animation": "shake"                        // Animation du dialogue
```

## Player

Si `player` est initialisé à `null`, alors la partie n'aura pas l'HUD correspondant au joueur. Cela peut servir pour un Visual Novel plus simpliste. Pour remplir les listes, vous pouvez vous servir dans celles générées dans la partie `gameplay` ou simplement générer un nouvel objet.

```
"ability": "RANDOM,10,DICE",   // Ability de base du personnage
"stamina": 30,                 // Stamina de base du personnage
"meal": 1,                     // Nombre de repas par défaut dans l'inventaire du joueur
"gold": "RANDOM,0,20",         // Gold de base du joueur
"inventory":                   // Inventaire de base du joueur
[
  "gameboy",
  "RANDOM_IN_CLASS_UNIQUE"
],
"special":
[
  "RANDOM_IN_CLASS_UNIQUE"
],
"skills":                      // Compétences de base du joueur.
[
  "RANDOM_IN_CLASS"
]
```

## Sound & Music

```
[
  "Lien direct du son",
  volume                  // nombre entre 0 et 1
]
```