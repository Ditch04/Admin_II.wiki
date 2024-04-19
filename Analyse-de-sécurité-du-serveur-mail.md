# Identifier le bien à protéger. 

Le serveur mail est hébergé sur un VPS. Le serveur mail est exécuté dans un conteneur docker lancé sur ce VPS. L’image utilisée pour le serveur mail est « docker-mail-server » qui est une messagerie simple et complète et déjà prête d’utilisation. Ce serveur n’utilise que des fichiers de configuration, donc pas de base de données.

# Lister les vulnérabilités et menaces pesant sur ce biens. 

# Evaluer les risques.
 
N° | Menace | Probabilité | Impacte | Estimation du risque | Contre-Mesure 
--| ------ | ----------- | ------- | -------------------- | ------------
1| Spam | Elevé | Fort | Elevé | Filtre anti-spam pour les mail 
2| Disponibilité du service mail | Moyen | Fort | Elevé | légitimé son domaine et empecher les attaque de déni de service qui peuvent mettre down le service mail.
3| Intégrité des données | Moyen | Fort | Elevé | Chiffrement des échanges mail
4| Confidentialité | Moyen | Moyen | Moyen | Chiffrement des échanges mail et accessiblilité de la boite mail. 




# Choisir et mettre en oeuvre des contre-mesures pour contrer les risques. 

# Prévoir les risques résiduels et organiser la réaction en cas d’incident. 

# Evaluer et maintenir les contre-mesures
