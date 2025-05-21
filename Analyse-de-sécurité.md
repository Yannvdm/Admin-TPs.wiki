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

## 4.1.4. Contre-mesures

Une fois les risques identifiés et classés, il faut décider quoi mettre en place pour limiter les dégâts. C’est ce qu’on appelle des contre-mesures. On choisit celles à appliquer selon les moyens qu’on a (budget, temps, personnel).

Les contre-mesures peuvent concerner plusieurs aspects :

### Côté humain

- Sensibilisation à la cybersécurité (phishing, bons mots de passe, etc.)
- Politique de mot de passe (longs, complexes, changés régulièrement)
- Accès limités selon les besoins (principe du moindre privilège)
- Formation des admins/dévs pour éviter les failles comme le XSS

### Côté physique

- Notre VPS est hébergé chez OVH, donc :
  - Contrôle des accès physiques
  - Alimentation de secours (onduleurs)
  - Surveillance vidéo
  - Climatisation et sécurité incendie

### Côté informatique

- Mises à jour régulières du système et des conteneurs Docker
- Pare-feu actif pour limiter les flux entrants/sortants
- Isolation des réseaux (`DMZ`, `db_net`)
- Seul le conteneur `web` peut accéder à l’extérieur
- Configuration stricte du serveur DNS et du serveur mail (ex : pas de relais ouvert)
- Sauvegardes régulières de la base de données MariaDB
- Chiffrement des communications (HTTPS, TLS pour les mails)
- Outils de surveillance/logs (fail2ban, auditd, etc.)
- Protection contre les attaques DoS/DDoS (limitation de requêtes)
- Revue de sécurité régulière

### Pour garantir que ça dure dans le temps

- Vérification du bon fonctionnement au moment du déploiement
- Documentation technique claire
- Suivi des mises à jour de sécurité
- Surveillance continue (Uptime Kuma, Grafana, etc.)
- Vérifications périodiques pour s'assurer que tout est encore en place

## 4.1.5. Gestion des risques résiduels et procédures de détection/réaction/récupération

Même avec toutes les précautions prises, il restera toujours des risques. Certains ne sont pas connus (ex : failles zero-day), d’autres sont identifiés mais pas encore couverts par une contre-mesure (par manque de temps ou de budget). Ce sont les risques résiduels.

Comme on ne peut pas tout prévoir, il faut surtout être capable de détecter une attaque rapidement, d’y réagir efficacement, et de se remettre en route le plus vite possible. C’est ça la gestion des risques résiduels.

* Monitoring non temps-réel (vérifications périodiques uniquement)
* Dépendance à OVH


---

### 1. Détection

Pour pouvoir réagir, il faut d’abord savoir qu’une attaque est en cours.

- Mise en place d’outils de surveillance (ex : Uptime Kuma, fail2ban, auditd)
- Analyse des logs système, Apache/Nginx, mail, etc.
- Systèmes de détection/prévention d'intrusion (IDS/IPS)
- Alertes configurées (ex : notification mail ou webhook en cas d'anomalie)

---

### 2. Réaction

Une fois l’attaque détectée :

- Analyser rapidement ce qu’il se passe (quel service est touché, nature de l’attaque)
- Mobiliser les bonnes personnes (techs, admin, décisionnaires)
- Isoler les systèmes impactés pour limiter les dégâts
- Appliquer des réponses rapides (ex : bloquer une IP, couper un service compromis)

Le but ici : stopper l’attaque et éviter qu’elle s’étende.

---

### 3. Récupération

Après la réponse d’urgence, il faut revenir à un état stable.

- Restaurer les sauvegardes si des données ont été perdues ou modifiées
- Réinstaller les conteneurs ou services compromis si besoin
- Vérifier l’intégrité des systèmes
- Appliquer les patchs nécessaires
- Communiquer s’il y a eu impact sur des utilisateurs externes

---

### 4. Continuité des activités

Pour minimiser l’impact global d’une attaque, il faut un plan clair : c’est ce qu’on appelle un Plan de Reprise d’Activité (PRA, ou Disaster Recovery Plan).

Ce plan doit définir :
- Quelles ressources sont critiques
- Quelles sont les étapes à suivre pour redémarrer les services
- Qui fait quoi en cas de crise

---

### 5. Deux indicateurs clés

- **RPO (Recovery Point Objective)** : combien de données on accepte de perdre. Par exemple, si le RPO est de 6h, il faut faire une sauvegarde au moins toutes les 6 heures.
- **RTO (Recovery Time Objective)** : combien de temps max un service peut être hors-ligne. Si le RTO est de 2h, on doit pouvoir relancer le service en moins de 2h après l’incident.

---


## 4.1.6. Amélioration continue

Cette analyse de sécurité ne doit pas être considérée comme un document fini et rangé dans un tiroir. Au contraire, elle doit évoluer en permanence.

Les menaces changent, les technologies évoluent, et l’infrastructure aussi. Il faut donc revoir régulièrement tout ce qu’on a mis en place.

---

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

