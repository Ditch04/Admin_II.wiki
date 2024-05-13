# Problème affichage des produit sur 'http://www.l1-8.ephec-ti.be/products.php'
## Collecte des symptômes

Quand je me connecter à mon site web (http://www.l1-8.ephec-ti.be/products.php) je ne vois pas la table des produits que je suis censé voir. Et mon site (http://www.l1-8.ephec-ti.be) lui affiche ce qu'il doit afficher.
![1](https://github.com/Ditch04/Admin_II/assets/92804246/6f72f1af-1a36-4c99-941c-6578e4be41e7)

Je regarde si mes containers tournent bien (web, db et PHP) avec 'docker ps'. Et oui, ils tournent tous correctement.
<img width="1443" alt="2" src="https://github.com/Ditch04/Admin_II/assets/92804246/d69191f1-5060-4059-8199-599101727f97">

Alors je regarde les logs de mon conteneur dB pour voir si la db à bien été initialisé et qu'il tourne bien. ET oui
<img width="1160" alt="3" src="https://github.com/Ditch04/Admin_II/assets/92804246/bfd64c41-20b0-4fbc-9cea-ce4b7ade366a">

Je regarde les logs de PHP et je vois bien que mon conteneur PHP reçoit correctement les requêtes de mon site web.
<img width="496" alt="4" src="https://github.com/Ditch04/Admin_II/assets/92804246/56ea44d7-3c5a-43c5-8aff-6637b1ee6099">

Donc, comme mes conteneur tourne correctement, je me dis que le problème vient de la connexion entre  le conteneur PHP qui doit aller chercher les données dans la db. Donc je vais voir les configurations réseau de mes deux conteneurs.

<img width="898" alt="5" src="https://github.com/Ditch04/Admin_II/assets/92804246/d339fa50-0146-44ae-a4c1-4081d98076f2">
log php

<img width="876" alt="6" src="https://github.com/Ditch04/Admin_II/assets/92804246/f6ef5d5b-ae89-405f-9a83-5bc90514ea49">
log db


Je vois que mes deux conteneurs ne sont pas connectés au même réseau. Il n'ont pas de réseau en commun pour communiquer

## Description du problème

## Proposition de solution
