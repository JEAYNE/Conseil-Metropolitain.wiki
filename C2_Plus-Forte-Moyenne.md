# Onglet *C.2) Plus forte moyenne*

Cet onglet est la première partie de ce que la loi appelle «*la proportionnelle à la plus forte moyenne*».

La première partie ([Proportionnelle simple](C1_Proportionnelle)) a permis d'allouer une partie seulement des sièges attribuables. Il existe plusieurs méthodes pour attribuer les sièges vacants. Dans le cas d’un conseil communautaire la loi impose d'utiliser la méthode «*à la plus forte 
moyenne*». On peut préciser que c’est «*à la plus forte moyenne APRES attribution du siège*» on va voir pourquoi.

## La moyenne

Dans le contexte de la loi on appelle *moyenne* d'une commune le quotient $`\frac{HabitantsCommune}{SiègesCommune}`$.

**TRES IMPORTANT** : la moyenne est le nombre d’habitants qu’un conseillé de la commune représente.<br/>
Plus cette moyenne est élevée moins les habitants de cette commune sont bien représentés. Pour faire court : Plus la moyenne est forte moins c’est bon pour les habitants.

## Calculs

Pour chaque commune on fait comme si on lui attribué l’un des siège non encore attribué et on calcule sa moyenne APRES attribution de ce siège.<br>
On calcule donc : $`\frac{HabitantsCommune}{SiègesCommune + 1}`$

### Exemple

Pour notre commune de 3500 habitants et zéro siège sa moyenne, une fois qu’on lui aurait attribué un siège, 
serait de $`\frac{3500}{0 + 1} = 3500`$. Le conseillé représenterait donc 3500 habitants, soit toute la commune.

### Iterations

On fait ce calcul pour chaque commune et on attribue le siège à celle qui a la plus forte moyenne. Autrement dit, on attribue le siège à celle qui, malgré ce siège supplémentaire, est la plus mal représentée.

Et on recommence pour le siège suivant jusqu’à ce que tous les sièges soient attribués. C’est un procédé itératif.

**ATTENTION** : On pourrait penser, à tort,  qu’il suffit de faire le calcul des moyennes une fois pour toute et si 10 sièges restent à attribuer on les attribue aux 10 communes avec les plus fortes moyennes. NON, cette méthode est fausse. !

Le fait d’obtenir un siège n’empêche pas une commune d’en obtenir d’autres aux itérations suivantes tant que sa moyenne, malgré l’attribution de nouveaux sièges, se trouve être la plus forte. Ces attributions à répétition concernent les communes les plus peuplées de la métropole. En effet ajouter un siège à une commune avec beaucoup d’habitants ne change pas profondément sa moyenne.

### Exemple :

Dans notre métropole de 220000 habitants la ville centre a 100700 habitants.<br/>
Cela lui a donné à l'etape de la proportionelle simple $`100700\frac{61}{220000} = 27.92 = 27`$ sièges.
- Sa moyenne avec 27 + 1 = 28 sièges est de 100700/28 = 3596
- puis sa moyenne avec 28 + 1 = 29 sièges serait de 100700/29 = 3472
- puis sa moyenne avec 29 + 1 = 30 sièges serait de 100700/30 = 3356

Alors qu’une commune de 3500 habitant a obtenu à l'etape de la proportionelle simple $`3500\frac{61}{220000} = 0.97 = 0`$ siège.
- Sa moyenne avec 0 + 1 = 1 siege serait de 3500/1 = 3500 
- Sa moyenne avec 1 + 1 = 2 sièges serait de 3500/2 = 1750 

On constate qu’un nouveau siège à un fort impact sur la moyenne d’une petite commune, alors qu’un nouveau siège à un impact faible sur la moyenne d’une grande commune.

Quand une petite commune recoit un siege sa moyenne diminue fortement et lui fait quitter le haut du tableau alors qu'une commune tres peuplée reste dans ce haut du tableau et peut donc, quelques iterations plus tard, recevoir d'autres sièges.


