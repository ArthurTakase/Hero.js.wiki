Si un effet est spécifié sur un bouton, une notification apparaîtra automatiquement pour signaler les effets appliqués sur le joueur.

![](https://media.discordapp.net/attachments/513278653254336513/896754900757782559/unknown.png)

Sans action de votre part, la notification sera créée par rapport à l'effet du bouton, comme sur l'exemple ci-dessus

## Personnaliser la notification
Dans les options du bouton, ajouter le paramètre suivant :
```
{
   ...
   "notification": "Ceci est mon texte personnalisé !"
}
```

## Masquer la notification
Dans les options du bouton, ajouter le paramètre suivant :
```
{
   ...
   "notification": false
}
```