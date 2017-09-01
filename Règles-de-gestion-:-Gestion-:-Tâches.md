### `RG_Gest_Tache_EcheanceApresDebut` Echéance >= début

    La date d'échéance doit être postérieure ou égale à la date de début.

Sinon, afficher :
 
> La date d'échéance de la tâche `n° de tâche` (`date d'échéance`) est avant la date de début (`date de début`).

---

### `RG_Gest_Tache_SousCategDependCateg` La sous-catégorie dépend de la catégorie

    La sous-catégorie d'une tâche dépend de sa catégorie. Les couples possibles sont :
    - Projets : aucune sous-catégorie
    - Services : Architecture, Référent technique, GC, Exploitation, Assistance utilisateurs
    - Organisation interne CT : Gestion d'équipe, Gestion du budget

Sinon, afficher :
> La sous-catégorie "`sous-catégorie de la tâche`" (de la tâche `n° de tâche`) n'est pas associable à la catégorie "`catégorie de la tâche`".

Exemple : 
> La sous-catégorie "Gestion d'équipe" (de la tâche T1064) n'est pas associable à la catégorie "Projets".

---

### `RG_Gest_Tache_NonEchue` Une tâche (non terminée) ne doit pas être échue

    Une tâche (qui reste à faire) ne peut rester échue, elle doit être abandonnée ou re-planifiée.

Sinon, afficher :
> La tâche `n° de tâche` est échue : son échéance (`échéance de la tâche`) est antérieure à la date d'état (`date d'état`). La tâche doit être abandonnée, ou re-planifiée.

Exemple : 
> La tâche T1693 est échue : son échéance (31/12/2016) est antérieure à la date d'état (15/01/2017). La tâche doit être abandonnée, ou re-planifiée.
