# TP2 : Suite de la découverte de Docker

Noms des auteurs : Brico Nathan, Devis Xavier, Vandermeulen Yann Date de réalisation : 13/03/2025

## 1. Les volumes Docker

Documentez les commandes importantes de cette section. 

* Exemple de mount :

![image](https://github.com/user-attachments/assets/bf544331-c62e-4ceb-ad41-59d4d4c7ef2f)

* Exemple de mount, les fichiers sont partagés :

![image](https://github.com/user-attachments/assets/aaaf35f9-faab-4eab-8eef-d4d1ecdae8bd)

* Exemple de volume : 

![image](https://github.com/user-attachments/assets/4479ae7f-b244-4fa6-8353-65ce2ed071a7)

* Inspection du volume :

![image](https://github.com/user-attachments/assets/31f581ed-cf8a-4658-a07e-aeea91ba775a)

Quelles sont les différences entre les deux types de volumes utilisés ici ?  Dans quel cas utiliser l'un plutôt que l'autre? 

Un mount permet d'avoir un espace de stockage partagé entre l'hôte et le containeur, tandis que le volume est complètement indépendant et inaccessible par l'hôte. 

## 2. Les réseaux Docker

Documentez les commandes importantes de cette section. 
### 2.1. Réseau par défaut

1.  Quelles sont les interfaces réseau et adresses IP de chaque container? Vous pouvez trouvez cette information soit depuis l'hôte avec un ```docker inspect```(cfr TP1), soit depuis le container lui-même.  Note dans ce dernier cas : Si la commande ```ip addr```n'est pas disponible, installez le package ```iproute2```. 

* En faisant la commande `docker inspect <l'id du container>` on peut retrouver ses infromations, dont son adresse ip : 

![image](https://github.com/user-attachments/assets/064d0732-cd1d-4f32-a9fd-7093f5029518)

2. Les containers peuvent-ils se joindre via ```ping``` ? 

* Oui

![image](https://github.com/user-attachments/assets/67f05a35-c402-4004-8345-945635a55cd4)

3. Les containers ont-ils accès à Internet ? 

* Oui si nous pingons vers 8.8.8.8 le dns google, nous recevons des réponses

4. Est-ce une bonne idée d'utiliser ce réseau par défaut?  Quels en sont les avantages et les inconvénients ?

* Le réseau de base est pratique et simple mais si l'on veut plus de sécurité, d'optimisations et de liberté en cas de grand nombre de containers, il vaut mieux changer nous même les adresses réseau

### 2.2. Réseaux définis par l'utilisateur 

1. Le nouveau container ajouté sur le réseau ```my-net``` peut-il contacter les deux précédents (liés au réseau bridge par défaut)?  A-t-il accès à Internet?

* Le nouveau container a accès à internet mais ne peux plus contacter les containers sur le réseau bridge pas défaut

![image](https://github.com/user-attachments/assets/39183e06-43d9-4c05-aabe-6af664bcec27)

2. Quels sont les différences entre ce nouveau réseau et le bridge par défaut?  Quels en sont les avantages et inconvénients ? 

* Le nouveau réseau permet d'avoir une résolution DNS qui permet de mettre des noms de domaines pour pinger 

## 3. Docker-compose

1. Qu'avez-vous observé lors de cette première expérience avec Docker Compose ?  Faites un court bilan sur base de screenshots.

* Après avoir fait la commande docker-compose up, on peut voir que les services se lancent et que deux pages sont accessibles sur les localhost aux ports 80 et 81. On peut le constater avec docker ps : 

![image](https://github.com/user-attachments/assets/4dda447a-b8c2-4134-9d5c-74ecca1fbe76)

* Le fichier index.html a été changé pour faire la différence entre les deux sites après avoir installé nano pour modifier la page avec `apt update` et `apt install nano`

![image](https://github.com/user-attachments/assets/0e7de899-083c-4dd6-892f-a8698315b32e)

## 4. Exercices récapitulatifs

### 4.1. Mise en application simple

 Votre infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 

![image](https://github.com/user-attachments/assets/777c0af6-c716-4a16-854d-5378937bb2d1)

* On peut vérifier par exemple avec `docker network ls` si nos réseaux se sont bien créés : 

![image](https://github.com/user-attachments/assets/e81c43fa-b245-464f-8ced-2d45006a6a42)

* Même chose pour les volumes avec `docker volume ls` : 

![image](https://github.com/user-attachments/assets/50c9a859-d52b-4a55-be8f-3a816d4e61f3)


### 4.2. Exemple du cours théorique

1. Dans cette infrastructure, comment les données sont-elles partagées?  Via des Bind Mounts ou des Volumes?  Pourquoi ? 

* Ici nous utilisons des volumes car c'est une db, il ne faut pas l'accéder depuis un hote et est un fichier persistant

2. Quels sont les spécificités de chaque container? 

* Le container db contient la base de données dans un volume, le container web contient une instance nginx qui est reliée au port 3000 de l'hôte et port 80 du container

3. Une fois démarrée, l'infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 

* `docker ps`

![image](https://github.com/user-attachments/assets/2ac0e3c1-c552-42ac-b2f8-9ad57e08f45f)

* `docker volume ls`

![image](https://github.com/user-attachments/assets/23144ac9-5ffc-426b-a2c1-c45d5f9135c5)

* Test sur le port 3000

![image](https://github.com/user-attachments/assets/53f1759d-cce9-46c4-9c7d-a4f13da7d5cf)


### 4.3. Exemple du tutoriel Docker

1. Quelles sont vos observations suite à la réalisation de ce tutoriel ? 

* Qu'il est beaucoup plus facile et pratique de créer un docker compose qui lance tout ce dont on a besoin en une fois

2. Sur quelle base les containers sont-ils lancés ? 

* Sur base d'images créées grâce à des Dockerfile 

3. Qu'avez-vous appris de nouveau ? 

* Quelques détails intéressants 

