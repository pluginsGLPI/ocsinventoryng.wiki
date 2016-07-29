# Migration GLPI <0.84 "Mode OCS" VERS GLPI 0.84 + plugin OCSINVENTORY NG

## J'utilisais déjà un serveur OCS avec GLPI 0.83 et inférieur.

Après la décompression de l'archive dans la dossier plugin de glpi connectez vous sur GLPI en tant qu'administrateur :

Menu : Configuration / Plugins / OCS Inventory NG / Installation

Cette opération permet d'installer le plugin OCS INVENTORY NG. 

Penser également à "Activer" le plugin



## J'utilisais "Le mode OCS" pour synchronisation  GLPI avec un serveur OCS Inventory NG.

Le plugin va reprendre automatiquement les anciens paramètres du "mode OCS".

Vous pouvez toutefois vérifier :
- les droits dans l'onglet Lien OCSNG du profil
- que la tâche automatique ocsng est bien activée



## J'utilisais la méthode de synchronisation du plugin massocsimport

Le plugin massocsimport a été fusionné avec le plugin Ocs inventory NG.

Aussi, il ne faut pas désinstaller le plugin massocsimport tant que le plugin ocsinventory ng n'est pas installé et configuré (vous perdriez votre ancienne configuration)

- Modifier la configuration du plugin : passer la méthode configuration à Expert

Vous pouvez également vérifier :
- les droits dans l'onglet Lien OCSNG du profil

Dans le menu du nouveau plugin OCS INVENTORY NG , vous retrouverez tous les anciens menu du plugin massocsimport dans la partie droite


h3. Import en masse

[[fr_massimport_manuel|Mode d'emploi]]

[[en_massimport_manual|User manual]]