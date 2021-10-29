## gameInfos

`gameInfos` est __obligatoire__ pour le bon fonctionnement du programme. Les éléments non obligatoires sont notifiés.
```
"title": "Nom du jeu",          // Titre du jeu
"startNumber": 1,               // Premier dialogue à afficher
"defeatNumber": 0,              // Numéro du dialogue de mort par défaut
"maxDice": 8,                   // Valeur maximale pour les lancés de dés
"maxSkills": 0,                 // Nombre max de compétences pour le joueur
"showTitle": false,             // OPTIONNEL
"showPlayerAbility": false,     // OPTIONNEL
"showPlayerStamina": false,     // OPTIONNEL
"showPlayerSkills": false,      // OPTIONNEL
"showPlayerGold": false,        // OPTIONNEL
"showPlayerInventory": false,   // OPTIONNEL
"showPlayerSpecial": false      // OPTIONNEL
```

## gameplay

`gameplay` et ses options sont tous optionnels.
```
"skills": // Liste des compétences du jeu
[
  {"name": "camouflage", "stats": [0, 0]}                          // objet Skill
],
"objectsInventory":
[
  {"name": "gameboy", "type": "inventory", "data": [0, 0, 0, 0]}   // objet Object
],
"objectsSpecial": [],
"fightTable":
[
    [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [6, 5], [7, 6], [8, 7], [9, 8]],
    [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [6, 5], [7, 6], [8, 7], [9, 8]],
    [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [6, 5], [7, 6], [8, 7], [9, 8]],
    [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [6, 5], [7, 6], [8, 7], [9, 8]],
    [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [6, 5], [7, 6], [8, 7], [9, 8]],
    [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [6, 5], [7, 6], [8, 7], [9, 8]],
    [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [6, 5], [7, 6], [8, 7], [9, 8]],
    [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [6, 5], [7, 6], [8, 7], [9, 8]],
    [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [6, 5], [7, 6], [8, 7], [9, 8]],
    [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [6, 5], [7, 6], [8, 7], [9, 8]],
    [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [6, 5], [7, 6], [8, 7], [9, 8]],
    [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [6, 5], [7, 6], [8, 7], [9, 8]],
    [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [6, 5], [7, 6], [8, 7], [9, 8]],
    [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [6, 5], [7, 6], [8, 7], [9, 8]],
    [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [6, 5], [7, 6], [8, 7], [9, 8]]
]
```

### Quelques infos sur `fightTable`

`fightTable` est une variable nécessaire pour les combats (si vous ne faites pas de combats, pas besoin de vous en occuper). Le tableau est constitué de Y colonnes (de -X à X), et chaque colonne possède `maxDice` lignes. Chaque case du tableau est constituée de la valeur d'attaque du joueur et celle de son adversaire.

Pour faire un exemple de combat :
- Mon joueur à 15 d'`ability`
- Mon adversaire a 12 d'`ability`
- Le quotient de ce combat sera donc de **3** (`ability` du joueur - `ability` de l'adversaire).
- Je lance un dé allant de 0 à `maxDice`, son résulat est **5**.
- Je peux alors regarder dans mon tableau `fightTable` pour connaitre les informations de mon tour dans la case `fightTable[quotient - moitié du tableau][lancé]`, ce qui me donne `[6, 5]`.
- Ce tour ci, je ferai **6** dégats à mon adversaire et je subirait **5**.

__NB :__ Si le resulat est < au tableau, alors c'est une défaite immédiate du joueur. Si le resulat est > au tableau, alors c'est une victoire immédiate du joueur.

## Dialogs

`dialogs` est une liste de tous les dialogues du jeu. Chaque dialogue est un objet Dialog (plus d'infos dans les Classes).

```
[
  // objet DIALOG,
  // objet DIALOG
]
```