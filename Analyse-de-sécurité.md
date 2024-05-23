# Schéma Réseau 

![Schéma Réseau Admin II](https://github.com/Ditch04/Admin_II/assets/119525664/a70397b5-18f7-44cb-9cdd-a3864ac8e4bd)


Le VPS est joignable à l'adresse IP 54.37.14.135 et héberge les différents services de l'infrastructure. 
Un firewall interne protège l'accès au VPS. 

Les différents services sont dockerisés et répartis en plusieurs zones, représentées concrètement par des docker networks : 
* Le network net est le réseau principal : il héberge le DNS, le serveur mail et le serveur web.  
* La DB est connectée au serveur web via un network 'db' séparé. 


# VPS
## 1. Que faut-il protéger ? 

* Sécurité physique du serveur 
* Accès au serveur 
* Communications avec le serveur 
* Données sauvegardées sur le serveur
* Services hébergés sur le serveur 

## 2. Menaces et leurs contre-mesure

| Vulnérabilité | Probabilité | Impact | Contre-mesures |
| --- | --- | --- | --- |
| Indisponibilité du VPS suite à un problème du fournisseur | Faible | Très élevé : les services et données sont inaccessibles | Backup des fichiers et données / Backup de VPS chez un autre fournisseur |
| Exploitation de faille dans le système d’exploitation | Elevée | Elevé : Possibilité de gain d'accès root au serveur (fuite de données, risque d’indisponibilité, de détournement,...) | Mises à jour fréquentes de l'OS |
| Exploitation de failles dans les logiciels applicatifs | Elevée | Elevé : fuite de données, risque d’indisponibilité, de détournement,... | Mise à jour des logiciels |
| Accès non-autorisé au VPS (vulnérabilité d'authentification/ Brute-force) | Elevée | Elevé : accès à un utilisateur non privilégié ou root sur le serveur | Supprimer l’accès distant à l’utilisateur root / Utiliser de l’authentification forte (mot de passe fort, par clé, ou MFA) / Utiliser un service de prévention d’intrusion comme Fail2Ban |
| Perte des configurations du VPS | Moyenne | Elevé : Perte de tout le travail | backup des configurations sur un repo Github |
| Perte des données utilisateurs | Elevée | Faible dans le cadre du cours | Backup des données |
| Fuite des données utilisateurs | Elevée | Faible dans le cadre de ce cours | Chiffrement des communication / Politique d’authentification forte |
| Indisponibilité des services à cause d'une attaque DDoS | Elevée | Elevé | Infrastructure anti-DDoS chez le fournisseur |



## 3. Sécurité mise en place

* Mise à jour du système d'exploitation pour réduire le risque d'exploitation par des attaquants
* Modification du port d'écoute SSH par défaut afin d'éviter les attaques automatisées qui visent généralement le port par défaut
* Création d'un utilisateur avec des droits restreints pour réduire la surface d'attaque 
* Désactivation de l'accès SSH pour l'utilisateur root pour éviter l'attaque brute-force directement sur l'utilisateur root
* Configuration du pare-feu pour limiter le trafic entrant et sortant 
* Installation et configuration de Fail2ban pour réduire les intrusions frauduleuses
* Authentification SSH par clé afin de renforcer la sécurité de l'accès au serveur (plus sécurisé que mot de passe)


# DNS
## 1. Que faut-il protéger ?

* Fichiers de configuration du DNS
* Fichiers de zone DNS
* Informations concernant les noms de domaine et adresses IP
* Connexion réseaux pour accéder au service DNS
* Permissions de sollicitation du DNS

## 2. Menaces et leurs contre-mesures

| Vulnérabilité | Moyen d'exploitation | Fréquence | Impact | Contre-mesures |
| --- | --- | --- | --- | --- |
| Attaques par déni de service (DDoS) | Inondation de requêtes DNS | Élevée | Élevé (interruption complète du service DNS) | Utilisation de pare-feu et de logiciels de détection d'intrusion |
| Injection de requêtes DNS malveillantes | Spoofing d'adresses IP, utilisation de requêtes malveillantes, cache poisoning | Moyenne | Moyen (réponses DNS incorrectes, divulgation d'informations sur le serveur DNS) | Utilisation de signatures **DNSSEC** |
| Vulnérabilités du logiciel | Exploitation de vulnérabilités connues | Faible à élevée | Faible à élevé | Mises à jour régulières du logiciel du serveur DNS |
| Tunneling DNS | Contournement de pare-feu | Moyen | Elevé | Renforcer le contrôle et la surveillance du trafic DNS |

## 3. Sécurité mise en place 

### Mise en place du DNSSEC

L'ajout d'un DNSSEC permet de crypter le message afin de le rendre non déchiffrable et donc non altérable. 

Les différentes étapes de la mise en place d'un DNSSEC sont les suivantes : 

1. Génération des deux paires de clés cryptographiques : une paire de clés de signature de zone (KSK) et une paire de clés de signature de données (ZSK). La KSK va permettre de signer la ZSK. Ces clés servent à signer les DNS Records. 

2. Configuration du DNS afin qu'il prenne en charge DNSSEC. La directive "dnssec-validation yes;" indique que la validation DNSSEC est activée.

3. Signature de la zone DNS : chaque Record de la zone doit être signé avec la clé ZSK. 

4. Publications des clés DNSSEC : les KSK et ZSK doivent être publiées dans la zone DNS en ajoutant des Records DNSKEY correspondants à la zone. 

5. Ajout des Records RRSIG : les RRSIG sont ajoutés à la zone pour signer numériquement les enregistrements DNS. Ces Records sont générés en utilisant la ZSK et sont inclus dans la zone DNS. 

6. Vérification de la configuration DNSSEC : la configuration DNSSEC peut être vérifiée à l'aide d'outils qui s'assurent que la zone est correctement signée ainsi que les Records DNSSEC soient bien enregistrés. 


### Désactivation du mode récursif du SOA

La désactivation du mode récursif du SOA vise à limiter la fonctionnalité de résolution de noms de domaine offerte par un serveur DNS. 

Le mode récursif du SOA contrôle si le serveur DNS autorise les requêtes provenant d'autres serveurs DNS ou de clients qui demandent la résolution de noms de domaine pour des adresses qu'ils ne peuvent pas résoudre eux-mêmes. Lorsque le mode récursif est désactivé dans le SOA, le serveur DNS ne répondra pas aux requêtes récursives provenant de l'extérieur de la zone qu'il autorise.

En désactivant le mode récursif, on réduit la surface d'attaque du DNS. 

# MAIL

## 1. Identifier le bien à protéger. 

Le serveur mail est hébergé sur un VPS. Le serveur mail est exécuté dans un conteneur docker lancé sur ce VPS. L’image utilisée pour le serveur mail est « docker-mail-server » qui est une messagerie simple et complète et déjà prête d’utilisation. Ce serveur n’utilise que des fichiers de configuration, donc pas de base de données.

## 2. Lister les vulnérabilités et menaces pesant sur ce biens. 

### Menace de confidentialité
Les données des utilisateurs et les messages échangés entre les utilisateurs doivent rester confidentiels donc il ne doit pas y avoir une faille de sécurité au niveau du serveur mail et aussi au niveau des envois des messages. Les communications entre les utilisateurs doivent être chiffrées correctement.

### Les SPAMS
Les spams sont des emails envoyés en grande quantité à des utilisateurs qui ne l’ont pas demandé et souvent pour faire de la publicité. Le but des spams est donc d’inonder les boîtes mail des utilisateurs. Donc les spam doivent pouvoir être repérés et traités pour ne pas inonder les boîtes des utilisateurs (envoyés dans les indésirables).

### L'intégrité des données.
Il faut s'assurer que le message du mail en lui-même n'a pas été modifié pendant la transmission. Soit par une simple erreur ou par usurpation d'identité (exemple envoyer un mail depuis une autre adresse mail en usurpant une autre adresse, on appelle ça le spoofing).

### La disponibilité.
Le serveur doit être accessible et fonctionnel, donc il ne doit pas être blacklisté et ne doit pas être down ou mit down par des attaques par déni de service, par exemple. Histoire d'être toujours disponible pour ses utilisateurs.

## 3. Evaluer les risques.
 
N° | Menace | Probabilité | Impacte | Estimation du risque | Contre-Mesure 
--| ------ | ----------- | ------- | -------------------- | ------------
1| Confidentialité | Elevé | Fort | Elevé | Chiffrement des échanges mail et accessiblilité de la boite mail.
2| Spam | Elevé | Fort | Elevé | Filtre anti-spam pour les mail 
3| Disponibilité du service mail | Moyen | Fort | Elevé | légitimé son domaine et empecher les attaque de déni de service qui peuvent mettre down le service mail.
4| Intégrité des données | Moyen | Fort | Elevé | Chiffrement des échanges mail




## 4. Choisir et mettre en oeuvre des contre-mesures pour contrer les risques. 

### Filtre anti-spam

Le filtre anti-spam est mis en place sur le serveur mail et permettra d’inspecter les mails pour classer les mails autorisés des mails indésirables. Le filtre va trier les mails grâce à plusieurs choses. La White liste est une liste des adresses mails source considérées comme légitimes. La Blacklist est l’inverse de la white-liste elle liste toutes les adresses ou serveurs déjà identifiés dans l’envoi de spams. Il peut aussi analyser le contenu du mail pour repérer les éventuels mots et patterns de mots utilisés le plus souvent dans les spams. La mise en place d’un anti-spam protège des spams, mais aussi offre une légitimité supplémentaire au Service mail donc il participe aussi à la disponibilité du service mail.
Il faut aussi empêcher les spams sortants,, c'est pour ça qu'il est important de légitimer son domaine, pour que les autres services mail ne nous considèrent pas comme un domaine envoyant des spams et qu'on se retrouve dans la blacklistée par les autres serveurs mail.
C'est pour ça qu'il est important d'utiliser DKIM pour signer les mails et de publier les ip autoriser d'utiliser le domaine avec SPF.

### Chiffrement des emails
Pour chiffrer les mails, il y a le chiffre chiffrement TLS permet de chiffrer les mails SMTP,  POP,  IMAP entre la couche transport et application pendant la communication entre deux serveurs. TLS utilise la cryptographie asymétrique donc chaque serveur qui communique aura besoin d’un certificat TLS pour garantir l’authenticité des clés publiques utilisées lors de chaque échange.

### Légitimer son domaine
Pour légitimer son domaine et qu’il soit dans la White-liste des anti-spam cités plus haut il faut prouver aux autres serveurs mails que notre domaine est digne de confiance. Il faut donc mettre en place des bonnes pratiques, comme.
* Signer les mails avec DKIM (ce qui permet à un externe de vérifier que l’e-mail est bien valide).
* Annoncer sa politique de gestion anti-spam avec DMARC.
* Publier les IP autorisés pour notre domaine avec SPF (permettre aux autres domaines de vérifier qu’une adresse mail vient bien de notre domaine.)
Après cette mise en place, notre serveur peut passer les tests DNSWL et DNSBL et logiciels anti-spam. Ce qui donnera une légitimité à notre domaine donc il ne sera pas Blacklist et donc il sera disponible.

### Vérifier l'intégrité des données.
DKIM est aussi utilisé pour vérifier l'intégrité des dons comme chaque mail est signé. La cryptographie asymétrique est utilisée pour fournir cette signature DKIM à chaque mail envoyé. Ce système permet à la personne qui reçois le mail de vérifier que le mail reçu est bien valide grâce à la clé publique pour vérifier la signature DKIM. La mise en place de signatures DKIM va donc permettre de vérifier l'intégrité des données de chaque mail.

## 5. Prévoir les risques résiduels et organiser la réaction en cas d’incident. 

* Pour améliorer la confidentialité des mails échangé entre les différents utilisateurs du service mail, il faut s'assurer aussi que chaque compte utilisateur ait accès à leurs boîtes mail de manière sécurisée et qu'aucune autre personne non autorisée n'ait accès à ces boîtes mail qui ne leur appartient pas.

* En cas de désastre ou d'attaque sur le serveur mail non anticiper il faut pouvoir relancer les services le plus vite possible et le plus à jour possible c'est pour ça qu'il faut faire le plus souvent des backup de toutes les informations enregistrées dans ce serveur mail (les comptes des différents utilisateurs, les e-mails envoyés et reçus etc).


## 6. Evaluer et maintenir les contre-mesures

Pour maintenir les contre-mesures à jour, il faut les mettre à jour le plus souvent possible, mais aussi se tenir au courant des nouvelles technologies mises en place pour sécuriser le service mail, et donc aussi des nouveaux moyens mis en œuvre par les pirates informatiques pour pirater et attaquer directement les serveurs mail.


# WEB 

## 1. Identification des biens à protéger
Le serveur web héberge plusieurs sites web et une base de donnée. Le serveur web est hébergé sur plusieurs conteneurs Docker.

Un conteneur Nginx, il est configuré pour accepter les connexions HTTP et HTTPS sur les ports 80 et 443. Il est intégré a un réseau pour échanger des données avec le conteneur PHP et il utilise un volume pour stocker les certificats TLS et un autre pour héberger les pages HTML des sites web.

Un container PHP, Pour extraire les pages PHP des différentes pages des sites web, un volume a été configuré.

Un container MARIADB, il est dédié à la gestion de la base de données MariaDB.

Tout ces containers permettent le bon fonctionnement de deux sites web : [www.l1-8.ephec-ti.be](http://www.l1-8.ephec-ti.be/) et [blog.l1-8.ephec-ti.be](http://blog.l1-8.ephec-ti.be/)

## 2. Vulnérabilités et menaces pesant sur ces biens
### DOS (Denial Of Service)
Le DOS sur un serveur web implique d'inonder un serveur avec un grand nombre de requêtes, le mettant hors service pour les utilisateurs légitimes. Ces attaques paralysent le serveur, provoquant ainsi une interruption du service.
### Mauvais contrôles d'accès
Un mauvais contrôle d'accès peut permettre à des utilisateurs non autorisés d'exploiter des informations auxquelles ils ne devraient pas avoir accès, accéder à des données confidentielles ou perturber le bon fonctionnement du serveur.
### Faille cryptographique
Une faille cryptographique sur un serveur web constitue une faille de sécurité qui met en péril à la fois la confidentialité et l'intégrité des données transmises entre le serveur et les clients.
### Attaque par injection
L'attaque par injection est une menace très courante et des plus dangereuses pour les serveurs Web. Elle se produit lorsque les applications web ne vérifient pas correctement les données que les utilisateurs fournissent, ce qui permet aux pirates d'exécuter des requêtes malveillantes sur la base de données du serveur.
### Interception des communications 
Les données transitant entre le client et le serveur n'étant pas chiffrées, peuvent être lues à l'interception. Ce qui représente une grosse faille de sécurité et peut compromettre la confidentialité des données.


## 3. Evaluation des risques
| # | Menace | Probabilité | Impacte | Estimation du risque | Contre-Mesure 
--| ------ | ----------- | ------- | -------------------- | ------------
1| DOS (Denial Of Service)| Moyenne| Fort | Elevé | Serveur de backup  
2| Mauvais contrôle d'accès | Moyenne | Fort | Elevé | Isolation des services
3| Faille cryptographique | Haute | Moyen | Elevé | Mises à jour régulière
4| Attaque par injection | Faible| Fort| Moyen | Sécurisation des champs d'entrée
5| Interception des communications | Moyenne | Fort | Elevé | Utilisation de HTTPS
6| Confiance des utilisateurs | Faible | Moyenne | Faible | Utilisation de HTTPS


## 4. Contre-mesures pour contrer les risques
### Protection DOS (Denial Of Service)
* Mise en place des mécanismes de protection contre les attaques DDoS, tels que des pare-feu, des systèmes de détection d'intrusion (IDS) et des services de mitigation DDoS.
* Utilisation des services de CDN (Content Delivery Network) pour distribuer la charge du trafic et atténuer les attaques DDoS en redirigeant le trafic vers des serveurs répartis géographiquement.

### Attaque par injections
* Utilisation des requêtes préparées ou des procédures stockées pour interagir avec la base de données. Cela empêche les attaquants d'injecter du code SQL malveillant en séparant les données des instructions SQL.
* Validation et filtrage de toutes les entrées utilisateur pour éviter l'exécution de commandes SQL non autorisées. Utilisation des fonctions de filtrage et d'échappement appropriées pour les données entrantes.

### Implémentation du protocole HTTPS 
* Utilisation du protocole HTTPS pour chiffrer les communications entre le client et le serveur. Cela garantit que les données sont sécurisées et ne peuvent pas être lues en cas d'interception.
* Mise en œuvre des certificats SSL/TLS valides sur votre serveur web pour établir une connexion sécurisée avec les clients. 
* Utilisation des outils tels que Certbot pour faciliter l'obtention et la gestion des certificats.

### Sécurisation de la base de données 

* Isolation de la base de données en utilisant un conteneur Docker différent pour le serveur web et la base de données. Utilisation d'un réseau Docker différent pour les communications serveur web -> DB. 
* Ne pas stocker les mots de passe de la base de données sur des plateformes ou des dépôts publics tels que GitHub. Utiliser des méthodes sécurisées pour gérer les secrets, comme les Docker Secrets ou des outils de gestion des secrets dédiés.
* Restreindre l'accès à la base de données en configurant des pare-feu et des listes de contrôle d'accès (ACL) pour autoriser uniquement les connexions provenant des sources légitimes.
* Application des bonnes pratiques de sécurité, comme la mise à jour régulière du système de gestion de base de données, la limitation des privilèges des utilisateurs, et la sauvegarde régulière et sécurisée des données.

## 5. Risques résiduels et Organisation des réactions en cas d’incident (détection/réaction/récupération)
### DOS (Denial of Service)
### Détection
Une attaque Dos peut être détecter lors d'un arrêt net des services.

### réaction
Une attaque de type DoS peut se traduire par la récupération des données du serveur hôte ou celles du fournisseur. Si l'attaque concerne le fournisseur il faut le contacter au plus vite, pour qu'il puisse intervenir et régler cette faille de sécurité.

### récupération
Normalement des sauvegardes régulières sont effectuées sur le serveur de backup. Donc après une attaque, la restauration des données à partir de ces sauvegardes est la solution la plus adequate et efficace pour récupérer les données perdues ou corrompues.Et ainsi permettre au service web d'être à nouveau fonctionnel, comme avant l'attaque DoS.





## Sources
* https://www.fortinet.com/fr/resources/cyberglossary/email-security
* https://www.checkpoint.com/fr/cyber-hub/threat-prevention/what-is-email-security/top-5-email-security-threats/
* https://www.economie.gouv.fr/entreprises/comment-lutter-contre-spams
* https://epheclln.github.io/admin-II/th%C3%A9orie/7.%20Gestion%20et%20s%C3%A9curisation%20d'un%20service%20mail.html