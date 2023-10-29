## Description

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

| Paramètre      | Valeurs par défaut                                                                                                                                                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantements  | [Solidité](https://minecraft.fandom.com/fr/wiki/Enchantement#Solidit%C3%A9), [Aura de feu](https://minecraft.fandom.com/fr/wiki/Enchantement#Aura_de_feu) |
| Multiplicateur | 0.2 |

**Configuration:**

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