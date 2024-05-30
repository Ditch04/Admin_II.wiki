# TP 8 : Docker Swarm & HA

_Nous avons tout d'abord changé les hostname des VPS afin de les rendre plus lisibles_

## Création et publication de l'image Docker 
### Observation
DockerHub fonctionne comme un dépot distant pour les images Docker. Dans ce TP, nous exploitons ce service pour stocker une image Docker. Initialement, nous construisons cette image localement, puis nous la transférons vers DockerHub en utilisant la commande `docker push`. Cette opération garantit que notre image est disponible à tout moment et de n'importe où, à condition que les serveurs DockerHub soient accessibles.
### Analyse
Pour rendre notre image docker accessible sur dockerhub, nous pouvons effectuer les commandes suivantes :

1. Création d'un fichier Dockerfile avec les instructions pour construire notre image
2. Construction de l'image : docker build -t "user_dockerhub"/"image_name":version 
3. Connexion à DockerHub : docker login
4. Publication de l'image sur DockerHub : docker push "user_dockerhub"/"image_name":version

## Mise en place du Swarm 
### Analyse
L'utilisation de Docker Swarm va permettre d'améliorer les services disponibles en augmentant la disponibilité et les performances via de la scalabilité horizontale. Docker Swarm nous permet également de mettre à jour facilement les services sans devoir les rendre momentanément indisponibles ainsi que nous donner une meilleure tolérance aux pannes.

### Initialisation
Le Docker Swarm est initialisé sur le VPS `manager`. C'est ce VPS qui va gérer le Swarm, les différents nodes de ce Swarm et les services proposés. 

Commandes à utiliser sur le manager : 

- docker swarm init

- docker swarm join-token manager --> suivre la commande affichée en sortie

<img width="352" alt="Screenshot 2024-05-09 at 15 23 44" src="https://github.com/Ditch04/Admin_II/assets/119525664/5871c2e2-8acc-428c-b7e7-fcc2212ab85d">

Commande à utiliser sur un worker : 
- docker swarm join "token_obtenu_durant_init"

<img width="330" alt="Screenshot 2024-05-09 at 15 23 23" src="https://github.com/Ditch04/Admin_II/assets/119525664/9c81f86f-c809-43c5-b01a-ddced326bbca">



### Vérification du docker host dans Docker Swarm
Commande : Docker info

### Gestion des Node
`Docker node ls` depuis le manager 

<img width="955" alt="Screenshot 2024-05-09 at 15 29 08" src="https://github.com/Ditch04/Admin_II/assets/119525664/1c2e5bfd-a419-4b3c-aaa2-4c21c4b6f75b">

### Changer le type d’un node
Commande : docker node promote OU docker node demote


### Docker Service 

Lors de la création d'un service, celui-ci est exécuté sur le node manager. 

<img width="749" alt="Screenshot 2024-05-09 at 15 41 06" src="https://github.com/Ditch04/Admin_II/assets/119525664/0678197f-93d9-4341-b53d-7fe1d29cef75">


## DNS Round Robin
### Analyse 
La mise en place d'un DNS Round Robin sur notre DNS va permettre de gérer la répartition de charge sur les différents serveurs. Cette technique est très facile à mettre en place et offre de la redondance, en cas de panne, d'autres serveurs pourront répondre aux requêtes. 

### Mise en place 

Les lignes suivantes ont été ajoutées au fichier de zone du DNS. 

<img width="637" alt="Screenshot 2024-05-09 at 15 35 56" src="https://github.com/Ditch04/Admin_II/assets/119525664/41b80dcb-f75e-4565-834d-54efa593a84f">


# TP 9 : High Throughput on Woodytoys 
## Docker Stack
### Objectif
L'objectif de ce TP09 est de déployer woodytoys sur Swarm.

### Implémentation

Une modification du fichier docker-compose.yml pour le bon lancement des services et du build_push.sh pour publier les images sur un docker hub sont nécessaires. Cette étape permet de déployer correctement les ressources fournies sur notre swarm.

Après la modification de ces fichiers, le lancement des services via notre docker swarm se fait via la commande `docker stack deploy -c docker-compose.yml <votre_stack>`

<img width="1512" alt="Screenshot 2024-05-27 at 13 18 34" src="https://github.com/Ditch04/Admin_II/assets/119525664/ad743b9a-2ed9-4eee-b15e-0c4a243748d9">


