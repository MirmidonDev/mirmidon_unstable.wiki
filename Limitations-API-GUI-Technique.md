Sur cette page, éditez et ajoutez toutes les limitations/hacks et éléments a revoir de la plate-forme mirmidon.


# API

* Les notifications websocket ne sont pas toutes dirigées vers l'utilisateur qui en est la cible, elles sont diffusées à tous les users.

* Les palettes de couleurs de l'explorer sont incomplètes et doivent êtres insérées à la main via l'admin cstl.

* La progression des différentes aggrégations n'est pas correctement remontée au client (passage de 0 puis 80 et 100%).

* Encore quelques inconsistences au niveau des noms de certaines variables json renvoyées ( foo_id vs id ...)

* [WMS] L'explorer affiche les phénomènes/fieldsites de tout le monde (pas de gestion user)

* Pas de possibilité de supprimer un fieldsite

* Pas de possibilité de supprimer un modèle

* Pas de possibilité de supprimer une aggrégation

* Pas de possibilité de récupérer les informations détaillées d'une aggregation en particulier

* Caractères spéciaux dans une configuration fait planter la commande (vérifier pour les agrégations)

# GUI

* Il n'y a pas de rafraichissement automatique (gros chantier).

* Lors de la création d'une configuration, rajouter les informations du modèle en haut du formulaire.

* Lorsque l'on crée une configuration afficher une page explicative de tous les modèles disponibles.

* Revoir les icônes des différents Modes dans l'aggregator

# Technique (plate-forme)

* La méthode de redéploiement des bases de données est à revoir car non adaptée (restauration de dumps bruts = problèmes avec le géoserveur/postgis).

* Le redéploiement du constellation fourni par Fabien se fait à la main dans /home/mirmidon/.constellation


# Autres