Les données suivantes sont à mettre en plus des autres options d'un bouton. Les effets ne se déclenchent que si les conditions d'un bouton sont validées.

## REMOVE_OBJECT
Supprime un objet d'un inventaire du joueur lors du passage à la scène suivante. Supprime également ses effets sur le joueur.
```
"effect": "REMOVE_OBJECT",
"effectData":
[
  "inventory",  // "special" -> type d'inventaire à fouiller
  "gameboy",    // item à supprimer
]
```

## ADD_OBJECT
Ajoute un objet dans l'un des inventaires du joueur lors du passage à la scène suivante. Ajoute également ses effets sur le joueur. Utilisation des mots clefs autorisée.
```
"effect": "ADD_OBJECT",
[
  "inventory",  // "special" -> type d'inventaire à fouiller
  "gameboy",    // item à ajouter
]
```

## REMOVE_MEAL

```
"effect": "REMOVE_MEAL",
"effectData":
[
    1 // montant à supprimer
]
```

## ADD_MEAL

```
"effect": "ADD_MEAL",
"effectData":
[
    3 // montant à ajouter
]
```

## REMOVE_STAMINA

Baisse la valeur de `player.maxStamina`.

```
"effect": "REMOVE_STAMINA",
"effectData":
[
    1 // montant à supprimer
]
```

## ADD_STAMINA

Augmente la valeur de `player.maxStamina`.

```
"effect": "ADD_STAMINA",
"effectData":
[
    3 // montant à ajouter
]
```

## REMOVE_ABILITY

```
"effect": "REMOVE_ABILITY",
"effectData":
[
    1 // montant à supprimer
]
```

## ADD_ABILITY

```
"effect": "ADD_ABILITY",
"effectData":
[
    3 // montant à ajouter
]
```

## HEAL

Ajoute `effetData.amount` à `player.stamina` sans dépasser `player.maxStamina`.

```
"effect": "HEAL",
"effectData":
[
    3 // montant à ajouter
]
```

## HURT

```
"effect": "HURT",
"effectData":
[
    3 // montant à supprimer
]
```

## FIGHT

```
"effect" : "FIGHT",
"effectData" :
[
    15,                             // Ability de l'adversaire
    "RANDOM,10, 10",                // Stamina de l'adversaire
    [0, 50, 150, 0],                // Récompenses, [ability, heal, gold, meal]
    1.2,                            // Multiplicateur des dégats du joueur
    "img/isaac_2.png",              // Image de l'adversaire
    "img/donjon.jpg",               // Fond du combat
    "Julien démoniaque des enfers"  // Nom de l'adversaire
]
```

## RESTART

```
"effect": "RESTART"
```