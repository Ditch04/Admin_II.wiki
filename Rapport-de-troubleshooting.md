# Problème affichage des produit sur la page web.

## Description du problème 

Notre site web est bien joignable via son url mais la récupération de certaines données ne se fait pas. Nous rencontrons une erreur lorsqu'il s'agit d'afficher une page différente où on devrait pouvoir voir les différents produits. 
Quand je me connecte à mon site web (http://www.l1-8.ephec-ti.be/products.php) je ne vois pas la table des produits que je suis censé voir. Et mon site (http://www.l1-8.ephec-ti.be) lui affiche pourtant bien ce qu'il doit afficher.
![1](https://github.com/Ditch04/Admin_II/assets/92804246/6f72f1af-1a36-4c99-941c-6578e4be41e7)

## Collecte des symptômes

Je vérifie donc si mes containers tournent bien (web, db et PHP) avec 'docker ps'. Et oui, ils tournent tous correctement.
<img width="1443" alt="2" src="https://github.com/Ditch04/Admin_II/assets/92804246/d69191f1-5060-4059-8199-599101727f97">

Alors je regarde les logs de mon conteneur db pour voir si la db a bien été initialisée et vérifier qu'il tourne bien avec 'docker logs db'. C'est bien le cas.
<img width="1160" alt="3" src="https://github.com/Ditch04/Admin_II/assets/92804246/bfd64c41-20b0-4fbc-9cea-ce4b7ade366a">

Je regarde les logs de PHP et je vois que mon conteneur PHP reçoit correctement les requêtes de mon site web avec 'docker logs php'.
<img width="496" alt="4" src="https://github.com/Ditch04/Admin_II/assets/92804246/56ea44d7-3c5a-43c5-8aff-6637b1ee6099">

Donc, comme mes conteneurs tournent correctement, je me dis que le problème vient de la connexion du conteneur PHP qui doit aller chercher les données dans la db. Donc je vais voir les configurations réseau de mes deux conteneurs. J'utilise 'docker inspect php' et 'docker inspect db'.

<img width="898" alt="5" src="https://github.com/Ditch04/Admin_II/assets/92804246/d339fa50-0146-44ae-a4c1-4081d98076f2">
log php

<img width="876" alt="6" src="https://github.com/Ditch04/Admin_II/assets/92804246/f6ef5d5b-ae89-405f-9a83-5bc90514ea49">
log db


Je vois que mes deux conteneurs ne sont pas connectés au même réseau et n'ont pas de réseau en commun pour communiquer.

## Explication du problème
Mes conteneurs tournent correctement, mais mon conteneur dB est sur le réseau 'web_db_net' et mon conteneur sur 'web_dmz'. Donc c'est normal que je ne vois pas mes produits sur ma page web car comme mes deux conteneurs ne savent pas se joindre, le conteneur PHP ne sait pas récupérer les données de la db et les amener vers le serveur web. Il faut que ces deux conteneurs soient sur un même réseau.

## Proposition de solution

Pour résoudre ce problème, il faut ajouter dans le fichier "docker-compose.yaml" le réseau "web_db_net" au conteneur php.

<img width="1028" alt="7" src="https://github.com/Ditch04/Admin_II/assets/92804246/e69dd648-6a72-49e8-8c7f-5349500f1b13">

A l'aide de la commande **docker inspect** on voit que le conteneur php est bien connecté au réseau "web_db_net".

<img width="772" alt="8" src="https://github.com/Ditch04/Admin_II/assets/92804246/5d558cf1-3e6a-4fa3-875c-fa8fdbea531d">

En accédant au site on peut désormais voir les données sur 'http://www.l1-8.ephec-ti.be/products.php'.

![9](https://github.com/Ditch04/Admin_II/assets/92804246/45a47c56-903f-4c9a-aeef-d7a26afb357b)
