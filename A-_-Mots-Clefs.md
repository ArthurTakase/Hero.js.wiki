Les mots clefs peuvent être utilisés à divers endroits du JSON pour activer des options uniques dans votre jeu.

## Gameplay

| |Description|Fonctionne sur|
|-|-----------|--------------|
|`RANDOM,min,max`|Donne un int aléatoire entre 0 et max en ajoutant min. Si max est égal à `DICE`, alors la valeur maximale du random sera celle renseignée pour `maxDice`. `RANDOM,10,7` donnera un resultat entre 10 et 17.|`player.ability`, `player.stamina`, `player.meal`, `player.gold`, `conditionData.GOLD.amount`, `conditionData.MEAL.amount`, `conditionData.STAMINA.amount`, `conditionData.ABILITY.amount`, `effectData.REMOVE_GOLD.amount`, `effectData.ADD_GOLD.amount`, `effectData.REMOVE_MEAL.amount`, `effectData.ADD_MEAL.amount`, `effectData.REMOVE_STAMINA.amount`, `effectData.ADD_STAMINA.amount`, `effectData.REMOVE_ABILITY.amount`, `effectData.ADD_ABILITY.amount`, `effectData.HEAL.amount`, `effectData.HURT.amount`, `effectData.FIGHT.ability`, `effectData.FIGHT.stamina`, `effectData.FIGHT.effetZone`|
|`RANDOM_IN_CLASS`|Donne un élément au hasard dans la liste d'Objets de son type initialisée en début de partie.|`Skills Liste`, `Inventory Liste`, `Special Liste`, `effectData.REMOVE_OBJECT.object`, `effectData.ADD_OBJECT.object`|
|`RANDOM_IN_CLASS_UNIQUE`|Donne un élément au hasard dans la liste d'Objets de son type initialisée en début de partie. L'item donné est forcement différent de ceux de l'inventaire actuel du joueur.|`Skills Liste`, `Inventory Liste`, `Special Liste`, `effectData.ADD_OBJECT.object`|

## Mise en page

Pour la mise en page des dialogues et des boutons, vous pouvez vous servir de toutes les balises HTML existantes (le resultat ne sera pas forcement bon, étant donné que l'interface est destinée à des textes).

Les balises telles que `<b>` (gras), `<i>` (italique) ou encore `<u>` (souligner) peuvent vous aider.
Pour ajouter une image, la balise est `<img src="votreImage.png">`.

Des balises spécifiques à Hero.js sont aussi à votre disposition :

|Balise|Exemple|
|------|-------|
|`subtext`|![](https://media.discordapp.net/attachments/513278653254336513/896136259569852456/unknown.png)|
|`item`|![](https://media.discordapp.net/attachments/513278653254336513/896334951501418516/unknown.png)|
|`amount`|![](https://media.discordapp.net/attachments/513278653254336513/896335046703718410/unknown.png)|
|`skill`|![](https://media.discordapp.net/attachments/513278653254336513/896335003108126740/unknown.png)|

> Pour utiliser les balises du moteur, il faut les ajouter comme classe c'une balise html. La manière la plus simple est la suivante : `<span class="subtext">Votre texte</span>`