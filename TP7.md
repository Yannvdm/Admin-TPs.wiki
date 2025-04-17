# TP7 : Sécurisation du service mail

Noms des auteurs : Brico Nathan, Devis Xavier, Vandermeulen Yann
Date de réalisation : 17/04/2025

# Introduction

# Environnement de travail et organisation

Documentez brièvement la répartition de vos services sur les différents VPS, et notamment le service mail.  
 
Tout sur le même et backup sur un autre.

# 1.  Mise en place du service mail

- Documentez brièvement les étapes principales de la configuration, afin de pouvoir la reproduire en cas de problème.

  Modifier le fichier de zone pour rajouter le serveur mail mx : 
```
shared@vps-572d14ef:~/TP4/config_file$ cat m1-8.zone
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

blog    IN      CNAME   www

mail    IN      A       54.36.182.145
```

  Confection du docker mailserver : 
  
  Importer le docker-compose et le fichier env pour le docker mail server : 
  
```
DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master" 
wget "${DMS_GITHUB_URL}/compose.yaml" 
wget "${DMS_GITHUB_URL}/mailserver.env"
```
  Modifier le fichier docker-compose.yml pour notre vps, ajout de volume pour certificats et du hostname : 
```
  services:
  mailserver:
    image: ghcr.io/docker-mailserver/docker-mailserver:latest
    container_name: mailserver
    # Provide the FQDN of your mail server here (Your DNS MX record should point to this value)
    hostname: mail.m1-8.ephec-ti.be
    env_file: mailserver.env
    # More information about the mail-server ports:
    # https://docker-mailserver.github.io/docker-mailserver/latest/config/security/understanding-the-ports/
    ports:
      - "25:25"    # SMTP  (explicit TLS => STARTTLS, Authentication is DISABLED => use port 465/587 instead)
      - "143:143"  # IMAP4 (explicit TLS => STARTTLS)
      - "465:465"  # ESMTP (implicit TLS)
      - "587:587"  # ESMTP (explicit TLS => STARTTLS)
      - "993:993"  # IMAP4 (implicit TLS)
    volumes:
      - ./docker-data/dms/mail-data/:/var/mail/
      - ./docker-data/dms/mail-state/:/var/mail-state/
      - ./docker-data/dms/mail-logs/:/var/log/mail/
      - ./docker-data/dms/config/:/tmp/docker-mailserver/
      - /etc/localtime:/etc/localtime:ro
      - ../certificate/letsencrypt:/etc/letsencrypt

    restart: always
    stop_grace_period: 1m
    # Uncomment if using `ENABLE_FAIL2BAN=1`:
    # cap_add:
    #   - NET_ADMIN
    healthcheck:
      test: "ss --listening --tcp | grep -P 'LISTEN.+:smtp' || exit 1"
      timeout: 3s
      retries: 0
```

  Modifier dans le fichier mailserver.env : 
```
# Please read [the SSL page in the documentation](https://docker-mailserver.github.io/docker-mailserver/latest/config/security/ssl) for more information.
#
# empty => SSL disabled
# letsencrypt => Enables Let's Encrypt certificates
# custom => Enables custom certificates
# manual => Let's you manually specify locations of your SSL certificates for non-standard cases
# self-signed => Enables self-signed certificates
SSL_TYPE=letsencrypt
```

  Démarrage du container avec `docker-compose up -d` et ajout des utilisateurs mail : 

  docker exec -ti mailserver setup email add user@example.com

- Indiquez les tests effectués pour vérifier le bon fonctionnement du service mail, sous forme d'une procédure de validation. 
- Montrez le résultat de cette première évaluation du service mail avec MXToolbox. 
![image](https://github.com/user-attachments/assets/c950b9e2-7ffc-4f42-90b0-a58e927c345d)
![image](https://github.com/user-attachments/assets/414ff566-f705-40d1-8e47-c3d842eb0c1a)
![image](https://github.com/user-attachments/assets/bce6df2d-ddbe-4ca5-a0a7-75a1fef7beae)


### Réponses aux questions

1. Comment sont gérés les utilisateurs?  Via les utilisateurs Unix, un fichier, une DB?

  C'est un fichier où tous les utilisateurs vont etres stockés

2. Quel est le format de mailbox utilisé?
  
  Nous utilisons Maildir


# 2. Sécurisation du service mail


## 2.1. Analyse du chiffrement TLS

### Réponses aux questions

- Indiquez et analyser les ports ouverts pour le chiffrement du mail
- Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  
	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?
	- Même question pour la réception.  

### Bonus
Documentez les éventuels bonus mis en place.  

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

Documentez et commentez le résultat MXToolbox de cette étape.  
### 2.2.2. SPF

- Documentez et commentez le résultat MXToolbox de cette étape.  
- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.  

### 2.2.3. DKIM

- Documentez brièvement les étapes de mise en place du DKIM. 
- Validez cette configuration en montrant un en-tête de mail
- Montrez et commentez le résultat de l'analyse DKIM Validator. 

### 2.2.4. DMARC


- Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu.  
- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  

## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.  
- Validez son fonctionnement via la réception d'un email valide
- Validez son fonctionnement via la réception d'un email suspect

# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.