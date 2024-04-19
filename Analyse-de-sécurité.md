# Analyse de sécurité du DNS public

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
| Attaques de phishing | Hameçonnage, redirection vers des sites malveillants | Moyenne à élevée | Moyen à élevé (divulgation d'informations d'identification, compromission de la zone DNS) | Utilisation de pare-feu et de logiciels de détection d'intrusion, utilisation de techniques d'authentification et d'autorisation |
| Vol ou compromission d'informations d'identification | se procurer l'accès au traffic grace à un tiers | Moyenne à élevée | Moyen à élevé (accès au service DNS) | Sensibiliser le personnel au caractère confidentiel et sécurisé du traffic DNS |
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



