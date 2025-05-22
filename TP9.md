# TP9 :  High Throughput on Woodytoys

Noms des auteurs : Brico Nathan, Devis Xavier, Vandermeulen Yann Date de réalisation : 21/05/2025


# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web 

- Expliquez sur votre Wiki pourquoi l'utilisation de la directive `build`ne convient pas dans le contexte Docker Swarm. 
  * Car en Swarm, il n'est pas possible de build les images localement comme elles ne sont pas présentes sur tous les vps, il faut donc les télécharger directement depuis dockerhub

- Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.

![image](https://github.com/user-attachments/assets/48758c40-5293-46da-ad5c-97f9e0c5c938)


## Extérieur
- Utilisateur: La personne qui accède au site web depuis l'extérieure
## VPS
### Nginx
- C'est le serveur web qui s'occupe du front-end et de la liaison entre le front et le back
### Static frontend 
- Ce sont les fichiers html, css, ...
### API 
- La liaison entre le back-end et la base de donnée avec Flask
### Base de donnée
- La base de donnée qui contient les données sur les produits

<img src="../img/woody_base.png" width="700" />
<figcaption><small>Stack Woodytoys</small></figcaption>



## Déploiement sur Swarm

- Documentez l'adaptation du service afin de le faire tourner sur Swarm.

   * Nous avons d'abord remplacé dans le `build_push.sh` l'utilisateur par notre compte qui est logé avec docker hub sur le vps

![image](https://github.com/user-attachments/assets/a57d89bc-3fae-417d-b1bf-8187a2015a33)

   * Nous avons ensuite changé tous les `.build` par des `image` pour pouvoir importer les images uploadées sur dockerHub

- Documentez vos observation et analyses des limitations, en détaillant les performances chiffrées observées. 

   * 1 seul vps

![image](https://github.com/user-attachments/assets/cb04c468-910f-41fc-94e9-a3e460ac79a2)

   * 3 vps

![image](https://github.com/user-attachments/assets/fb94b81c-1186-4e1b-8685-bf65688f1477)

   
#### Questions 
>1. Est-ce que l'augmentation du nombre de replicas résout les problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification.  Pour chacune des trois limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité). 

   * Nous pouvons voir qu'il n'y a aucune différence selon le nombre de serveurs qui sont utilisés car le chargement de la page est limité artificiellement dans le code

>2. Est-ce qu'il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: `healthchecks`(pour l'api) et `placement constraint` (pour la database))

   * Oui, Des healthcheck, implémenté des vérifications routières de l'API que seules les API qui tournent peuvent recevoir du trafic. Ceci permet aux différents conteneurs de se ralentir en cas de problème.

# 2. Mise en place d'une cache

- Documentez la mise en place du service Redis
   * On rajoute un service redis dans le docker compose : 

![image](https://github.com/user-attachments/assets/a7e8c69c-27ad-47d0-8fb0-738188afabe1)

   * Code pour la mise en cache pour api/products/last

![image](https://github.com/user-attachments/assets/a5b9bde2-707f-4652-ac7d-8248d7da4e92)

- Documentez les mesures de performances obtenues après cette modification. 

![image](https://github.com/user-attachments/assets/42e3b356-01de-4882-9be1-2adddc71f295)

On peut voir que lors du premier test la, réponse a mis 15 secondes à arriver, mais après mise en cache la réponse est presque instantanée

- Analysez ces mesures : Est-ce que cette cache améliore les performances ? de combien ?

   * La cache améliore beaucoup les performances, elle permet d'avoir environ 800 fois la performance que sans le cache

# 3. CDN

   *Nous n'avons pas fait cette partie après l'annonce de Mme VDS

- Documentez la mise en oeuvre du CDN dans le service Web
- Documentez les mesures de performances obtenues après cette modification. 
- Analysez les résultats obtenus.  
# 4. Database

Citer et expliquer sur votre Wiki une solution pour améliorer les performances au niveau d'une DB? (une brève description et la présentation de l'un ou l'autre avantage, inconvenient, particularité, ... sont suffisants)


Par exemple celle ci:
<img src="../img/woody_cqrs.png" width="700" />