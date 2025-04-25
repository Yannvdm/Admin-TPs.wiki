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

## Premier symptome 
— Configuration initiale DKIM

Commande : Consultation du fichier /etc/opendkim/SigningTable dans le docker mailserver

Contexte : Machine mail (Docker) — tentative d’utiliser une wildcard

Résultat obtenu : Contenu initial :

![image](https://github.com/user-attachments/assets/6186acbe-15e2-43c1-88f7-802d3fea7053)

On voit ces erreurs dans les logs : 

![image](https://github.com/user-attachments/assets/0f66b86b-e3c8-4752-8fab-8737219838e0)

Conclusion : OpenDKIM ne reconnaît pas la wildcard *@domaine dans SigningTable ; il ne trouve donc pas la clé correspondante, ce qui empêche la signature DKIM 
  
## Second symptome
Commande : Remplacement de la ligne wildcard par :

![image](https://github.com/user-attachments/assets/c33fb124-9cda-4538-8774-53b67f68810b)

- Résultat obtenu : Toujours la même erreur

![image](https://github.com/user-attachments/assets/ddb5662b-be6e-44a2-9cd8-763c26ba8e34)

On vérifie le fichier /etc/opendkim/KeyTable : 

![image](https://github.com/user-attachments/assets/2e1ba669-8b9f-4110-a4e5-95e7b2a544f1)

- Conclusions : Malgré une entrée explicite correcte, OpenDKIM continue à signaler que la clé n’est pas trouvée. Cela veut potentiellement dire qu'il y a un dysfonctionnement ou un bug dans la résolution SigningTable → KeyTable.

# 3. Explication du problème 
Détaillez ici ce qui posait problème  : 
- Le bug en lui-même : ligne de config erronnée, opération non effectuée, ... 
	- Ex : le serveur DNS n'a pas été redémarré après modification du fichier de zone
- L'explication : pourquoi cette erreur a mené aux symptômes observés.  
	- Ex : Tant que les configurations ne sont pas rechargées par ex. par un redémarrage, le serveur continue sur la version du fichier de zone qu'il a en mémoire, sans tenir compte des changements effectués sur le disque.  

# 4. Correction du bug

## Étapes de correction du bug OpenDKIM avec `*@domaine` dans SigningTable


## Contexte du bug

- En utilisant une entrée `*@m1-8.ephec-ti.be` dans `/etc/opendkim/SigningTable`, les mails ne sont **pas signés**.
- OpenDKIM retourne dans les logs :
  ```
  no signing table match for 'user1@m1-8.ephec-ti.be'
  no signature data
  ```

---

## Étapes de correction

### 1. Entrer dans le conteneur mail

```bash
docker exec -it mail bash
```

---

### 2. Éditer le fichier `/etc/opendkim/SigningTable`

Remplacer ou supprimer toute ancienne ligne, puis ajouter **les adresses une par une** :

```txt
user1@m1-8.ephec-ti.be    mail._domainkey.m1-8.ephec-ti.be
user2@m1-8.ephec-ti.be    mail._domainkey.m1-8.ephec-ti.be
```
 Utiliser `nano` ou un éditeur Unix-safe :

```bash
nano /etc/opendkim/SigningTable
```

---

### 3. Vérifier l'encodage

```bash
cat -A /etc/opendkim/SigningTable
```

---

### 4. Vérifier le fichier `/etc/opendkim/KeyTable`

Doit contenir :

```txt
mail._domainkey.m1-8.ephec-ti.be m1-8.ephec-ti.be:mail:/etc/opendkim/keys/mail.m1-8.ephec-ti.be.private
```

---

### 5. Vérifier les droits sur la clé privée

```bash
ls -l /etc/opendkim/keys
chown opendkim:opendkim mail.m1-8.ephec-ti.be.private
chmod 600 mail.m1-8.ephec-ti.be.private
```

---

### 6. Redémarrer OpenDKIM

```bash
supervisorctl restart opendkim
```

---

### 7. Vérifier les logs

```bash
tail -f /var/log/mail.log | grep opendkim
```
On devez voir :

```
DKIM-Signature field added (s=mail, d=m1-8.ephec-ti.be)
```

---

## Résultat

- Les mails envoyés depuis `user1` ou `user2` sont désormais signés avec DKIM.
- Plus d'erreur de type "no signing table match".

---

## Remarque

Le support des wildcards `*@domain` semble instable dans certaines versions/configs. En attendant une solution propre, déclarer chaque utilisateur individuellement est **la méthode la plus fiable**.
 

# 5. Validation

## Procédure
Documentez les étapes d' procédure de validation pour s'assurer que le bug est bien solutionné.  

* verification dans DKIM validator:

grace a DKIM validator, nous pouvons voir si notre mail est bien signé ainsi que d'avoir d'autres informations sur cette fameuse signature DKIM.

* verification dans les logs:

```bash
docker logs -f mail
```
pour voir les logs et voir si un signature est bien appliqué au mail.

## Vérification
- Appliquez votre procédure et prouvez, en copiant ou en montrant un screenshot du résultat de chaque commande, que votre problème est résolu.  

avec dkim validator:

![image](https://github.com/Yannvdm/Admin-TPs/blob/main/img/image.png)

dans les logs du server:

![image](https://github.com/Yannvdm/Admin-TPs/blob/main/img/screen%20logs.png)

le mail apparait dans la trace wireshark en tls: 

![image](https://github.com/user-attachments/assets/a41cf3df-e951-48ca-ba48-3c82ac0ea1c9)

## grace a cela, nous pouvons voir que le bug est résolu et la signature est désormais fonctionnelle