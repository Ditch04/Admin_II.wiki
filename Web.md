# Vidéo screencast config et sécu web
Vidéo Web: [Lien Vidéo](https://ephec-my.sharepoint.com/:v:/r/personal/he202170_students_ephec_be/Documents/3T/2Tbis/Admin/Vid%C3%A9os%20examen/Web.mov?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=ge5jeD)

# Configuration Nginx
![image](https://github.com/Ditch04/Admin_II/assets/156319237/2c10231f-2bef-4748-8ba0-af6387494b04)

Configuration global :

* `events {}`: Ce bloc est utilisé pour définir des options spécifiques aux événements du serveur Nginx.

Logs :

* `log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status "$request" $body_bytes_sent';`: Cette ligne définit un format de journalisation personnalisé nommé log_per_virtualhost. Il enregistre des informations telles que l'hôte, l'adresse IP du client, le temps local, le statut de la requête, la requête elle-même et la taille de la réponse.
* `access_log /dev/stdout log_per_virtualhost;`: Cette directive configure l'enregistrement des journaux d'accès. Les journaux sont envoyés vers la sortie standard (/dev/stdout) en utilisant le format log_per_virtualhost défini précédemment.

Juste après viennent les directives `ssl_certificate `et `ssl_certificate_key` qui spécifient les chemins vers les certificats SSL et les clés privées SSL pour chaque serveur virtuel HTTPS.


Serveurs virtuels :

* les blocs `server {}` contiennent la configuration spécifique de chaque serveur virtuel.

* Les lignes `listen` spécifient les ports sur lesquels chaque serveur virtuel écoute les requêtes HTTP et HTTPS.

* Les lignes `server_name` spécifie le nom du serveur pour lequel cette configuration s'applique.

* Les lignes `return 301 https://$host$request_uri;` redirige toutes les requêtes HTTP vers HTTPS.



* Les directives `root `spécifie le répertoire racine où se trouvent les fichiers du site web pour chaque serveur virtuel.

* Le serveur virtuel hébergeant www.l2-10.ephec-ti.be prend en charge les scripts PHP grâce à la directive `location` qui traite les fichiers PHP à l'aide de FastCGI.

# Configuration docker-compose.yml
![image](https://github.com/Ditch04/Admin_II/assets/156319237/e9fed3c8-2b05-40e7-a7fe-903afce049ac)

On a 3 container (`web`, `php`, `db`) dans deux réseaux (`dmz`, `db_net`).

Le `web `mappe les ports 80 et 443 pour recevoir des requêtes http et https et a accès au dossier des pages web et aux certificats (dans des volumes docker).

Pour le container `php`, on définit des variables qui seront utilisées dans le script php et on lui donne aussi accès au volume des pages web.

Le container `mariadb` définit des variables pour que les autres composants puisse trouver les informations sur le mot de passe etc ; et a accès à deux volumes docker pour sa configuration.

# Dockerfile (php)
![image](https://github.com/Ditch04/Admin_II/assets/156319237/31eb1d90-eb38-48a3-91fd-3182298d056f)

Ce fichier permet de créer une image php depuis l'image php:8.3-fpm

# products.php
![image](https://github.com/Ditch04/Admin_II/assets/156319237/58053896-eef0-4458-b663-fa9315421d8c)

C'est le script php pour la page www.l1-8.ephec-ti.be/products.php qui va se connecter à la base de donnée et remplir un tableau en fonction du contenu.

# woodytoys.sql
![image](https://github.com/Ditch04/Admin_II/assets/156319237/7ade22e1-ed8c-4eef-91e9-507afeb0b648)

Ce fichier permet de créer les tables dans la base de données.

# my-resolve.conf
![image](https://github.com/Ditch04/Admin_II/assets/156319237/630e92fe-0d68-44ca-a975-47139dc92e21)

Ce fichier permet d'autoriser la résolution de noms dans la configuration.

# Dockerfile (nginx)
![image](https://github.com/Ditch04/Admin_II/assets/156319237/359fdf2a-032e-4d72-82a4-0a3e06764e8d)

Ce Dockerfile configure un serveur Nginx capable de servir des pages web en HTTP et HTTPS, en obtenant et en gérant automatiquement les certificats SSL/TLS via Let's Encrypt.