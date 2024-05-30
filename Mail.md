# DNS (fichier de zone)
![image](https://github.com/Ditch04/Admin_II/assets/156319237/71c4b5b4-9604-4906-b60c-fb09f2fdd705)

# Le groupe est en mesure d'envoyer depuis une adresse de son sous domaine vers une autre adresse de son sous domaine
![image](https://github.com/Ditch04/Admin_II/assets/156319237/74a83196-f16b-4f1d-b451-bfe95dd960ea)

Vu depuis l'addresse `joe@l1-8.ephec-ti.be`

![image](https://github.com/Ditch04/Admin_II/assets/156319237/d6bd0929-99e9-4628-a7de-910b7bd0d15b)

Vu depuis l'addresse `dor@l1-8.ephec-ti.be`

L'adresse "joe@l1-8.ephec-ti.be" a envoyé un mail a l'adresse "dor@l1-8.ephec-ti.be"

# Le groupe est en mesure d'envoyer et de recevoir un mail avec n'importe quelle adresse mail extérieure
![image](https://github.com/Ditch04/Admin_II/assets/156319237/33374eb7-f67a-404b-94d6-29751a4010a4)

Vu depuis l'addresse `joe@l1-8.ephec-ti.be`

![image](https://github.com/Ditch04/Admin_II/assets/156319237/3ba060e1-463c-4471-bdc4-0e81c38b883e)

Vu depuis l'addresse `HE201996@students.ephec.be`

L'adresse "joe@l1-8.ephec-ti.be" a envoyé un mail a l'adresse "HE201996@students.ephec.be"
# Le Reverse DNS du serveur mail correspond au Forward DNS (record A) du MX du sous-domaine

![image](https://github.com/Ditch04/Admin_II/assets/156319237/87c21171-b135-43a7-b47b-eab2818aaae6)

# Les communications mail sont chiffrées avec TLS et un certificat valide
les sections 'Received' mentionnent l'utilisation de TLS dans les détails de ce mail

![image](https://github.com/Ditch04/Admin_II/assets/156319237/1e3cd6eb-34c7-4156-bae1-e2d607a59c54)

`version=TLS1_2` : Indique que la communication a utilisé TLS version 1.2.

Les en-têtes Received montrent clairement que les communications entre les serveurs de messagerie ont été chiffrées en utilisant TLS. Les versions de TLS et les chiffres utilisés sont également spécifiés

`TLS 1.2` avec le chiffre `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` pour le Screenshot ici.

# SPF est configuré pour le sous-domaine
![image](https://github.com/Ditch04/Admin_II/assets/156319237/70575779-b42c-4d91-b49b-2a1c554be2db)

# Les emails possèdent une signature DKIM validable par n'importe quel client
![image](https://github.com/Ditch04/Admin_II/assets/156319237/28066687-8ffd-49a2-9183-5cafe6f15b76)

# Politique DMARC définie pour le sous-domaine
![image](https://github.com/Ditch04/Admin_II/assets/156319237/d2d04a9d-8594-4306-b4f8-6de13bf59bdf)

# Le service mail passe les checks de MXToolbox et DKIM Validator
![image](https://github.com/Ditch04/Admin_II/assets/156319237/07a7219a-82c7-468d-8193-6b1509543b4c)

![image](https://github.com/Ditch04/Admin_II/assets/156319237/6e9953c5-bfc3-4312-b50e-76e6cd2c2490)

# Prouver que Spam Assassin a bien été activé et analyse correctement les mails entrants
![image](https://github.com/Ditch04/Admin_II/assets/156319237/77b2637c-33d2-472d-9f34-2b8c8068fbf2)
![image](https://github.com/Ditch04/Admin_II/assets/156319237/239f4dc4-4b34-4131-910d-14f3eecc524a)
![image](https://github.com/Ditch04/Admin_II/assets/156319237/50cd5ac8-1240-4596-a73c-a5bf7acc04e9)



https://github.com/Ditch04/Admin_II/assets/156319237/d37aa004-fca5-4fac-aac9-aea2dc22dc89