### Observations
Concernant les performances de notre infrastructure, nous pouvons utiliser la commande `time wget -r <votre_url>` pour mesurer le temps nécessaire pour récupérer les ressources de l'URL demandée. Cela nous permet d'avoir une idée de la réactivité de notre système. En combinant cette commande de mesure de temps avec des outils ou des techniques qui simulent un trafic important, nous pouvons observer la réaction de notre infrastructure.

Test avec un replica
<img width="1429" alt="test 1 replic" src="https://github.com/Ditch04/Admin_II/assets/92804246/3715a6d2-4909-46ef-9c12-761ffb4e78dd">


Test avec 3 replicas
<img width="1435" alt="test replic 3" src="https://github.com/Ditch04/Admin_II/assets/92804246/2b2f893c-6875-4ad0-9ae2-cb6c76fee1f5">

### Conclusion
On voit qu'il n'y a pas de différence significative.

## Mise en place d’une cache
### Objectif
Accélérer les requêtes et les performances du site woodytoys, réduire la charge sur la base de données et offrir une meilleure expérience utilisateur.

### Implémentation
Pour réduire les accès répétés à la base de données, nous avons mis en place un système de cache aside. Les données les plus souvent consultées sont temporairement conservées dans une cache par l'application. Lorsqu'une requête de données est effectuée, le système vérifie si ces données sont présentes dans la cache avant de solliciter la base de données. Si elles s'y trouvent, elles sont directement renvoyées à l'application.
Pour cela nous avons utilisé redit. Redit est une base de données clé-valeur en mémoire et permet d’enregistrer une valeur avec un temps d’expiration, ce qui nous sera très utile pour configurer notre cache.

### Observations
Temps de réponse lors de la récupération des données en db : 

<img width="1512" alt="First:Nocache:nocdn" src="https://github.com/Ditch04/Admin_II/assets/119525664/9fd0c7ab-26e3-4ba8-857d-6c36a51d28b0">

Temps de réponse lors de la récupération des données en cache :

<img width="1512" alt="WithCache" src="https://github.com/Ditch04/Admin_II/assets/119525664/b3b9b5c6-5de6-4235-a8a5-1686a832484b">


## CDN
### Analyse 
L'utilisation de CDN va permettre d'améliorer les performances du site web en adressant nos requêtes au serveur le plus proche géographiquement. Un CDN va distribuer les ressources sur des serveurs répartis géographiquement et renvoyer l'utilisateur vers le serveur le plus proche afin d'optimiser le temps de réponse. 

Nous avons suivi la procédure de création d'un custom domain name via CDN sur Gcore. 

Pour rendre cela effectif nous devons modifier notre fichier de zone : 

<img width="730" alt="Screenshot 2024-05-13 at 10 49 34" src="https://github.com/Ditch04/Admin_II/assets/119525664/a9f23403-7705-4e69-9407-e1c9028ec79a">

ainsi que le fichier index.html : 

<img width="1133" alt="Screenshot 2024-05-13 at 10 46 14" src="https://github.com/Ditch04/Admin_II/assets/119525664/d8cc2dab-bf15-42ab-82d4-4af47cb35d81">

Voici les résultats sur le portail de Gcore : 

<img width="1093" alt="Screenshot 2024-05-27 at 13 29 38" src="https://github.com/Ditch04/Admin_II/assets/119525664/fc1094e7-157d-4ee9-a44f-15703f2beab1">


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

### Inconvénient 
- Point de défaillance unique : Si le serveur maître tombe en panne, les écritures ne peuvent plus être effectuées jusqu'à ce qu'un nouveau maître soit désigné.
- Consistance retardée : Les données peuvent ne pas être immédiatement synchronisées entre le maître et les esclaves, ce qui peut entraîner une lecture de données obsolète.


# TP 10 : High Scalability On Woodytoys
## Découpage en microservices

Nous avons séparé le service woody_api en trois micros-services : `api_order`, `api_misc` et `api_products`.

Configuration du docker-compose.yml

