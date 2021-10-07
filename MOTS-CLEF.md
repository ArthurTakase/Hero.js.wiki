Les mots clefs peuvent être utilisés à divers endroits du JSON pour activer des options uniques dans votre jeu.

| |Description|Fonctionne sur|
|-|-----------|--------------|
|`RANDOM,min,max`|Donne un int aléatoire entre 0 et max en ajoutant min. Si max est égal à `DICE`, alors la valeur maximale du random sera celle renseignée pour `maxDice`. `RANDOM,10,7` donnera un resultat entre 10 et 17.|`player.ability`, `player.stamina`, `player.meal`, `player.gold`, `conditionData.GOLD.amount`, `conditionData.MEAL.amount`, `conditionData.STAMINA.amount`, `conditionData.ABILITY.amount`, `effectData.REMOVE_GOLD.amount`, `objectData.ADD_GOLD.amount`|
|`RANDOM_IN_CLASS`|Donne un élément au hasard dans la liste d'Objets de son type initialisée en début de partie.|`Skills Liste`, `Inventory Liste`, `Special Liste`, `effectData.REMOVE_OBJECT.object`, `effectData.ADD_OBJECT.object`|
|`RANDOM_IN_CLASS_UNIQUE`|Donne un élément au hasard dans la liste d'Objets de son type initialisée en début de partie. L'item donné est forcement différent de ceux de l'inventaire actuel du joueur.|`Skills Liste`, `Inventory Liste`, `Special Liste`, `effectData.ADD_OBJECT.object`|