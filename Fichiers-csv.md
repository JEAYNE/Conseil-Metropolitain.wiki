# Fichiers csv

Quand on choisit une métropole dans la liste déroulante ce sont automatiquement les données en vigueur qui sont prises en compte pour les calculs de répartition des sièges. Mais il est possible d’utiliser **vos données**, par exemple pour évaluer l'effet des évolutions démographiques ou l’arrivée d’une nouvelle commune dans la métropole. Dans ce cas il vous faudra produire un fichier texte avec vos noms de communes et leurs populations en respectant ces quelques régles :

- Les lignes vides et les lignes commençant par # sont ignorées. Elle peuvent donc servir à inclure des commentaires.
- Les autres lignes doivent être constituées de deux champs séparés par un point-virgule : 
  1) Le premier champ doit être le nom de la commune  (encodé au format UTF8 pour préserver les accents)
  2) La second champ doit être la population municipale de cette commune (sans virgule, ni espace ni point entre les chiffres)
- Le nombre d'espaces en début et fin de ligne, ainsi que les espaces avant et après le séparateur de champs n'a pas d'importance.
- L'ordre des lignes dans le fichier n'a pas d'importance pour le programme.

Il est facile de produire ce type de fichier avec un tableur en faisant attention au moment de l'export of format CSV 
que l'encodage soit UTF-8.

## Exemples

Exemple de contenu d'un fichier : 
```
 # Simulation de l’arrivée prévue en 2031 de Perpette-les-Oies dans la métropole de Pétaouchnok

 Pétaouchnok;511684
 Perpette-lès-Oies; 123
 Montenbas ;40916
 Saint-Pompon-Les-Bains  ;  12410
 Patelin-sur-gadoue ;1326
```

Notez qu'il ne doit pas y avoir de ligne pour nommer les deux champs.
Si votre tableur a ajouté cette ligne supprimez là ou ajoutez un # au début de cette ligne.

Exemple de contenu avec la ligne nommant les champs transformée en commentaire : 
```
 # Simulation de l’arrivée prévue en 2031 de Perpette-les-Oies dans la métropole  de Pétaouchnok
 # Nom_Communes;Population_municipale

 Pétaouchnok ; 511684
 Perpette-lès-Oies; 123
```

## Fichiers csv du programme

Le programme utilise en interne des fichiers csv comme décrit ci-dessus.<br/>
Vous pouvez les consulter [ici](https://github.com/JEAYNE/Conseil-Metropolitain/tree/main/data)
classés par année d'entrée en vigueur.

