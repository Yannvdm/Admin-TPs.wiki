Noms des auteurs : Brico Nathan, Devis Xavier, Vandermeulen Yann Date de réalisation : 20/02/2025


## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

`Lors ce que l'on exécute cette commande, docker va d'abord essayer de trouver l'image hello-world localement, sinon il va commencer le téléchargement. Après avoir téléchargé l'image, docker lance directement le conteneur sur base de cette image. Un message confirmant que docker est bien installé apparait.`

### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? `fc6b00ebc2b6`
2. Quel est son nom ? `vigourous-elion`
3. Quel est son état ? `Exited`
4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?  `hello-world`
5. Quelle commande le container a-t-il exécuté? `/hello`
6. Si vous avez installé Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? `oui`

![image](https://github.com/user-attachments/assets/2038418a-37d1-45a8-8c43-41ea59eda096)

### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? 

`REPOSITORY qui est le nom de dépôt de l'image`

`TAG qui est la version de l'image`

`IMAGE ID l'identifiant unique de l'image`

`CREATED la date de création de l'image`

`SIZE la taille de l'image sur l'espace de stockage`

On peut voir l'image `hello-world` qui a été téléchargée avant

![image](https://github.com/user-attachments/assets/9769eb51-cd0b-4f17-bf25-732e995b904e)

2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.

L'interface de Docker Desktop permet de plus intuitivement supprimer et visualiser les images et présente les informations d'une manière plus user friendly.

3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! 

La commande pour supprimer une image est `docker image rm <nom de l'image>`

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 

* L'option i sert à garder le stdin du containeur ouvert pour pouvoir intéragir avec`

* L'option t permet d'avoir un terminal pour éxécuter des commandes dans le terminal`

2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? `bash`
3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 

![image](https://github.com/user-attachments/assets/4a707107-b4b4-4e8b-b656-bf003e20d4dc)

4. Avec quel utilisateur êtes-vous loggé? 

loggé en tant que root :

![image](https://github.com/user-attachments/assets/6dbe81d3-155e-44f1-9b5e-98cebd0232d4)


5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 

Oui il a accès à internet le ping vers google.com fonctionne

![image](https://github.com/user-attachments/assets/a66a8762-9d30-455f-afad-9c0beeb27bd7)


Son résolveur est `192.168.163.2`

![image](https://github.com/user-attachments/assets/8fd0c271-30b1-48d9-9203-368801929fde)


### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 

* En faisant la commande `docker inspect <id du container> | grep -i "IPAddress"` on retrouve l'adresse IP 172.17.0.2

2.  Votre container a-t'il des **ports** ouverts?  

En faisant la commande `docker inspect <id du container> | grep -i "ports"` il nous retourne une liste vide, donc aucun port n'est ouvert 

![image](https://github.com/user-attachments/assets/a1c88852-16cd-46d2-b05d-d1d32dd9c2e0)


### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 

* En refaisant la commande pour afficher les ports, on voit maintenant que le port 80 s'est ouvert et est lié au port 80 de la machine hote pour avoir accès à la page web nginx

![image](https://github.com/user-attachments/assets/452b0b8c-dc96-4e00-bc38-458968e722c2)


## 3. Construire des images

### 3.1. Figer un container 


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache

* On télécharge l'image httpd pour le serveur apache et on lance le container sur le port 80 :

![image](https://github.com/user-attachments/assets/5e7339c6-9955-4a06-8e22-a9d67a95ee9e)

* Dans le fichier httpd.conf on vient rajouter un virtualhost 8080

![image](https://github.com/user-attachments/assets/92fe2362-e38a-4357-addc-8ae3353b2252)

* Si l'on se connecte sur le port 8080 du localhost, on voit la page modifiée apparaitre au lieu de la page nginx de base

![image](https://github.com/user-attachments/assets/c842ad46-73eb-47c9-8199-c4b030984e00)


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 

* On map le port 53 DNS au port 1053 de la machine hote, comme le port 53 est déjà utilisé pour la résolution par linux, avec la commande :
`docker run -d --name bind9 -p1053:53/udp -p1053:53/tcp internetsystemsconsortim/bind9'

2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

* On peur voir la trace DNS avec l'adresse ip du docker `172.17.0.2` pinger vers `8.8.8.8` qui est openai

![image](https://github.com/user-attachments/assets/f05d4265-374e-48a5-9afc-869249a6e7c5)


### 4.3. Container avec script Python