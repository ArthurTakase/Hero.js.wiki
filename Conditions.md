Les données suivantes sont à mettre en plus des autres options d'un bouton.

## GOLD
Vérifie si le joueur a l'argent requis pour passer à la scène suivante.
```
"condition": "GOLD",
"conditionData":
[
  true,   // false -> vérifier supériorité
  10      // -> Valeur barrière
]
```

## EXTRA
Vérifie si le joueur a le nombre d'extra requis pour passer à la scène suivante.
```
"condition": "EXTRA",
"conditionData":
[
  true,   // false -> vérifier supériorité
  10      // -> Valeur barrière
]
```

## STAMINA
Vérifie si le joueur a la stamina requise pour passer à la scène suivante.
```
"condition": "STAMINA",
"conditionData":
[
  true,   // false -> vérifier supériorité
  10      // -> Valeur barrière
]
```

## ABILITY
Vérifie si le joueur a l'abilité requise pour passer à la scène suivante.
```
"condition": "ABILITY",
"conditionData":
[
  true,   // false -> vérifier supériorité
  10      // -> Valeur barrière
]
```

## SKILL
Vérifie si le joueur possède la capacité demandée pour passer à la scène suivante.
```
"condition": "SKILL",
"conditionData":
[
  true,            // false -> est présent dans les compétences
  "sixième sens"   // -> nom du skill à chercher
]
```

## OBJECT
Vérifie si le joueur possède l'objet demandé pour passer à la scène suivante.
```
"condition": "OBJECT",
"conditionData":
[
  true,          // false -> est présent dans l'inventaire
  "inventory",   // "special" -> type d'inventaire à fouiller
  "gameboy"      // -> nom de l'objet à chercher
]
```