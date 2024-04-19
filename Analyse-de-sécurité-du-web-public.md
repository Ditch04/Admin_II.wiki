## 1. Identification des biens à protéger
Le serveur web héberge plusieurs sites web et une base de donnée. Le serveur web est hébergé sur plusieurs conteneurs Docker.
1. Le conteneur NGINX est configuré pour accepter les connexions HTTP et HTTPS sur les ports 80 et 443. Il est intégré au réseau 'dmz' pour échanger des données avec le conteneur PHP. En outre, il utilise un volume pour stocker les certificats TLS et un autre pour héberger les pages HTML des sites web.
2. Un container PHP, Pour extraire les pages PHP des différentes pages des sites web, un volume a été configuré.
3. Un container MARIADB, il est dédié à la gestion de la base de données MariaDB.

## 2. Vulnérabilités et menaces pesant sur ces biens
### 1. DOS (Denial Of Service)

## 3. Evaluation des risques
## 4. Contre-mesures pour contrer les risques
## 5. Risques résiduels et Organisation des réactions en cas d’incident
## 6. Amélioration continue
## 7. Tableau des Menaces et leurs Contre-mesures