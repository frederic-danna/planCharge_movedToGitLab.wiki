Cette section contient l'ensemble des règles de gestion (RG) globales.

---

### `RG_Gal_IntegriteDonneesEnregistrees` Assurer l'intégrité des données enregistrées

    Avant d'enregistrer/sauvegarder, et aussi sur demande (bouton "Vérifier", etc.), contrôler toutes les règles de gestion.

Afficher la/les violations à l'utilisateur, pour qu'il puisse se mettre en conformité ("corriger").

_TODO Décider s'il est mieux (+ ergonomique) de s'arrêter à la 1ère erreur, ou bien des les lister toutes._

---

### `RG_Gal_IntegriteDonneesReferencees` Assurer l'intégrité des données référencées

    Avant de supprimer une donnée, contrôler qu'aucune autre donnée ne la référence. qdqd`dfgdfg`

Si une donnée référence la donnée dont l'utilisateur a demandé la suppression, afficher :

> Impossible de supprimer la `type de donnée à supprimer` `identifiant de la donnée à supprimer`, car d'autres données la référence. Par exemple le/la `type de donnée référençant` `identifiant de la donnée référençant`.

Exemple :

> Impossible de supprimer la ressource humaine 'FDA', car d'autres données la référence. Par exemple le/la tâche T1789.
