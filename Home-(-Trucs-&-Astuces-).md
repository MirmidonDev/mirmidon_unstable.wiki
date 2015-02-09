Welcome to the mirmidon_unstable wiki!

Commandes utiles : 

A exécuter avec l'user **mirmidon** sur le noeud.

Effet Désiré | Commande
--- | ---
Mise à jour du code (entraine arrêt et redémarrage de l'API) | ``` /scripts/update_mirmidon_unstable.sh ```
Démarrage/Redémarrage API | ```/scripts/start_api.sh```
Arrêt API | ```/scripts/stop_api.sh```
Console Constellation | ```/scripts/constellation_logs.sh```
Logs Play! | ```/scripts/play_logs.sh```

-----------

FTP : Les passives ports vont de 2300 à 2399

-----------
DEV : Tout répertoire vide commité sur le git devra impérativement comporter un fichier **.gitkeep** afin qu'il soit recrées sur l'environnement de travail.
GIT ne permet pas de commiter/pousser des répertoires vides (ils ne sont pas recréer lors d'un archive ou clone).