# TP5 : Configuration du service web public

Noms des auteurs : Brico Nathan, Devis Xavier, Vandermeulen Yann
Date de réalisation : 22/03/2025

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


# Mise en œuvre du site web dynamique

## Création du fichier PHP pour interroger la base de données

Dans `/var/www/html/products.php`

## 📌 Procédure de validation et scénarios

### 1️⃣ Vérification des conteneurs
![image](https://github.com/user-attachments/assets/53f57a91-3ca8-498e-a132-c098a4108abe)
Exécuter `docker ps` et s'assurer que **MariaDB, PHP, et Nginx** tournent.

### 2️⃣ Connexion à la base de données
Accéder à MariaDB avec :
```bash
docker exec -it mariadb mariadb -u root -p
```
Vérifier que la base de données et les tables existent.

### 3️⃣ Accès au site web
Ouvrir `http://www.m1-8.ephec-ti.be/products.php` et vérifier que la liste des produits s'affiche sans erreur.

### 4️⃣ Vérification des logs
Consulter les logs pour détecter d'éventuelles erreurs :
```bash
docker logs nginx
docker logs php
docker logs mariadb
```

### 5️⃣ Test du redémarrage
Redémarrer les services avec :
```bash
docker-compose down && docker-compose up -d
```
Vérifier que tout fonctionne toujours après le redémarrage.

---

## 📌 Déploiement Docker Compose
![image](https://github.com/user-attachments/assets/8cdba730-5e15-4be7-af7f-85bef34ee5d7)

Le fichier `docker-compose.yml` définit un déploiement multi-conteneurs avec trois services :

- **Nginx (web)**
- **PHP (php)**
- **MariaDB (mariadb)**

Il utilise aussi deux réseaux Docker :
- **dmz** pour les communications entre Nginx et PHP.
- **db_net** pour les communications entre PHP et MariaDB.

### 📌 Explication des services

#### 1️⃣ Service Web (Nginx)
- Construit à partir d'une image personnalisée (`build: nginx`).
- Conteneur nommé `web`.
- Expose les ports **80 (HTTP)** et **443 (HTTPS)**.
- Monte des volumes :
  - `nginx.conf` → Configuration du serveur.
  - `/var/www/html` → Fichiers du site.
  - `letsencrypt` → Certificats SSL.
- Redémarrage automatique (`restart: unless-stopped`).
- Se connecte au réseau `dmz`.

#### 2️⃣ Service PHP
- Construit à partir d'une image personnalisée (`build: php`).
- Conteneur nommé `php`.
- Charge un fichier d’environnement (`env_file: db.env`).
- Monte un volume contenant le code source (`/var/www/html`).
- Se connecte aux réseaux `dmz` et `db_net` (il doit communiquer avec Nginx et MariaDB).
- Redémarrage automatique (`restart: unless-stopped`).

#### 3️⃣ Service MariaDB (Base de données)
- Utilise l’image officielle `mariadb:11.1`.
- Conteneur nommé `mariadb`.
- Charge un fichier d’environnement (`env_file: ./db/root.env`).
- Monte plusieurs volumes :
  - `./sql/` → Scripts SQL pour initialiser la base.
  - `mariadb_data` → Stockage persistant des données (`/var/lib/mysql`).
  - `my-resolve.cnf` → Configuration personnalisée de MySQL.
- Se connecte au réseau `db_net` (sécurise l'accès uniquement aux services nécessaires).
- Redémarrage automatique (`restart: unless-stopped`).

### 📌 Gestion des Volumes
- **mariadb_data** → Volume persistant pour stocker la base de données (même après un redémarrage des conteneurs).




