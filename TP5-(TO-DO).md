# TP5 : Configuration du service web public

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 

# 1. Configuration de base d'un serveur web

Documentez la première version de votre configuration Web avec : 
- la configuration de base pour le premier site

  Configuration pour le premier site www : 

![image](https://github.com/user-attachments/assets/8957d21d-3b88-4c46-b4c2-dda3617ccd95)

- le Virtual Hosting

  Configuration du VirtualHosting pour héberger blog.m1-8.ephec-ti.be

![image](https://github.com/user-attachments/assets/d59bb7c4-1ef5-4c56-9fff-c4fb9ad6f8f4)

  Modification dans le fichier de zone pour rediriger vers blog : 

![image](https://github.com/user-attachments/assets/b436b17a-b6e6-4cd4-a477-f99fff316d4c)

Vérification du fonctionnement du site blog : 

![image](https://github.com/user-attachments/assets/aaf23607-c10f-4e8d-905d-3c9453883fc0)

- la configuration des logs. 

  Ajout dans la configuration nginx des logs : 

![image](https://github.com/user-attachments/assets/51ed47c7-1e53-4da0-b8a1-6faf3f042f56)

  Retour des logs avec la commande `docker logs -f nginx-container`

![image](https://github.com/user-attachments/assets/4f8b7f8c-0ce9-43e4-bd7b-5187224a34b3)


# 2. Site web dynamique

  ### Mise en place de la base de données MariaDB

  Création du container Mariadb avec la commande `docker run --name mariadbtest -e MYSQL_ROOT_PASSWORD=mypass --rm -d mariadb` : 

![image](https://github.com/user-attachments/assets/38270dde-f9cb-4fbd-9564-eea4e6f795a4)

  Accéder au container et récupérer l'adresse IP : 

![image](https://github.com/user-attachments/assets/c5b9eabe-da2a-487c-850c-b91cc138464b)

  Exécuter la commande pour lancer mySQL avec la commande `mysql -h 172.17.0.2 -u root -p`

![image](https://github.com/user-attachments/assets/74098fa4-27aa-4eb4-8064-49c2c75fbaca)

  Créer le fichier woodytoys.sql et l'exécuter

![image](https://github.com/user-attachments/assets/6bcb4680-2d36-42b3-817c-4ba1373253b2)

![image](https://github.com/user-attachments/assets/ae0dd2db-8bda-4ee7-be69-9d793bd47789)

  Vérifer si les données ont bien été insérées : 

![image](https://github.com/user-attachments/assets/e148c49b-6c73-4edc-bed3-b74ae5bc5051)

### Script PHP


- Documentez la mise en oeuvre de votre site web dynamique.
- Rédigez une procédure de validation et les scenarii qu'elle comporte.  
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  




