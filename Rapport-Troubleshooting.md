# Bug Report
## Description du bug:

OpenDKIM ignore les wildcards dans le fichier SigningTable:

`*@m1-8.ephec-ti.be    mail._domainkey.m1-8.ephec-ti.be`

OpenDKIM ne parvient pas à faire correspondre l'expéditeur et ne signe pas les e-mails envoyés depuis des adresses appartenant à notre domaine, exemple avec `user1@m1-8.ephec-ti.be`

### Résultat attendu:

Normalement, en vérifiant sur le site DKIM Validator, on devrait avoir la trace d'une signature DKIM lors de l'envoi d'un mail: 

![image](https://github.com/Yannvdm/Admin-TPs/blob/main/img/image.png)
### Résultat obtenu:

Mais après l'envoie du mail nous obtenons ceci:

![image](https://github.com/Yannvdm/Admin-TPs/blob/main/img/dkimmxtoolbox.png)
![image](https://github.com/Yannvdm/Admin-TPs/blob/main/img/bad%20result.png)

on voit bien que le site MXToolbox trouve notre cle DKIM mais elle n'est pas liée au mail sur DKIMValidator.
Pourquoi?

voici ce que l'on vois dans les logs:

![image](https://github.com/Yannvdm/Admin-TPs/blob/main/img/consoledkim.png)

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


# 2. Analyse du problème

Dans cette section, vous listez systématiquement tous les symptômes collectés.  Pour chaque étape, vous donnez, brièvement mais précisément : 
- la commande ou l'outil utilisé, et dans quel contexte (machine source et machine cible notamment)
- le résultat obtenu  (screenshot)
- la conclusion que vous tirez de cette étape d'analyse

## Exemple de premier symptôme
- Commande : depuis un poste client sur Internet, effectuer un ```ping www.lx-y.ephec-ti.be```. 
- Résultat obtenu : 100% de perte, request timeout
- Conclusions : 
	- Le ping a pu partir vers une adresse IP => La résolution DNS a renvoyé une adresse
	- Le ping n'est pas revenu => l'hôte est down ou les messages ICMP sont filtrés.  
## Second symptome
- Commande : ....
- Résultat obtenu : ... 
- Conclusions : .... 

# 3. Explication du problème 
Détaillez ici ce qui posait problème  : 
- Le bug en lui-même : ligne de config erronnée, opération non effectuée, ... 
	- Ex : le serveur DNS n'a pas été redémarré après modification du fichier de zone
- L'explication : pourquoi cette erreur a mené aux symptômes observés.  
	- Ex : Tant que les configurations ne sont pas rechargées par ex. par un redémarrage, le serveur continue sur la version du fichier de zone qu'il a en mémoire, sans tenir compte des changements effectués sur le disque.  

# 4. Correction du bug
Donner les étapes pour corriger le bug. 

# 5. Validation

## Procédure
Documentez les étapes d' procédure de validation pour s'assurer que le bug est bien solutionné.  
1.  Commande 1 - résultat attendu
2. Commande 2 - résultat attendu
3. ... 

## Vérification
- Appliquez votre procédure et prouvez, en copiant ou en montrant un screenshot du résultat de chaque commande, que votre problème est résolu.  