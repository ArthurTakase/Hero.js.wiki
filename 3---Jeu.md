## gameInfos

`gameInfos` est __obligatoire__ pour le bon fonctionnement du programme. Les éléments non obligatoires sont notifiés.
```
"title": "Nom du jeu", // Titre du jeu
"startNumber": 0, // Premier dialogue à afficher
"maxDice": 9, // Valeur maximale pour les lancés de dés
"maxSkills": 0, // Nombre max de compétences pour le joueur
"showTitle": false, // OPTIONNEL
"showPlayerAbility": false, // OPTIONNEL
"showPlayerStamina": false, // OPTIONNEL
"showPlayerSkills": false, // OPTIONNEL
"showPlayerGold": false, // OPTIONNEL
"showPlayerInventory": false, // OPTIONNEL
"showPlayerSpecial": false // OPTIONNEL
```

## gameplay

`gameplay` et ses options sont tous optionnels.
```
"skills": // Liste des compétences du jeu
[
  {"name": "camouflage", "stats": [0, 0]} // objet Skill
],
"objectsInventory":
[
  {"name": "gameboy", "type": "inventory", "data": [0, 0, 0, 0]} // objet Object
],
"objectsSpecial": []
```

## Dialogs

`dialogs` est une liste de tous les dialogues du jeu. Chaque dialogue est un objet Dialog (plus d'infos dans les Classes).

```
[
  // objet DIALOG,
  // objet DIALOG
]
```