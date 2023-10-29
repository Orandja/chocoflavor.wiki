# Alambic Enchanté

Les [alambics](https://minecraft.fandom.com/fr/wiki/Alambic) peuvent être enchantés à l'aide de livres enchantés et d'une enclume.

![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/enchantbrewing.gif)

## Propriétés

### Vitesse [SPEED]
La vitesse d'infusion des ingrédients est accélérée par Multiplicateur*Niveau s'appliquant.

Chaque niveau d'enchantement est cumulé au total.  
`ex.: Efficacité 3 + Fléau des arthropodes 5 = 8`

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Fléau des arthropodes](https://minecraft.fandom.com/fr/wiki/Enchantement#Fl%C3%A9au_des_arthropodes), [Efficacité](https://minecraft.fandom.com/fr/wiki/Enchantement#Efficacit%C3%A9) |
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
Le nombre de réactions qu'une [poudre de Blaze](https://minecraft.fandom.com/fr/wiki/Poudre_de_Blaze) peut produire est augmentée de 20% par niveau.

Chaque niveau d'enchantement est cumulé au total.  
`ex.: Solidité 3 + Aura de feu 2 = 5`

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Solidité](https://minecraft.fandom.com/fr/wiki/Enchantement#Solidit%C3%A9), [Aura de feu](https://minecraft.fandom.com/fr/wiki/Enchantement#Aura_de_feu) |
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
Cette propriété empêche les [entonnoirs](https://minecraft.fandom.com/fr/wiki/Entonnoir) d'extraire les bouteilles tant qu'un ingrédient de réaction est présent dans l'alambic.

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Toucher de soie](https://minecraft.fandom.com/fr/wiki/Enchantement#Toucher_de_soie) |

# Fours enchantés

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
| Enchantements  | [Châtiment](https://minecraft.fandom.com/fr/wiki/Enchantement#Ch%C3%A2timent), [Efficacité](https://minecraft.fandom.com/fr/wiki/Enchantement#Efficacit%C3%A9) |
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
| Enchantements  | [Solidité](https://minecraft.fandom.com/fr/wiki/Enchantement#Solidit%C3%A9), [Aura de feu](https://minecraft.fandom.com/fr/wiki/Enchantement#Aura_de_feu) |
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
| Enchantements  | [Fortune](https://minecraft.fandom.com/fr/wiki/Enchantement#Fortune) |

### Flamme éternelle [UNDYING_FUEL]
Le temps d'alimentation du four n'est pas réduit si aucun objet n'est en cuisson.

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Flamme](https://minecraft.fandom.com/fr/wiki/Enchantement#Flamme) |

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
| Enchantements  | [Infinité](https://minecraft.fandom.com/fr/wiki/Enchantement#Infinit%C3%A9) |

### Capacité [CAPACITY]
La capacité du tonneau est augmenté de 27 emplacements par niveau. La dernière ligne d'emplacements dans l'inventaire ne sera remplie que lorsque la capacité du tonneau touche à sa fin.

**Configuration:**

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Efficacité](https://minecraft.fandom.com/fr/wiki/Enchantement#Efficacit%C3%A9) |



# Seaux Infinité

Les seaux vides et d'eau peuvent être enchantés avec Infinity. Le seau vide restera vide et le seau d'eau restera plein.

![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/ibucket.gif)
![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/ibucket_use.gif)
![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/iwbucket.gif)
![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/iwbucket_use.gif)

# Entennoirs Enchantés

Les [entonnoirs](https://minecraft.fandom.com/fr/wiki/Entonnoir) peuvent être enchantés à l'aide de livres enchantés et d'une enclume.

![](https://github.com/ShoukaSeikyo/shoukaseikyo.github.io/raw/master/images/ehopper.gif)