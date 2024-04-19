## 1. Identification des biens à protéger
Le serveur web héberge plusieurs sites web et une base de donnée. Le serveur web est hébergé sur plusieurs conteneurs Docker.
1. Le conteneur NGINX est configuré pour accepter les connexions HTTP et HTTPS sur les ports 80 et 443. Il est intégré au réseau 'dmz' pour échanger des données avec le conteneur PHP. En outre, il utilise un volume pour stocker les certificats TLS et un autre pour héberger les pages HTML des sites web.
2. Un container PHP, Pour extraire les pages PHP des différentes pages des sites web, un volume a été configuré.
3. Un container MARIADB, il est dédié à la gestion de la base de données MariaDB.

## 2. Vulnérabilités et menaces pesant sur ces biens
### DOS (Denial Of Service)
Le DOS sur un serveur web implique d'inonder un serveur avec un grand nombre de requêtes, le mettant hors service pour les utilisateurs légitimes. Ces attaques paralysent le serveur, provoquant ainsi une interruption du service.
### Mauvais contrôles d'accès
Un mauvais contrôles d'accès peut permettre à des utilisateurs non autorisés d'exploiter des informations auxquelles ils ne devraient pas avoir accès, accéder à des données confidentielles ou perturber le fonctionnement régulier du serveur.
### Faille cryptographique
Une failles cryptographique sur un serveur Web constitue à une faille de sécurité qui met en péril à la fois la confidentialité et l'intégrité des données transmises entre le serveur et les clients.
### Attaque par injection
L'attaque par injection est une menace très courante et des plus dangereuses pour les serveurs Web. Elle se produit lorsque les applications web ne vérifient pas correctement les données que les utilisateurs fournissent, ce qui permet aux pirates d'exécuter des requêtes malveillantes sur la base de données du serveur.


## 3. Evaluation des risques
| # | Menace | Probabilité | Impact| Estimation du risque | Contre-mesures |
| --- | --- | --- | --- | --- |
| 1 | Moyenne | Élevée | Élevé (interruption complète du service DNS) | Utilisation de pare-feu et de logiciels de détection d'intrusion |
| 2 | Hameçonnage, redirection vers des sites malveillants | Moyenne à élevée | Moyen à élevé (divulgation d'informations d'identification, compromission de la zone DNS) | Utilisation de pare-feu et de logiciels de détection d'intrusion, utilisation de techniques d'authentification et d'autorisation |
| 3 | se procurer l'accès au traffic grace à un tiers | Moyenne à élevée | Moyen à élevé (accès au service DNS) | Sensibiliser le personnel au caractère confidentiel et sécurisé du traffic DNS |
| 4 | Spoofing d'adresses IP, utilisation de requêtes malveillantes, cache poisoning | Moyenne | Moyen (réponses DNS incorrectes, divulgation d'informations sur le serveur DNS) | Utilisation de signatures **DNSSEC** |


## 4. Contre-mesures pour contrer les risques
## 5. Risques résiduels et Organisation des réactions en cas d’incident
## 6. Amélioration continue
## 7. Tableau des Menaces et leurs Contre-mesures