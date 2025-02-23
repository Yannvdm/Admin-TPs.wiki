# TP3 : Sécurisation des VPS

Noms des auteurs :  Brico Nathan, Devis Xavier, Vandermeulen Yann
Date de réalisation : 20/02/2025
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [ ] Mettre à jour le système d'exploitation == `sudo apt update && sudo apt upgrade`
- [ ] Modifier le port d'écoute SSH par défaut.  == `nano /etc/ssh/sshd_config`
- [ ] Créer un utilisateur avec des droits restreints == `sudo adduser Monpseudo`
- [ ] Désactiver l'accès SSH de l'utilisateur ```root``` == `nano /etc/ssh/sshd_config` --> PermitRootLogin **no**
- [ ] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

```
sudo apt install ufw

sudo ufw allow <ssh_port>

sudo ufw allow 53 (DNS)

sudo ufw enable

sudo ufw status verbose

```

![image](https://github.com/user-attachments/assets/b2552b89-3aab-4c8c-b203-860ad0bd5ee7)

Utiliser 'netstat -lntu' pour voir les ports actifs

![image](https://github.com/user-attachments/assets/34e7851b-3b3a-4da8-99da-516aaea7b4b6)

- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
```
sudo apt install fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
```

![image](https://github.com/user-attachments/assets/dda5c9fc-f893-4f57-bd8b-ffb282b0fac3)

## 2. Mise en place de l'authentification SSH par clé
Création de la clé :

![image](https://github.com/user-attachments/assets/13f3f6ad-a863-41b5-b9bd-ec4cc84d298c)

Création du fichier de stockage des clés :

![image](https://github.com/user-attachments/assets/1e6cbe0a-5bac-4b14-b412-56eae159cf78)

Copier la clé local `id_rsa.pub` dans `authorized_keys`

Aller désactiver l'utilisation des mots de passe dans `/etc/ssh/sshd_config.d/50-cloud-init.conf`

![image](https://github.com/user-attachments/assets/669805ef-7c32-4410-aa4b-b6292d2faf24)

## 3.  Prise en main du VPS

Installer nginx == `docker pull nginx`

Démarrer le conteneur == docker run -p80:80 --name servtest nginx

Vérifier sur le navigateur si on arrive bien a voir la page nginx

![image](https://github.com/user-attachments/assets/3dfe6b3b-d1fd-40ac-806a-7eb4405d91e0)


