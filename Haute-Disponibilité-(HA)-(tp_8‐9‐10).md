# TP 8 : Docker Swarm & HA

_Nous avons tout d'abord changé les hostname des VPS afin de les rendre plus lisibles_

## Création et publication de l'image Docker 
### Observation
DockerHub fonctionne comme un dépot distant pour les images Docker. Dans ce TP, nous exploitons ce service pour stocker une image Docker. Initialement, nous construisons cette image localement, puis nous la transférons vers DockerHub en utilisant la commande "docker push". Cette opération garantit que notre image est disponible à tout moment et de n'importe où, à condition que les serveurs DockerHub soient accessibles.
### Analyse
Pour rendre notre image docker accessible sur dockerhub, nous pouvons effectuer les commandes suivantes :

1. Création d'un fichier Dockerfile avec les instructions pour construire notre image
2. Construction de l'image : docker build -t "user_dockerhub"/"image_name":version 
3. Connexion à DockerHub : docker login
4. Publication de l'image sur DockerHub : docker push "user_dockerhub"/"image_name":version

## Mise en place du Swarm 
### Initialisation
* Le manager 
<img width="352" alt="Screenshot 2024-05-09 at 15 23 44" src="https://github.com/Ditch04/Admin_II/assets/119525664/5871c2e2-8acc-428c-b7e7-fcc2212ab85d">

commande : 

-docker swarm init

-docker swarm join-token manager --> suivre la commande affichée en sortie
* Le worker 
<img width="330" alt="Screenshot 2024-05-09 at 15 23 23" src="https://github.com/Ditch04/Admin_II/assets/119525664/9c81f86f-c809-43c5-b01a-ddced326bbca">

Commande : docker swarm join "token_obtenu_durant_init"

### Vérification du docker host dans Docker Swarm
Commande : Docker info

### Gestion des Node
`Docker node ls` depuis le manager 

<img width="955" alt="Screenshot 2024-05-09 at 15 29 08" src="https://github.com/Ditch04/Admin_II/assets/119525664/1c2e5bfd-a419-4b3c-aaa2-4c21c4b6f75b">

### Changer le type d’un node
Commande : docker node promote OU docker node demote


### Docker Service 

<img width="749" alt="Screenshot 2024-05-09 at 15 41 06" src="https://github.com/Ditch04/Admin_II/assets/119525664/0678197f-93d9-4341-b53d-7fe1d29cef75">

Le service créé est exécuté sur le node manager. 

## DNS Round Robin
* mise en place d'un Round Robin sur notre DNS 

<img width="637" alt="Screenshot 2024-05-09 at 15 35 56" src="https://github.com/Ditch04/Admin_II/assets/119525664/6a447e82-58aa-42e6-9147-5c83f6e30491">


# TP 9 : High Throughput on Woodytoys 
## Docker stack
Cette partie consiste à mettre en commun les ressources (containers) via un docker compose grâce à docker stack.

Commande : docker stack deploy -c docker-compose.yml <nom_choisi_de_stack>

