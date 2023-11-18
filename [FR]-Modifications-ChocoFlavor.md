# Mécaniques de jeu

## Reproduction animale

Les animaux pouvant se reproduire vont maintenant chercher les objets au sol contenant la nourriture dont ils ont besoin pour le faire.

## Arc Raccommodage et Infinité

Les arcs peuvent maintenant être enchantés avec les enchantments [Raccommodage](https://fr.minecraft.wiki/w/Enchantement#Raccommodage) et [Infinité](https://fr.minecraft.wiki/w/Enchantement#Infinit%C3%A9) qui n'étaient compatibles.

## Générateurs de créatures adaptatifs

Les générateurs de créatures génèrent des créatures plus rapidement selon le nombre de joueurs se trouvant à proximité.

La vitesse de génération des créatures est augmentée de 3^(n-1) où n équivaut aux nombres de joueurs autour du mob spawner.

## Niveaux d'enchantements

La limite des niveaux d'enchantements a été augmentée pour la fusion dans une enclume.  
La restriction de coût d'enchantement a été retirée.

## Algues

Les algues se cassent en groupe de façon à éviter le lag créé lors de leur destruction par un joueur.

## Poissons et Chauve-souris

Ces mobs ont leur intellligence artifielle réduite de façon à ne pas prendre inutilement de la ressource sur le serveur.

# Alambic Enchanté

Les [alambics](https://fr.minecraft.wiki/w/Alambic) peuvent être enchantés à l'aide de livres enchantés et d'une enclume.

![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/enchantbrewing.gif)

## Propriétés

### Vitesse [SPEED]
La vitesse d'infusion des ingrédients est accélérée par Multiplicateur*Niveau s'appliquant.

Chaque niveau d'enchantement est cumulé au total.  
`ex.: Efficacité 3 + Fléau des arthropodes 5 = 8`

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Fléau des arthropodes](https://fr.minecraft.wiki/w/Enchantement#Fl%C3%A9au_des_arthropodes), [Efficacité](https://fr.minecraft.wiki/w/Enchantement#Efficacit%C3%A9) |
| Multiplicateur | 2 |

| Niveau | Temps d'infusion         |
|--------|--------------------------|
| 0      | 400 ticks <br> 20 secondes  |
| 1      | 200 ticks <br> 10 secondes  |
| 2      | 100 ticks <br> 5 secondes   |
| 3      | 67 ticks <br> 3.35 secondes |
| 4      | 50 ticks <br> 2.5 secondes  |
| 5      | 40 ticks <br> 2 secondes    |
| ...    | ...                      |
| 10     | 20 ticks <br> 1 seconde     |
| ...    | ...                      |
| 20     | 10 ticks <br> 0.5 seconde     |

### Carburant [FUEL]
Le nombre de réactions qu'une [poudre de Blaze](https://fr.minecraft.wiki/w/Poudre_de_Blaze) peut produire est augmentée de 20% par niveau.

Chaque niveau d'enchantement est cumulé au total.  
`ex.: Solidité 3 + Aura de feu 2 = 5`

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Solidité](https://fr.minecraft.wiki/w/Enchantement#Solidit%C3%A9), [Aura de feu](https://fr.minecraft.wiki/w/Enchantement#Aura_de_feu) |
| Multiplicateur | 0.2 |

| Niveau | Nombre de réactions    |
|--------|------------------------|
| 0      | 0% <br> 20 réactions   |
| 1      | 20% <br> 24 réactions  |
| 2      | 40% <br> 28 réactions  |
| 3      | 60% <br> 32 réactions  |
| 4      | 80% <br> 36 réactions  |
| 5      | 100% <br> 40 réactions |
| ...    | ...                    |
| 10     | 200% <br> 60 réactions |
| ...    | ...                    |
| 20     | 400% <br> 100 réactions |


### Sortie [OUTPUT]
Cette propriété empêche les [entonnoirs](https://fr.minecraft.wiki/w/Entonnoir) d'extraire les bouteilles tant qu'un ingrédient de réaction est présent dans l'alambic.

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Toucher de soie](https://fr.minecraft.wiki/w/Enchantement#Toucher_de_soie) |

# Boîte infonuagique

Les [boîtes de shulker](https://fr.minecraft.wiki/w/Bo%C3%AEte_de_Shulker) peuvent maintenant accéder à un système de stockage virtuel où elles partagent le même contenu.

Pour connecter une boîte au système, il suffit de la renommer et de la combiner avec un coffre de l'end dans un établi.

> |     |                |
> |---------|----------------------|
> | <img src="https://minecraft.wiki/images/Invicon_Shulker_Box.png" width="32" height="32"> |  |
> | <img src="https://minecraft.wiki/images/Invicon_Ender_Chest.png" width="32" height="32"> |  |

Un nom préfixé de deux points `:` ne peut être créé que par le joueur. Ce canal est défini comme privé.  
(ex. `:pickaxe`)

Lorsqu'elle est cassée, si elle n'était pas publique ou que le propriétaire du canal privé n'était pas celui qui l'a cassé, elle perd son canal.

# Artisanat Automatisé

L'établi peut maintenant être couplé à un distributeur pointant vers celui-ci pour automatiser l'artisanat.

Lorsque le distributeur reçoit un signal de redstone, l'inventaire de celui-ci est comparé aux recettes pour éjecter l'objet au travers de l'établi.
Si un bloc ayant un inventaire se trouve de l'autre côté de l'établi, l'objet sera déposé à l'intérieur de celui-ci.

![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/dispensercraft.gif)

# Double Outils

Lorsqu'un joueur prend deux même outils du même matériel, il gagne des effets sur les blocs. Les deux outils sont endommagés lors de l'utilisation.

## Hache
Les bûches se cassent autour d'une bûche que le joueur détruit.  
![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/daxe.gif)

## Pioche et pelle
Les blocs adjacents sont détruits en même temps.  
![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/dshovel.gif)
![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/dpick.gif)

## Faux
Toutes pousses à maturité dans la ligne — dans une limite de 15 blocs — que le joueur regarde sont récoltés avec un clic droit.  
![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/dhoe.gif)

# Four enchanté

Les fours peuvent être enchantés à l'aide de livres enchantés et d'une enclume.

![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/efurnace.gif)

## Propriétés

### Vitesse [SPEED]
La vitesse de cuisson est accélérée par Multiplicateur*Niveau s'appliquant.

Chaque niveau d'enchantement est cumulé au total.  
`ex.: Efficacité 3 + Châtiment 5 = 8`

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Châtiment](https://fr.minecraft.wiki/w/Enchantement#Ch%C3%A2timent), [Efficacité](https://fr.minecraft.wiki/w/Enchantement#Efficacit%C3%A9) |
| Multiplicateur | 2 |

| Niveau | Temps de cuisson         |
|--------|--------------------------|
| 0      | 200 ticks <br> 10 secondes  |
| 1      | 100 ticks <br> 5 secondes  |
| 2      | 50 ticks <br> 2.5 secondes   |
| 3      | 34 ticks <br> 1.7 secondes |
| 4      | 25 ticks <br> 1.25 secondes  |
| 5      | 20 ticks <br> 1 seconde    |
| ...    | ...                      |
| 10     | 10 ticks <br> 0.5 seconde     |
| ...    | ...                      |
| 20     | 5 ticks <br> 0.25 seconde     |

### Carburant [FUEL]
Le temps qu'un carburant peut alimenter le four est augmenté de 20% par niveau.

Chaque niveau d'enchantement est cumulé au total.  
`ex.: Solidité 3 + Aura de feu 2 = 5`

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Solidité](https://fr.minecraft.wiki/w/Enchantement#Solidit%C3%A9), [Aura de feu](https://fr.minecraft.wiki/w/Enchantement#Aura_de_feu) |
| Multiplicateur | 0.2 |

| Niveau <br> Carburant | 0 | 1 | 2 | 3 | 4 | 5 | ... | 10 | ... | 20 |
|---|---|---|---|---|---|---|---|---|---|---|
| Charbon | 160 ticks <br> 8 cuissons | 192 ticks <br> 9.6 cuissons | 224 ticks <br> 11.2 cuissons | 256 ticks <br> 12.8 cuissons | 288 ticks <br> 14.4 cuissons | 320 ticks <br> 16 cuissons | ... | 480 ticks <br> 24 cuissons | ... | 640 ticks <br> 32 cuissons |
| Seau de lave      | 20000 ticks <br> 100 cuissons | 24000 ticks <br> 120 cuissons | 28000 ticks <br> 140 cuissons | 32000 ticks <br> 160 cuissons | 36000 ticks <br> 180 cuissons | 40000 ticks <br> 200 cuissons | ... | 60000 ticks <br> 300 cuissons | ... | 80000 ticks <br> 400 cuissons |

### Fortune [FORTUNE]
Le nombre d'objets produits par une cuisson est augmenté de façon aléatoire par le niveau de l'enchantement.

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Fortune](https://fr.minecraft.wiki/w/Enchantement#Fortune) |

### Flamme éternelle [UNDYING_FUEL]
Le temps d'alimentation du four n'est pas réduit si aucun objet n'est en cuisson.

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Flamme](https://fr.minecraft.wiki/w/Enchantement#Flamme) |

# Tonneaux de stockage massif

Les tonneaux peuvent être enchantés avec Infinity, puis successivement avec Efficiency pour ajouter plus d'espace de stockage invisible dans celui-çi. Un seul type d'objet peut être insérer dans le tonneau enchanté.

Un ItemFrame placé sur la face d'ouverture du tonneau avec le type d'objet placé dans celui-çi permet de savoir la quantité stockée.

![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/barrel_i.gif)
![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/barrel_e.gif)
![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/barrel_use_1.gif)
![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/barrel_use_2.gif)
![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/barrel_use_3.gif)

## Propriétés

### Activation [ENABLING]
La capacité du tonneau est augmenté de 27 emplacements et peut recevoir les enchantements de capacité.

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Infinité](https://fr.minecraft.wiki/w/Enchantement#Infinit%C3%A9) |

### Capacité [CAPACITY]
La capacité du tonneau est augmenté de 27 emplacements par niveau. La dernière ligne d'emplacements dans l'inventaire ne sera remplie que lorsque la capacité du tonneau touche à sa fin.

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Efficacité](https://fr.minecraft.wiki/w/Enchantement#Efficacit%C3%A9) |

### Excédent [DISPOSE_EXCESS]
Le dernier emplacement d'inventaire du tonneau détruit les objets y étant insérés.

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Flamme](https://fr.minecraft.wiki/w/Enchantement#Flamme) |

# Entennoirs Enchantés

Les [entonnoirs](https://fr.minecraft.wiki/w/Entonnoir) peuvent être enchantés à l'aide de livres enchantés et d'une enclume.

![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/ehopper.gif)

### Vitesse [SPEED]
Le délai est réduit de 1.2 par niveau d'enchantement.  
Le délai est de 8 ticks de base.

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Efficacité](https://fr.minecraft.wiki/w/Enchantement#Efficacit%C3%A9) |

### Filtre [FILTER]
L'entennoir garde un objet de chaque type au minimum dans chacun de ses emplacements d'inventaire.

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Toucher de soie](https://fr.minecraft.wiki/w/Enchantement#Toucher_de_soie) |

### Distance [OFFSET]
L'entennoir attrape les objets avec une distance verticale décalée de un bloc par niveau d'enchantement.

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Recul](https://fr.minecraft.wiki/w/Enchantement#Recul) |

### Rayon [RANGE]
L'entennoir attrape les objets sur un rayon augmenté de un bloc par niveau d'enchantement.

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Affilage](https://fr.minecraft.wiki/w/Enchantement#Affilage) |

### Sortie [OUTPUT]
L'entennoir transfère les enchantements dans l'emplacement d'inventaire correspondant à la puissance de courant de redstone moins 1.  
L'entennoir ne recevant pas de courant de redstone est désactivé, l'inverse du comportement normal.

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Raccommodage](https://fr.minecraft.wiki/w/Enchantement#Raccommodage) |

# Seaux Infinité

Les seaux vides et d'eau peuvent être enchantés avec Infinité. Le seau vide restera vide et le seau d'eau restera plein.

Le seau vide avec Infinité peut être combiné avec l'enchantement Efficacité pour augmenter le rayon d'action de vidage de liquide.

![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/ibucket.gif)
![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/ibucket_use.gif)
![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/iwbucket.gif)
![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/iwbucket_use.gif)

# Coffre à liste blanche

Les coffres peuvent être protégés contre l'ouverture de joueurs non-autorisés, contre la destruction et l'extraction par hoppers.

Il suffit de mettre un coffre dans l'inventaire de [l'établi](https://minecraft.fandom.com/fr/wiki/%C3%89tabli) de tous les joueurs pour les ajouter.

La liste blanche est retirée lorsque le coffre est détruit par un joueur autorisé.

Le coffre n'est pas protégé par la destruction causée par [l'ender dragon](https://minecraft.fandom.com/fr/wiki/Ender_Dragon).

![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/wchest.gif)