![image](https://github.com/Ditch04/Admin_II/assets/156319237/2c10231f-2bef-4748-8ba0-af6387494b04)

Bloc pour configuration global :

* `events {}`: Ce bloc est utilisé pour définir des options spécifiques aux événements du serveur Nginx.

Configuration des logs :

* `log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status "$request" $body_bytes_sent';`: Cette ligne définit un format de journalisation personnalisé nommé log_per_virtualhost. Il enregistre des informations telles que l'hôte, l'adresse IP du client, le temps local, le statut de la requête, la requête elle-même et la taille de la réponse.
* `access_log /dev/stdout log_per_virtualhost;`: Cette directive configure l'enregistrement des journaux d'accès. Les journaux sont envoyés vers la sortie standard (/dev/stdout) en utilisant le format log_per_virtualhost défini précédemment.

Juste après viennent les directives `ssl_certificate `et `ssl_certificate_key` qui spécifient les chemins vers les certificats SSL et les clés privées SSL pour chaque serveur virtuel HTTPS.


Configuration des serveurs virtuels :

* les blocs `server {}` contiennent la configuration spécifique de chaque serveur virtuel.

* Les lignes `listen` spécifient les ports sur lesquels chaque serveur virtuel écoute les requêtes HTTP et HTTPS.

* Les lignes `server_name` spécifie le nom du serveur pour lequel cette configuration s'applique.

* Les lignes `return 301 https://$host$request_uri;` redirige toutes les requêtes HTTP vers HTTPS.



* Les directives `root `spécifie le répertoire racine où se trouvent les fichiers du site web pour chaque serveur virtuel.

* Le serveur virtuel hébergeant www.l2-10.ephec-ti.be prend également en charge les scripts PHP grâce à la directive location qui traite les fichiers PHP à l'aide de FastCGI.

