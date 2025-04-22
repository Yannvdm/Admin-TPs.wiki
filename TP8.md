# TP8 :  Docker Swarm & High availability

Noms des auteurs : Brico Nathan, Devis Xavier, Vandermeulen Yann Date de réalisation : 22/04/2025

# 1.  Publier une image Docker sur dockerHub

Documentez brièvement l'image que vous avez conçue et publiée sur le Docker Hub, ainsi que les vérifications effectuées pour valider son fonctionnement.

 - A partir d'une image nginx de base, copier coller la page html dans le container, Dockerfile : 
```
FROM nginx:1.25.4
COPY ./index.html /usr/share/nginx/html/
```
 - Création de l'image : 

![image](https://github.com/user-attachments/assets/c2d9ee0b-d747-4700-902c-b090136ea459)

 - Lancement du container test et résultat : 

![image](https://github.com/user-attachments/assets/69615a0a-b3ac-4c25-afe5-764542bcd871)
![image](https://github.com/user-attachments/assets/fd7bb700-8653-4396-bad2-f7fe6398b883)

 - Upload de l'image sur docker hub après avoir fait le login : 

![image](https://github.com/user-attachments/assets/88392f7a-9cb4-4932-8db7-d76c53fb25dd)

 - Test de download l'image en ligne : 

![image](https://github.com/user-attachments/assets/c8fcea60-ec2e-4e19-9e05-3c14906ebfcc)



# 2. Mise en place de votre Swarm

Documentez ce que vous avez mis en place pour obtenir votre Swarm.  En particulier, faites, pour chaque configuration testée, un schéma qui représente votre service avec les différents noeuds du swarm, leurs rôles respectifs et les containers qu'ils font tourner.  Notez, après chaque manipulation, vos observations et les conclusions que vous en tirez. 

 - Faire un `docker swarm init` sur le vpsshrared principale, et ajouter les deux autres vps en workers grace au token, vérifier si ils ont été ajoutés : 

![image](https://github.com/user-attachments/assets/a4514f7b-a53d-4c01-9830-d7c3cb3837a5)

 - Créer le service demandé sur d'abord deux vps : 

![image](https://github.com/user-attachments/assets/df8d7277-13e7-49aa-9c7d-5848e3ff5c2e)

 - Augmenter le scale pour passer à trois vps : 

![image](https://github.com/user-attachments/assets/fd0b2b20-a772-454b-8b20-9d523b892768)

 - Test de la fonctionnalité d'update service : 

![image](https://github.com/user-attachments/assets/210dc1e0-a949-4c07-b800-979298ed5043)

 - Tests pour voir si les vps worker affichent bien la page : 

![image](https://github.com/user-attachments/assets/122a4ee0-be25-43ad-b6a0-5740cddfd624)
![image](https://github.com/user-attachments/assets/5677323a-cc27-4226-80a4-21df2b0929db)


## Réponses aux questions

### - Comment changer le type d'un node? 
 - Avec `docker node update --role manager|worker <NODE-ID>`

### - Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ? 
 - `ls, inspect, update, promote, demote, rm`

### - Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?
 - Sur le vps principale où l'on init le swarm, vu avec `docker service ps webswarm`

### - Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ? 
 - Le port 8080, sur tous les vps participants au swarm

### - Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?
 - Le service aurait été déployé sur un vps disponible, et si il n'y a que un replica, le service est indisponible 

# 3. DNS Round robin

Mise en place des RR A pour la redondance dans le fichier de zone dns : 
```
$ORIGIN m1-8.ephec-ti.be.
$TTL 86400
@       IN      SOA     dns.m1-8.ephec-ti.be.   hostmaster.m1-8.ephec-ti.be. (
                        2025041208 ; serial
                        21600      ; refresh after 6 hours
                        3600       ; retry after 1 hour
                        604800     ; expire after 1 week
                        86400 )    ; minimum TTL of 1 day

        IN      NS      dns.m1-8.ephec-ti.be.

        IN      A       54.36.182.145

        IN      MX      10      mail.m1-8.ephec-ti.be.

dns     IN      A       54.36.182.145

www     IN      A       54.36.182.145

web     IN      A       54.36.182.145

web     IN      A       54.36.182.183

web     IN      A       54.36.180.224

blog    IN      CNAME   www

mail    IN      A       54.36.182.145

mail._domainkey IN      TXT     ( "v=DKIM1; h=sha256; k=rsa; "
          "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAy3VGa8sSfRgYU5OMum6C9OqIAwd1j1+TLE34kU+LKal7ijIlj0RsLqj/G2IzWvyfuUcrXD3DAxP7iH8yuqEItJVtfbOKO1NHHjWE13xcX7l1yoG2PtFDP0HHvDE51ietBfi+qK1aFa3BV4P6wEQ6P5Qrvt/EruQoIlnYVbaflbzOyeQDlmRP7sic90uhu2PyjiaySMNiiS/Jdo"
          "PPqeHeKyw60yc6zBbOiGb9zKL/S02Wigzb2wXZIQgdvZoEhg5VgxFAlxRWzO7z3i2S8/rk3UCwfeiczVDCrMBp7L+JnQ6T1pG9BS1q/Mn/P2D759MoN1AkWk+zFC9lal0rtqLkbQIDAQAB" )  ; ----- DKIM key mail for mail.m1-8.ephec-ti.be

; Enregistrement SPF
@       IN      TXT     "v=spf1 ip4:54.36.182.145 include:mx.ovh.com ~all"

; Enregistrement DMARC
_dmarc IN TXT "v=DMARC1; p=quarantine; rua=mailto:dmarc@m1-8.ephec-ti.be"
```

 - Avec dig, nous obtenons trois réponses des trois vps pour le domaine : 

![image](https://github.com/user-attachments/assets/f8d30ccc-ac78-4e32-b003-58e5c085e20f)

 - Test dans le navigateur avec le nom de domaine et le port 8080 : 

![image](https://github.com/user-attachments/assets/addc3d01-18e5-4fe9-a062-c06596e3def7)



# 4. Pour aller plus loin

Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys

