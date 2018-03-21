### `RG_Gest_Charge_ProfilsNonSurcharges` Aucun profil ne doit être surchargé

    Détecter les profils de ressource qui sont surchargés, et les périodes où ils sont surchargés.

Dans ce cas, afficher un message pour la 1ère période de surcharge (_i.e._ la + proche de la date d'état) :
 
> Le profil `code du profil` est surchargé du `début de la 1ère période surcharge` au  `fin de la 1ère période de surcharge`.

---

### `RG_Gest_Charge_RessHumainesNonSurchargees` Aucune ressource humaine ne doit être surchargée

    Détecter les ressources humaines qui sont surchargées, et les périodes où elles sont surchargées.

Dans ce cas, afficher un message pour la 1ère période de surcharge (_i.e._ la + proche de la date d'état) :
 
> La ressource `trigramme de la ressource` est surchargée du `début de la 1ère période surcharge` au  `fin de la 1ère période de surcharge`.

---

### `RG_Gest_Charge_ProvisionInfOuEgaleDispo` La provision de charge doit être inférieure ou égale à la disponibilité de la ressource affectée à la tâche, et du profil inhérent à cette tâche

    Lorsqu'on provisionne de la charge pour une tâche, si une ressource est affectée à la tâche, ne pas provisionner plus que la disponibilité de la ressource sur la période considérée. Typiquement, si la ressource est absente sur une semaine, ne pas provisionner de charge du tout pour cette semaine-là. Idem pour le profil requis par la ressource qui traitera cette tâche : ne pas provisionner plus que la disponibilité du profil sur la période considérée. Typiquement, si aucune ressource ayant ce profil n'est présent sur une semaine, ne pas provisionner de charge du tout pour cette tâche pour cette semaine-là.

Dans le cas inverse, afficher un message pour la 1ère période de surcharge (_i.e._ la + proche de la date d'état) :

> La provision est supérieure à la disponibilité de la ressource `trigramme de la ressource` sur la période allant du `début de la 1ère période surcharge` au  `fin de la 1ère période de surcharge`.

> La provision est supérieure à la disponibilité totale du profil `code du profil` sur la période allant du `début de la 1ère période surcharge` au  `fin de la 1ère période de surcharge`.