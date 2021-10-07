Les données suivantes sont à mettre en plus des autres options d'un bouton. Les effets ne se déclenchent que si les conditions d'un bouton sont validées.

## REMOVE_OBJECT
Supprime un objet d'un inventaire du joueur lors du passage à la scène suivante. Supprime également ses effets sur le joueur.
```
"effect": "REMOVE_OBJECT",
"effectData":
[
  "inventory", // "special" -> type d'inventaire à fouiller
  "gameboy", // item à supprimer
]
```

## ADD_OBJECT
Ajoute un objet dans l'un des inventaires du joueur lors du passage à la scène suivante. Ajoute également ses effets sur le joueur. Utilisation des mots clefs autorisée.
```
"effect": "REMOVE_OBJECT",
"effectData":
[
  "inventory", // "special" -> inventaire à remplir
  "gameboy", // item à ajouter
]
```

## REMOVE_GOLD

```
"effect": "REMOVE_GOLD",
"effectData":
[
    10 // montant à supprimer
]
```

## ADD_GOLD

```
"effect": "ADD_GOLD",
"effectData":
[
    10 // montant à ajouter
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

```
"effect": "REMOVE_STAMINA",
"effectData":
[
    1 // montant à supprimer
]
```

## ADD_STAMINA

Ajoute de la stamina et change `player.maxStamina`.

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