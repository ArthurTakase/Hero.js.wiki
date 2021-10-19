Des sons sont disponibles dans Hero.js pour permettre à vos jeux d'être le plus agréable possible à jouer.
Bien évidemment, vous avez la possibilité de choisir les musiques et bruitages comme bon vous semble !

Pour modifier tout ça, il faudra rajouter la catégorie `music` à votre JSON :
```
"music":
{
    "sound_hurt": "sound/sound1.mp3",    // Se lance à chaque coup que vous subissez
    "sound_victory": null,               // Se lance quand vous gagnez un combat
    "sound_defeat": null,                // Se lance quand vous perdez un combat
    "music_fight": "sound/music2.mp3"    // Se lance automatiquement pour les combats (boucle)
}
```

Chaque valeur est optionnelle (si vous ne mettez rien, aucun son ne se produira, comme si vous mettiez la valeur `null`).

Vous pouvez également changer les musiques des dialogues, mais pour cela il faut aller voir du côté de ces derniers !