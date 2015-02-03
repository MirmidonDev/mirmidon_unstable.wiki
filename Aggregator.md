A retenir pour la liste des aggregations:

```
GET     /aggregations?limit&offset&status&sort
limit (nombre d'aggrégations à récupérer) - par défaut =0
offset par defaut = 0
status [none, started, pending, finished] par défaut none
sort [asc , dsc ] par défaut asc
phenomenon [surface-pressure | wind10m | ... ] (optionnel) - Ajouter un phénomène pour filtrer sur ce dernier.
```