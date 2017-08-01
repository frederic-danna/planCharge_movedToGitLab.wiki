### `RG_Ref_RessHum_TrigrammeObligatoire` Trigramme obligatoire

    Toute RH doit avoir un trigramme.

Autrement dit, le trigramme est obligatoire. Si le trigramme n'est pas stipulé, afficher l'erreur :

> Un trigramme est requis.

***

### `RG_Ref_RessHum_UniciteTrigramme` Unicité du trigramme

    Un trigramme ne peut apparaître plus d'1 fois.

Si un trigramme est recensé plus d'1 fois, afficher l'erreur :

> Le trigramme `trigramme` apparaît plus d'une fois.

***

### `RG_Ref_RessHum_NomObligatoire` Nom obligatoire

    Toute RH doit avoir un nom.

Prérequis : RG_Ref_RessHum_TrigrammeObligatoire

Autrement dit, le nom est obligatoire. Si le nom n'est pas stipulé, afficher l'erreur :

> Un nom est requis pour `trigramme`.

