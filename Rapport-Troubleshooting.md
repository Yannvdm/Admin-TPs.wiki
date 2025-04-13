# Bug Report
## Description du bug:

OpenDKIM ignore les wildcards dans le fichier SigningTable:

`*@m1-8.ephec-ti.be    mail._domainkey.m1-8.ephec-ti.be`

OpenDKIM ne parvient pas à faire correspondre l'expéditeur et ne signe pas les e-mails envoyés depuis des adresses appartenant à notre domaine, exemple avec `user1@m1-8.ephec-ti.be`

### Résultat attendu:

Normalement, en vérifiant sur le site DKIM Validator, on devrait avoir la trace d'une signature DKIM lors de l'envoi d'un mail: 

![image](https://cdn.discordapp.com/attachments/1294243283291344999/1361035443436654662/image.png?ex=67fd4a88&is=67fbf908&hm=c8bf8c95c6eb56c92c681b56521d0230e1c5061e62ee0322de423613e1ec31fa&)
### Résultat obtenu:

Mais après l'envoie du mail nous obtenons ceci:

![image](https://media.discordapp.net/attachments/1328791564293509234/1360629807393673486/image.png?ex=67fd2241&is=67fbd0c1&hm=a4fc6bf28b6971b308aeaa2a3e0226ed25467f40596c422c1353965b512be628&=&format=webp&quality=lossless)
![image](https://cdn.discordapp.com/attachments/1328791564293509234/1360627473263493170/image.png?ex=67fd2014&is=67fbce94&hm=2336b5bab02555987c756ce85050f62bff54309f9049f3ef7329df6d7129e106&)

on voit bien que le site MXToolbox trouve notre cle DKIM mais elle n'est pas liée au mail sur DKIMValidator.
Pourquoi?


## Début d'analyse du problème

### le problème ne semble pas venir directement de la génération des clés, puisque celle-ci sont accédées par MXToolbox.
le problème semble donc venir du lien entre le mail et la clé. comme on peut le constater ci-dessous

```
root@mail:/etc/opendkim# tail -f /var/log/mail.log | grep opendkim
2025-04-13T17:26:37.798394+00:00 mail opendkim[3680]: OpenDKIM Filter v2.11.0 terminating with status 0, errno = 0
2025-04-13T17:26:37.891722+00:00 mail opendkim[4121]: OpenDKIM Filter v2.11.0 starting (args: -f)
2025-04-13T17:27:00.188325+00:00 mail opendkim[4121]: 1F31D6B2B8: no signing table match for 'user1@m1-8.ephec-ti.be'
2025-04-13T17:27:00.197232+00:00 mail opendkim[4121]: 1F31D6B2B8: no signature data
```

## Description du système

## Configuration du système

- **Système hôte / Base Docker** : Utilisation de l'image `docker-mailserver` basée sur Debian  
- **Outils pour la gestion de DKIM** : MXToolbox, DKIM Validator, OpenDKIM version 2.11.0  
- **Emplacement des clés DKIM** : Le volume est monté dans le répertoire `./config/opendkim/` sur le VPS  
- **Éditeurs employés** : nano et cat

## Les étapes pour reproduire le bug

1. Déployer une instance OpenDKIM (2.11.0 dans notre cas)

2. Générer les clés DKIM :

```bash
opendkim-genkey -s mail -d m1-8.ephec-ti.be
mv mail.private mail.m1-8.ephec-ti.be.private
```

3. Placer les fichiers dans `/etc/opendkim/keys/` et configurer :

### `/etc/opendkim/KeyTable`

```
mail._domainkey.m1-8.ephec-ti.be m1-8.ephec-ti.be:mail:/etc/opendkim/keys/mail.m1-8.ephec-ti.be.private
```

### `/etc/opendkim/SigningTable`

```
*@m1-8.ephec-ti.be    mail._domainkey.m1-8.ephec-ti.be
```

4. Définir les bons droits :

```bash
chown opendkim:opendkim /etc/opendkim/keys/mail.m1-8.ephec-ti.be.private
chmod 600 /etc/opendkim/keys/mail.m1-8.ephec-ti.be.private
```

5. Redémarrer OpenDKIM :

```bash
supervisorctl restart opendkim
```

6. Envoyer un e-mail depuis `user1@m1-8.ephec-ti.be`

## Résultat:

Dans `/var/log/mail.log` :

```
opendkim[xxxx]: no signing table match for 'user1@m1-8.ephec-ti.be'
opendkim[xxxx]: no signature data
```

Aucune signature DKIM n'est appliquée.
