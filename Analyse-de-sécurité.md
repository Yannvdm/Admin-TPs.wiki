# Analyse de sécurité

## Schéma réseau du VPS

![image](https://github.com/user-attachments/assets/28f4e425-2f5f-4b3f-addc-f906265637ab)

## Explications : 

La configuration permet une sécurisation et une isolation des containers qui interagissent avec l'extérieur et ceux qui ne communiquent qu'exclusivement en interne.

Deux Réseaux bridge, DMZ `(172.20.0.0/16)` qui comprend l'exposition web extérieur et le php pour interagir avec la base de données, Db_net `(172.27.0.0/16)` qui est le réseau pour les communications de la base de données avec le php sans port extérieurs. Cela permet de séparer les services internes et externes pour être plus sécurisé en cas d'attaque

## Identification des biens

1. Biens physiques

    * VPS hébergé chez OVH

    * Postes de travail pour l'administration

2. Biens logiques

    * Base de données clients (données personnelles, commandes, etc.)

    * Emails (communications clients/fournisseurs)

    * Services applicatifs : serveur Web, PHP, DNS, SMTP

    * Identifiants, clés SSH, certificats TLS/SSL

---

## Vulnérabilités et menaces

### NGINX

ID | Vulnérabilités | Menaces associées
-- | -- | --
CT1 | Nginx obsolète, TLS < 1.2, certificats expirés | MITM, XSS, bruteforce SSL
CT2 | Version PHP vulnérable, dépendances non patchées | RCE, fuite de données
APL | Code source non revu, bibliothèques non vérifiées | Injection, vol d'information

### DB

ID | Vulnérabilités | Menaces associées
-- | -- | --
CT3 | Authentification faible, port ouvert sur Internet | Accès non autorisé, fuite de données
DBD | Pas de backup chiffré, droits excessifs | Perte/vol de données

### MAIL/DNS

ID | Vulnérabilités | Menaces associées
-- | -- | --
CT4 | SMTP ouvert, absence de filtre antispam | Open relay, spam, phishing
CT5 | Transfert de zone DNS ouvert, Bind non durci | Spoofing, amplification DDoS

### infra/acces

ID | Vulnérabilités | Menaces associées
-- | -- | --
VPS1 | Ports SSH/Docker exposés, OS non mis à jour | Escalade, exploitation CVE
CT6 | Règles Fail2ban faibles, pas de logs centralisés | Brute force, absence de détection
SSL | Clés TLS en clair, pas de rotation | Compromission de session, usurpation
LOG | Permissions laxistes sur logs | Suppression ou falsification de traces
REP | Aucune surveillance réputation IP/domaine | Blacklist, perte de service mail

## Analyse des risques

|#| Menace | Actif | Prob. | Impact | Risque | Contre-mesure
-- | -- | -- | -- | -- | -- | --
1 | CVE OS / Escalade | VPS1 | Moy | Fort | Élevé | MàJ système, pare-feu, SSH durci
2 | MITM / XSS | CT1 | Moy | Fort | Élevé | TLS ≥ 1.2, certs valides, HSTS
3 | RCE via PHP | CT2 | Moy | Fort | Élevé | Patch PHP, audit Composer
4 | Accès DB non autorisé | CT3 | Moy | Très F | Élevé | Changer port, auth forte, firewall
5 | Spam / phishing | CT4 | Faib | Moy | Moyen | SPF/DKIM, filtre spam, postfix durci
6 | Spoof DNS / DDoS | CT5 | Faib | Moy | Moyen | ACL, BIND restrictif
7 | Brute force SSH | CT6 | Élev | Moy | Élevé | Fail2ban, clés SSH, ports personnalisés
8 | Perte de données | DBD | Faib | Fort | Moyen | Sauvegardes chiffrées, régulières
9 | Vol de clés TLS | SSL | Faib | Fort | Élevé | Rotation clés, stockage sécurisé
10 | Suppression de logs | LOG | Moy | Moy | Moyen | Logs centralisés, auditd

> - **Élevé** : agir en priorité (patching, durcissement).  
> - **Moyen** : planifier les actions à court/moyen terme.  
> - **Faible** : surveiller et réévaluer périodiquement.

---
## Explications plus detaillées :

## NGINX/PHP

### **CT1 : MITM/XSS/SSL Bruteforce**

**Menaces** :

- **MITM** (Man-in-the-middle) : Interception des données via chiffrement faible
- **XSS** : Injection de scripts malveillants volant sessions/utilisateurs
- **Bruteforce SSL** : Cassage des clés via versions obsolètes (SSLv3)

**Contre-mesures** :

- Mise à jour TLS 1.3 + désactivation anciens protocoles
- Renouvellement certificats avec autorités reconnues (Let's Encrypt)
- Implémentation HSTS pour forcer HTTPS
- Configuration CSP (Content Security Policy) contre XSS

---

## Base de Données

### **CT3 : Accès non autorisé**

**Menaces** :

- Exploitation credentials faibles/par défaut
- Exfiltration données via port exposé (1433/3306)

**Contre-mesures** :

- Restriction d'accès par IP via firewall (ACL réseau)
- Mise en place de l'authentification forte (2FA/MFA)
- Chiffrement TLS pour les connexions BDD

---

## Mail/DNS

### **CT4 : Open Relay/Phishing**

**Menaces** :

- Utilisation du serveur SMTP pour spam/phishing
- Détournement de domaines via spoofing

**Contre-mesures** :

- Configuration Postfix avec `smtpd_relay_restrictions`
- Implémentation SPF/DKIM/DMARC
- Filtrage RBL (Realtime Blackhole List)


### **CT5 : Amplification DDoS**

**Menaces** :

- Détournement DNS pour attaques réflexion
- Usurpation DNS via transfert de zone non sécurisé

**Contre-mesures** :

- Restriction transferts de zone (allow-transfer)
- Activation DNSSEC pour intégrité des records
- Limitation requêtes récursives (ACL BIND)

---

## Infrastructure/Accès

### **VPS1 : Exploitation CVE**

**Menaces** :

- Prise de contrôle via vulnérabilités non patchées
- Évasion de conteneurs Docker

**Contre-mesures** :

- Mise à jour automatique noyau/paquets
- Durcissement Docker (--cap-drop, read-only)
- Isolation réseau via namespaces


### **CT6 : Bruteforce SSH**

**Menaces** :

- Attaques dictionnaire sur port 22
- Compromission via clés faibles

**Contre-mesures** :

- Désactivation authentification par mot de passe
- Utilisation port SSH non standard (>1024)
- Configuration Fail2ban avec seuil agressif

---

# Détection, Réaction et Récupération

## 1. Détection

### **Outils de surveillance**

- **`Uptime Kuma`** : Surveille la disponibilité des services (HTTP/ICMP/TCP)
- **`fail2ban`** : Détecte les tentatives de connexion SSH/SMTP/FTP abusives
- **`auditd`** : Trace les modifications critiques (fichiers système, droits sudo)


### **Analyse des logs**

| Logs | Points de vigilance |
| :-- | :-- |
| **Nginx** | Codes HTTP 4xx/5xx répétés, user-agents suspects |
| **Mail** | Volume SMTP anormal, erreurs d'authentification |
| **Système** | Création de comptes, modifications de crontab |

### **IDS/IPS**

- **Sur réseau** : `Suricata` (attaques L7) ou `Snort` (signatures custom)
- **Sur hôte** : `Wazuh` pour détection rootkits/backdoors


### **Alertes**

- **Seuils** : >5 auth SSH échouées/2min, >10 erreurs 500/min
- **Canaux** :
    - Notifications Telegram/Slack via webhooks
    - SMS d'urgence (OVH API ou Twilio)

---

## 2. Réaction

### **Analyse rapide**

1. **Cartographie** : Identifier l'origine (logs/firewall)
2. **Impact** : Données exposées ? Services affectés ?
3. **Vecteur** : Exploit technique ? Credentials volés ?

### **Mobilisation**

| Rôle | Actions |
| :-- | :-- |
| **Admin** | Isolation machines, collecte preuves |
| **Tech** | Correctifs urgents, restauration backup |
| **Juridique** | Notification CNIL/partenaires si données fuites |

### **Isolation**

- **Réseau** : `iptables -A INPUT -s IP_ATTAQUANT -j DROP`
- **VM/Conteneurs** : Suspension via hyperviseur (`virsh suspend`)
- **Comptes** : Révoquer les tokens/clés compromis


### **Actions immédiates**

- **Bloquer les accès** : Blacklist IP sur Cloudflare/OVH
- **Mitiger** : Désactiver les plugins/modules vulnérables
- **Communiquer** : Message de maintenance aux utilisateurs

---

## 3. Récupération

Une fois l’incident maîtrisé (par exemple une attaque stoppée ou une panne résolue), il faut remettre l’infrastructure dans un état stable et fonctionnel. Dans notre cas, le processus de récupération serait **principalement manuel**, car aucune automatisation complète n’a encore été mise en place.

Étapes envisagées :

- **Restaurer les sauvegardes** si elles existent (base de données, configuration de services, etc.)
  - À l’heure actuelle, aucune sauvegarde automatisée n’est configurée. Cette étape serait donc très limitée.
- **Réinstaller les services nécessaires** :
  - Nginx, MariaDB, Postfix, Dovecot, Bind...
  - Refaire les configurations à partir de la documentation ou de la mémoire des opérations précédentes
- **Vérifier l’intégrité des systèmes** :
  - Contrôler les accès SSH
  - Vérifier que les ports exposés sont les bons
  - Lancer des tests manuels pour confirmer que les services répondent correctement
- **Réappliquer les mises à jour de sécurité** si elles ne sont plus présentes après la réinstallation
- **Communiquer aux utilisateurs** :
  - Si le service est public ou partagé, prévenir des interruptions ou pertes de données éventuelles
  - Si le service est interne (TP), informer l’enseignant ou les coéquipiers de la reprise

Nous avons conscience que ce plan est **fragile sans automatisation ni backup**, mais il s’agit d’un premier niveau de réaction basé sur nos moyens disponibles.

---

## 4. Continuité des activités (PRA)

Le **Plan de Reprise d’Activité (PRA)** vise à limiter l’impact d’un incident critique (perte de VPS, corruption système, faille majeure) et à **reprendre les services le plus rapidement possible**.



### Ressources critiques

- Serveur web (Nginx), permet aux utilisateurs d'atteindre le site de manière publique, sans le serveur web les services sont inaccessibles
- Base de données (MariaDB), stocke toutes les données persistantes nécessaires au bon fonctionnement de l'application
- Services DNS et mail (Bind, Postfix, Dovecot), Bind permet la résolution des noms de domaine au vps. Postfix au routage et l'envoie des emails et Dovecot pour la récupération des emails en IMAP
- Accès SSH à l’infrastructure, permet d'accéder grâce aux clés SSH propre à chaque PC d'accéder à la console du vps et d'être reconnu comme autorisé pour accéder au terminal

### Étapes de redémarrage (manuelles à ce jour)

1. Création d’un nouveau VPS
2. Réinstallation du système (Ubuntu + paquets de base)
3. Installation des services nécessaires
4. Reconfiguration des fichiers (via dépôt Git ou reparamétrage manuel)
5. Vérification de bon fonctionnement (ping, services, ports)
6. Réexposition DNS/mail si nécessaire

### Répartition des rôles

- Tous les membres de l’équipe doivent être capables de :
  - Accéder au VPS
  - Réinstaller les composants essentiels
  - Documenter les étapes au fur et à mesure
- En cas de crise, un responsable est désigné pour :
  - Coordonner les tâches
  - Communiquer avec les enseignants (ou utilisateurs)




## 5. Indicateurs de résilience

- **RPO (Recovery Point Objective)** : 12 heures (fréquence de sauvegarde)
- **RTO (Recovery Time Objective)** : 1h30 à 2h pour restaurer totalement l’infrastructure

---

# Amélioration continue

## 1. Veille technologique

Les responsables doivent suivre régulièrement :

- Les vulnérabilités récentes (ex : CVE)
- Les meilleures pratiques en cybersécurité
- Les mises à jour critiques (Docker, MariaDB, PHP, etc.)
- L’évolution des outils de détection et de surveillance

---

## 2. Suivi quotidien

Surveillance régulière de :

- L’efficacité des contre-mesures
- Les incidents ou alertes récentes
- Les éventuelles évolutions de l’infrastructure

---

## 3. Révision périodique

L’analyse des risques est mise à jour :

- Tous les 6 mois
- Ou à chaque changement majeur (nouveau service, migration, etc.)

Ces révisions permettent :

- D’identifier de nouvelles menaces
- D’adapter ou retirer des contre-mesures obsolètes
- D’améliorer la réponse aux incidents

---


### 1. Détection

Pour pouvoir réagir, il faut d’abord savoir qu’une attaque est en cours.

- Mise en place d’outils de surveillance (ex : Uptime Kuma, fail2ban, auditd)
- Analyse des logs système, Apache/Nginx, mail, etc.
- Systèmes de détection/prévention d'intrusion (IDS/IPS)
- Alertes configurées (ex : notification mail ou webhook en cas d'anomalie)

---

# Risques résiduels

Malgré la mise en place de nombreuses contre-mesures, certains risques restent présents. Ces **risques résiduels** sont ceux pour lesquels nous **n'avons pas pu appliquer la contre-mesure prévue**, principalement pour des raisons de **temps**, de **complexité** ou de **ressources** limitées dans le cadre des TPs.

| Risque identifié                    | Contre-mesure prévue                  | Raison de non mise en place                   |
|------------------------------------|---------------------------------------|-----------------------------------------------|
| DDoS massif                        | Mise en place d’un CDN comme Cloudflare | Infrastructure non compatible / Hors périmètre |
| Monitoring temps réel (SIEM)       | Outil comme Wazuh, ELK, Graylog        | Trop complexe et chronophage à configurer     |
| Haute disponibilité de l'infra     | Réplication sur un second VPS         | Manque de budget pour un second serveur       |
| Sauvegarde temps réel              | Réplication en continu de la base     | Complexité technique et contraintes de temps  |
| Détection avancée des intrusions   | IDS/IPS avec alertes corrélées        | Outils non installés faute de temps           |

Ces risques sont **conscients et acceptés**, avec l’idée qu’ils pourraient être traités dans un contexte de production réelle, avec plus de moyens techniques et humains.


### 1. Veille technologique

Les responsables doivent rester informés :

- des nouvelles failles (ex : CVE publiées)
- des nouvelles bonnes pratiques
- des mises à jour de sécurité pour les logiciels utilisés (Docker, PHP, MariaDB, etc.)
- des outils de surveillance ou de détection plus performants

---

### 2. Suivi du fonctionnement au quotidien

Analyser régulièrement :

- si les contre-mesures mises en place fonctionnent bien
- s’il y a eu des alertes ou incidents récents
- si de nouveaux biens ou services ont été ajoutés à l’infra (et donc doivent être analysés)

---

### 3. Révisions régulières

Il est important de programmer des révisions de l’analyse de risques, par exemple tous les 6 mois ou après un changement important (ajout d’un service, changement d’infra, mise à jour majeure, etc.).

Ces révisions permettent de :

- Ajouter de nouvelles menaces identifiées
- Supprimer ou modifier des contre-mesures obsolètes
- Améliorer les procédures (réaction, PRA, etc.)

---
---

## Utilisation de l’intelligence artificielle

Certaines parties de ce document ont été rédigées ou reformulées à l’aide d’outils d’intelligence artificielle (IA), notamment ChatGPT, afin d’améliorer la clarté, la structure et la cohérence du contenu.

L’ensemble des idées, configurations et choix techniques restent issus du travail réalisé par notre groupe dans le cadre des TPs. L’IA a été utilisée comme un **outil d’aide à la rédaction**, et non comme un substitut au travail réalisé.




