Voilà la vidéo du DNS: [vidéo](https://ephec-my.sharepoint.com/:v:/g/personal/he202114_students_ephec_be/Ecvn3pVNRCJDlbdSTbjV8hABbQl86avnD6rGNl_79VaLxg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Id2UAN)

# named.conf
Le fichier named.conf est le fichier de configuration principal pour le serveur BIND DNS. Il définit les paramètres globaux et où trouver d'autres fichiers de configuration spécifiques.

![image](https://github.com/Ditch04/Admin_II/assets/156319237/ffaddcb9-fbbd-4144-ad49-1a21bff61f3a)

Options clés:
* **version "not currently available"**: Masque la version du serveur BIND pour des raisons de sécurité, en évitant de divulguer des informations qui pourraient être utilisées dans des attaques ciblées.
* **allow-query { any; }**: Permet à tout le monde de faire des requêtes DNS sur ce serveur.
* **allow-query-cache { none; }**: Empêche la mise en cache des requêtes pour tous les utilisateurs, ce qui peut être une mesure de sécurité ou de performance selon l'environnement.
* **recursion no**: Désactive la récursion DNS. Cela signifie que le serveur répondra uniquement aux requêtes pour les zones dont il est autoritaire et ne cherchera pas de réponses sur d'autres serveurs DNS pour le compte des clients.
* **inline-signing yes** +** dnssec-policy default**: Pour que Bind9 se charge de la génération de clés pour la zone, et de la signature des Resources Records.

# l1-8.zone

![image](https://github.com/Ditch04/Admin_II/assets/156319237/1c84b300-d567-48b9-87c7-e4dfe7bf9d49)
![image](https://github.com/Ditch04/Admin_II/assets/156319237/9dbda25e-028f-41f1-bfaa-1901c7154e41)

Le fichier de zone contient des enregistrements DNS tels que SOA, NS, et A.
* `SOA (Start of Authority)`: Définit le serveur DNS primaire pour la zone et contient des informations cruciales comme le contact administratif et les intervalles de rafraîchissement.
* `NS (Name Server)`: Spécifie le serveur de noms autoritaire pour la zone.
* `A (Address Record)`: Associe des noms d'hôte à des adresses IPv4. Par exemple, ns, www, et blog sont tous associés à 54.37.14.135.

# Dockerfile
![image](https://github.com/Ditch04/Admin_II/assets/156319237/f33245c7-1aa6-4a37-aa0d-79dede0c181f)

Dans ce dockerfile, on se base sur l'image "bind".

On lui ajoute les deux fichiers de configuration (ficher de zone + named.conf).

On met l'utilisateur bind comme propriétaire du dossier /etc/bind pour qu'il puisse l'utiliser.

Et finalement on lance le serveur bind.


# Dig
**dig** est un outil de requête DNS utilisé pour interroger les serveurs DNS. Il est utile pour tester la résolution de noms et pour diagnostiquer les problèmes de configuration DNS.
Commande : dig www.l1-8.ephec-ti.be
![image](https://github.com/Ditch04/Admin_II/assets/156319237/9c94ec76-7f41-4658-b50e-b08465c34ed0)

# DNSSEC

Pour implémenter DNSSEC il faut ajouter les ligne suivante dans le fichier zone:

  `inline-signing yes;` : indique que les signatures seront stockées dans un fichier séparé du fichier de zone original

  `dnssec-policy default;` : indique que Bind va utiliser la politique par défaut pour le DNSSEC(ex : algorithme cryptographique, type de clés, durée de vie de la clé, …)

<img width="731" alt="ds recorde" src="https://github.com/Ditch04/Admin_II/assets/92804246/e1caed35-7a66-417b-ae5b-e0cdcdc9fd91">

Permet de récupérer le DS recorde qui normalement doit etre ajouter a la zone parent.
DS record:

l1-8.ephec-ti.be. IN DS 47477 13 2 0D5A41DD818A249219BD191300C893D561E391139B131C6FFF81140351091650

![test](https://github.com/Ditch04/Admin_II/assets/92804246/f059b9b9-3849-493b-81fc-a9ef9605ebce)

On peut voir avec ce teste que le DNSSEC est bien implémenté a notre service DNS sauf pour la zone parent comme on ne sais pas mettre le DS recorde dans la zone parent.

<img width="1443" alt="rrsig" src="https://github.com/Ditch04/Admin_II/assets/92804246/da07d04f-7e6f-4db3-8e21-1cfc8bff1549">

Avec la première commande on peut voir que le RR pour www.l1-8.ephec-ti.be est bien signé grace au RRSIG. Et avec la seconde on récupère la clé public de notre zone zone (Record DNSKEY).


