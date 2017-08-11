### `RG_Gest_Tache_EcheanceApresDebut` Echéance >= début

    La date d'échéance doit être postérieure ou égale à la date de début.

Sinon, afficher :
 
> La date d'échéance de la tâche `n° de tâche` (`date d'échéance`) est avant la date de début (`date de début`).

***

### `RG_Gest_Tache_SousCategDependCateg` La sous-catégorie dépend de la catégorie

    La sous-catégorie d'une tâche dépend de sa catégorie. Les couples possibles sont :
    - Projets : aucune sous-catégorie
    - Services : Architecture, Référent technique, GC, Exploitation, Assistance utilisateurs
    - Organisation interne CT : Gestion d'équipe, Gestion du budget

Sinon, afficher :
> La sous-catégorie "`sous-catégorie de la tâche`" (de la tâche `n° de tâche`) n'est pas associable à la catégorie "`catégorie de la tâche`".

Exemple : 
> La sous-catégorie "Gestion d'équipe" (de la tâche T1064) n'est pas associable à la catégorie "Projets".
