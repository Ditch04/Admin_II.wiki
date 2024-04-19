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
| # | Menace | Probabilité | Impacte | Estimation du risque | Contre-Mesure 
--| ------ | ----------- | ------- | -------------------- | ------------
1| DOS (Denial Of Service)| Moyenne| Fort | Elevé | Serveur de backup  
2| Mauvais contrôle d'accès | Moyenne | Fort | Elevé | Isolation des services
3| Faille cryptographique | Haute | Moyen | Elevé | Mises à jour régulière
4| Attaque par injection | Faible| Fort| Moyen | Sécurisation des champs d'entrée




## 4. Contre-mesures pour contrer les risques
### DOS (Denial Of Service)
L'installation et la configuration d'un pare-feu laissant passer le trafic des ports nécessaire.

### Mauvais contrôle d'accès
Implémentation d'une authentification robuste

### Faille cryptographique
Mise à jour régulière des logiciels et des bibliothèques.


### Attaque par injection
Le contrôle dans les validations des entrées avant tout.

## 5. Risques résiduels et Organisation des réactions en cas d’incident (détection/réaction/récupération)
## DOS (Denial of Service)
### Détection
Une attaque Dos peut être détecter lors d'un arrêt net des services.

### réaction
Une attaque de type DoS peut se traduire par la récupération des données du serveur hôte ou celles du fournisseur. Si nécessaire, contactez le fournisseur.

### récupération
Si des sauvegardes régulières ont bien été effectuées sur un serveur de backup avant l'attaque, la restauration des données à partir de ces sauvegardes est sûrement la solution la plus efficace pour récupérer les données perdues ou corrompues.

## 6. Amélioration continue