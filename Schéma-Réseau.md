![Schéma Réseau Admin II](https://github.com/Ditch04/Admin_II/assets/119525664/a088d263-e2a3-4b64-a621-52653696708e)

Le VPS est joignable à l'adresse IP 54.37.14.135 et héberge les différents services de l'infrastructure. 
Un firewall interne protège l'accès au VPS. 

Les différents services sont dockerisés et répartis en plusieurs zones, représentées concrètement par des docker networks : 
* La DMZ héberge le DNS et le serveur web (docker network 172.17.0.0/24)
* La zone interne héberge le serveur mail (docker network 172.23.0.0/16)
* La DB se trouve dans une zone à part, joignable par le serveur web via le port 3036