resultat :
![image](https://github.com/Ditch04/Admin_II/assets/156319237/fc0e6e4c-031e-4a72-99d9-9c4f8b0d4590)

### Objectif
L'objectif du docker stack de ce TP09 est de déployer woodytoys sur Swarm.

### Implémentation

Une modification du fichier docker-compose.yml pour le bon lancement des services et du build_push.sh pour publier les images sur un docker hub sont nécessaires. Cette étape permet de déployer correctement les ressources fournies sur notre swarm.

Après la modification de ces fichiers, le lancement des services via notre docker swarm se fait en ligne commande.

### Observations
Concernant les performances de notre infrastructure, nous pouvons utiliser la commande time wget -r <votre_url> pour mesurer le temps nécessaire pour récupérer les ressources de l'URL demandée. Cela nous permet d'avoir une idée de la réactivité de notre système. En combinant cette commande de mesure de temps avec des outils ou des techniques qui simulent un trafic important, nous pouvons observer la réaction de notre infrastructure.

Test avec un replica
<img width="1429" alt="test 1 replic" src="https://github.com/Ditch04/Admin_II/assets/92804246/3715a6d2-4909-46ef-9c12-761ffb4e78dd">


Test avec 3 replicas
<img width="1435" alt="test replic 3" src="https://github.com/Ditch04/Admin_II/assets/92804246/2b2f893c-6875-4ad0-9ae2-cb6c76fee1f5">
On voit qu'il n'y a pas de différence significative.

## Mise en place d’une cache
### Objectif
Accélérer le site woodytoys avec la mise en place d'une cache pour les réponses de la base de données.

### Implémentation
Pour réduire les accès répétés à la base de données, nous avons mis en place un système de cache aside. Les données les plus souvent consultées sont temporairement conservées dans une cache par l'application. Lorsqu'une requête de données est effectuée, le système vérifie si ces données sont présentes dans la cache avant de solliciter la base de données. Si elles s'y trouvent, elles sont directement renvoyées à l'application.
Pour cela nous avons utilisé redit. Redit est une base de données clé-valeur en mémoire et permet d’enregistrer une valeur avec un temps d’expiration, ce qui nous sera très utile pour configurer notre cache.

Temps de réponse lors de la récupération des données en db : 
<img width="1512" alt="First:Nocache:nocdn" src="https://github.com/Ditch04/Admin_II/assets/119525664/8def1f72-79f4-4940-87ae-00bd926a9c48">

Temps de réponse lors de la récupération des données en cache :
<img width="1512" alt="WithCache" src="https://github.com/Ditch04/Admin_II/assets/119525664/5c8348e6-0167-4230-a75d-ca20abc73ed4">



## CDN

Utilisation de gcore pour gérer toutes nos ressources statiques. 

Nous avons suivi la procédure de création d'un custom domain name via CDN. 

Pour rendre cela effectif nous devons modifier notre fichier de zone : 

<img width="730" alt="Screenshot 2024-05-13 at 10 49 34" src="https://github.com/Ditch04/Admin_II/assets/119525664/a9f23403-7705-4e69-9407-e1c9028ec79a">

ainsi que le fichier index.html : 

<img width="1133" alt="Screenshot 2024-05-13 at 10 46 14" src="https://github.com/Ditch04/Admin_II/assets/119525664/d8cc2dab-bf15-42ab-82d4-4af47cb35d81">


## Database
### Observation
L'implémentation d'une solution de réplication de bases de données offre la possibilité de diminuer considérablement la charge sur le serveur principal, ce qui se traduit par une amélioration des performances générales de l'application.
### Analyse
La réplication de bases de données, comme la réplication maître-esclave, est un processus où les données d'une base de données sont copiées de manière asynchrone sur une ou plusieurs autres bases de données, dans ce cas ci une seule.
![image](https://github.com/Ditch04/Admin_II/assets/156319237/e231fb04-5701-44b4-8fe6-9eaa84801774)

Le serveur de base de données principal (**maître**) détient la source de données principale. Toutes les écritures (INSERT, UPDATE, DELETE) sont effectuées sur cette base de données.
Le serveur de base de données **esclave** est une réplique du maître. Il copie de manière asynchrone les données du maître et peut être utilisé pour lire les données. Les écritures ne sont pas autorisées sur les serveurs esclaves.

![image](https://github.com/Ditch04/Admin_II/assets/156319237/f37fd4ea-0e19-4da7-b854-ac0fa74f8644)

### Avantage
- Haute disponibilité : En cas de panne du serveur maître, l'un des serveurs esclaves peut être rapidement promu en tant que nouveau maître, assurant ainsi une continuité du service.

- Répartition de la charge : En distribuant les requêtes de lecture entre le maître et les esclaves, la réplication maître-esclave permet de réduire la charge sur le serveur principal, ce qui peut améliorer les performances globales du système.

- Sauvegarde et restauration : Les serveurs esclaves peuvent être utilisés pour effectuer des sauvegardes sans impacter les opérations sur le serveur maître. De plus, en cas de défaillance du maître, un esclave peut être rapidement rétabli en tant que maître.