![image](https://github.com/Ditch04/Admin_II/assets/156319237/8e1e7066-b647-4fc8-9c52-a0ffc44f01a3)

Il faut ajouter les trois nouvelles api des trois microservices dans le fichier de configuration `default.conf` du reverse-proxy.

<img width="937" alt="route api" src="https://github.com/Ditch04/Admin_II/assets/92804246/3c0f6cf7-d7c1-49eb-abaf-8d67c522745c">


# Utilisation d'un message broker (RabbitMQ)
Nous avons intégré RabbitMQ comme message broker dans notre application Woodytoys pour permettre une communication asynchrone entre nos microservices.

RabbitMQ est un service intermédiaire permettant aux microservices d'échanger des messages de manière découplée.

Configuration du `docker-compose.yml` 

![image](https://github.com/Ditch04/Admin_II/assets/156319237/2d528d08-5fb4-4bca-a161-8c1b0ec883b4)


Configuration de la connexion à RabbitMQ :

Dans le fichier `main.py`, Utilisation de la bibliothèque pika :

![image](https://github.com/Ditch04/Admin_II/assets/156319237/278eb8ba-d40e-4413-8ef3-7e2f4cb072d2)

Nous avons récupéré l'hôte RabbitMQ à partir de la variable d'environnement RABBITMQ_HOST

![image](https://github.com/Ditch04/Admin_II/assets/156319237/df296dc9-b2db-47d4-bbe9-cc1a846f92df)

Établissement de connexion à RabbitMQ en utilisant pika.BlockingConnection 
* ligne de commande :  **`connection = pika.BlockingConnection(pika.ConnectionParameters(rabbitmq))`**

Création d'un canal (channel) pour interagir avec RabbitMQ:
* ligne de commande : **`channel = connection.channel()`**

Avant de pouvoir envoyer ou recevoir des messages, nous devons déclarer une file d'attente dans RabbitMQ :
* ligne de commande : **`channel.queue_declare(queue='order_queue', durable=True)`**

Nous avons déclaré une file d'attente nommée '**order_queue**' qui sera utilisée pour stocker les messages relatifs aux commandes.

Envoi d'un message à RabbitMQ :

![image](https://github.com/Ditch04/Admin_II/assets/156319237/a8abaf96-d131-45a1-b4af-d5a1c7274a52)

Lorsqu'une nouvelle commande est créée, nous envoyons un message contenant les détails de la commande à RabbitMQ :
Dans la fonction `process_order()`, après avoir validé et enregistré la commande, nous envoyons un message à RabbitMQ en utilisant `channel.basic_publish()`.

Le message est envoyé à la file d'attente `order_queue `(spécifiée par routing_key) sous forme de chaîne JSON contenant l'ID de la commande et son statut.

En utilisant RabbitMQ comme message broker, nous avons obtenu plusieurs avantages :

**Découplage des microservices** : Les microservices peuvent communiquer de manière asynchrone sans dépendre directement les uns des autres. L'envoi d'un message à RabbitMQ permet à un microservice de déléguer une tâche à un autre microservice sans avoir à attendre une réponse immédiate.

**Résilience** : En cas de panne d'un microservice consommateur, les messages restent dans la file d'attente RabbitMQ jusqu'à ce que le microservice soit à nouveau disponible pour les traiter. Cela évite la perte de messages et assure une reprise transparente du traitement.

**Scalabilité** : Les microservices peuvent être mis à l'échelle indépendamment en fonction de la charge de travail. Plusieurs instances d'un microservice peuvent consommer les messages de la même file d'attente RabbitMQ pour répartir la charge de traitement.

# Utilisation d'une API gateway

<img width="905" alt="api" src="https://github.com/Ditch04/Admin_II/assets/92804246/bf922bbb-f63e-4cbe-8773-c887f3d45d5d">


Avantage de l'API gateway
* **Point d'entrée unique** :  L'API Gateway fournit un point d'entrée unique pour toutes les demandes des clients, simplifiant ainsi l'accès aux services back-end.
* **Agilité et Flexibilité** : En permettant une abstraction des services back-end, l'API Gateway facilite les modifications et les évolutions des services sans impacter directement les clients.
* **Sécurité Améliorée** : Elle peut gérer l'authentification, l'autorisation, et d'autres aspects de la sécurité, comme la limitation du débit (rate limiting) et la prévention des attaques DDoS.

# cmd souvent utilisé:

- docker build -t votre_user_sur_docker_hub/image_name:version .

- docker login

- docker push votre_user_sur_docker_hub/image_name:version

- docker swarm init

- docker swarm join-token manager ou worker

- docker info (et regardez dans la section 'swarm')

- docker service create --name web -p 8080:80 --replicas 2 votre_user/votre_image:version

- docker stack deploy -c docker-compose.yml <votre_stack>

- docker stack rm stack_1

- time wget -r <votre_url>

- docker service scale web=5
