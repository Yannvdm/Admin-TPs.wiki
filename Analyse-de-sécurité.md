# Analyse de sécurité

## Schéma réseau du VPS

![image](https://github.com/user-attachments/assets/28f4e425-2f5f-4b3f-addc-f906265637ab)

## Explications : 

La configuration permet une sécurisation et une isolation des containers qui interagissent avec l'extérieur et ceux qui ne communiquent qu'exclusivement en interne.

Deux Réseaux bridge, DMZ `(172.20.0.0/16)` qui comprend l'exposition web extérieur et le php pour interagir avec la base de données, Db_net `(172.27.0.0/16)` qui est le réseau pour les communications de la base de données avec le php sans port extérieurs. Cela permet de séparer les services internes et externes pour être plus sécurisé en cas d'attaque

## Identification des biens

1. **Biens physiques**  
   - Matériel serveur
   - Postes de travail (laptops)

2. **Biens logiques**  
   - Données sensibles (bases de données clients)  
   - Applications et services (Service Web, conteneurs Docker, mail et DNS)  
   - Clés de chiffrement, certificats TLS/SSL, secrets et identifiants d’accès(clé SSH et autre)

3. **Biens immatériels**  
   - Réputation et image de marque  
   - Propriété intellectuelle (codes source, brevets, marques)  
   - Compétences et savoir‑faire (expertise des employés, processus métier)

---

#### 2. Cartographie et classification des actifs

| ID    | Nom de l’actif                        | Type                    | Localisation             | Criticité  |
|-------|---------------------------------------|-------------------------|--------------------------|------------|
| VPS1  | Instance VPS (hôte Docker)            | Infrastructure physique | OVH Cloud / Data Center  | Haute      |
| CT1   | Conteneur **web** (Nginx, HTTPS/HTTP)  | Service applicatif      | Réseau DMZ Docker        | Très haute |
| CT2   | Conteneur **php** (backend applicatif)| Service applicatif      | DMZ & db_net Docker      | Moyenne    |
| CT3   | Conteneur **MariaDB** (BD clients)    | Données / service       | Réseau db_net Docker     | Très haute |
| CT4   | Conteneur **mail** (Postfix/Dovecot)  | Service messagerie      | Réseau mail Docker       | Moyenne    |
| CT5   | Conteneur **DNS** (Bind)              | Service DNS             | Réseau dns Docker        | Moyenne    |
| CT6   | **Fail2Ban** (filtrage d’accès)       | Sécurité / service      | Système hôte (ETH)       | Haute      |
| APL   | Code source de l’application Web      | Données / code source   | Conteneurs web & php     | Haute      |
| DBD   | Jeu de données clients (BD)           | Données sensibles       | Conteneur MariaDB        | Très haute |
| SSL   | Certificats TLS/SSL                   | Secrets / certification | Conteneur web            | Très haute |
| LOG   | Logs d’accès (web, mail, DNS)         | Données / journaux      | Hôte & conteneurs        | Moyenne    |
| REP   | Réputation IP / domaine               | Biens immatériels       | Internet                 | Haute      |

## Vulnérabilités et menaces

| ID   | Vulnérabilités clés                                                              | Menaces associées                                     |
|------|----------------------------------------------------------------------------------|-------------------------------------------------------|
| VPS1 | OS et packages non mis à jour; ports SSH et Docker exposés sans filtrage         | Exploitation de CVE OS, escalade de privilèges local  |
| CT1  | Nginx outdated; TLS < 1.2; certificats expirés; configuration par défaut         | Injection XSS, attaque MITM, brute force SSL/TLS      |
| CT2  | Version PHP vulnérable (CVE), dépendances composant non patchées                 | Exécution de code à distance, prise de contrôle API   |
| CT3  | Authentification DB faible (pas de restriction d’hôte); absence de chiffrement   | Fuite ou altération de données clients (SQL, vol)     |
| CT4  | Configuration SMTP ouverte; manque de filtres antispam et anti-relay             | Utilisation comme open relay, spam, phishing          |
| CT5  | Transfert de zone non restreint; Bind non durci                                  | Résolution DNS détournée, spoofing, amplification DDoS|
| CT6  | Logs non centralisés; règle Fail2Ban mal paramétrée                              | Bypass de la protection, attaques par brute force     |
| APL  | Code source non revu; dépendances JS/PHP non verifier                            | Injection de commandes, vol de données sensibles      |
| DBD  | Absence de backup chiffré; droits de l’utilisateur MariaDB trop larges           | Perte de données, compromission par élévation         |
| SSL  | Clés privées stockées en clair; pas de rotation régulière                        | Compromission de session, usurpation d’identité       |
| LOG  | Rotation non planifiée; permissions par défaut trop laxistes                     | Altération des logs, perte de traces d’incident       |
| REP  | Aucune surveillance de réputation IP/domaine                                     | Blacklisting par FAI, blocage de service              |

## Analyse des risques

| #  | Menace                                         | Actif                 | Probabilité | Impact        | Estimation du risque | Contre‑mesure                            |
|----|------------------------------------------------|-----------------------|-------------|---------------|----------------------|-------------------------------------------|
| 1  | Exploitation de CVE OS                         | VPS1                  | Moyenne     | Fort          | Élevé                | Mises à jour OS, durcissement SSH         |
| 2  | Injection XSS / MITM                           | CT1                   | Moyenne     | Fort          | Élevé                | Mise à jour Nginx, TLS ≥ 1.2, HSTS        |
| 3  | Exécution de code à distance                   | CT2                   | Moyenne     | Fort          | Élevé                | Patch PHP, audit dépendances Composer     |
| 4  | SQL i / fuite de données                       | CT3                   | Moyenne     | Très fort     | Élevé                | Validation input, restreindre accès DB    |
| 5  | Open relay / spam                              | CT4                   | Faible      | Moyen         | Moyen                | Durcissement Postfix, antispam / relay    |
| 6  | Spoofing / amplification DNS                   | CT5                   | Faible      | Moyen         | Moyen                | Durcissement Bind, ACL transferts de zone |
| 7  | Brute force SSH / contournement Fail2Ban       | CT6                   | Élevée      | Moyen         | Élevé                | Renforcement règles Fail2Ban, clés SSH    |
| 8  | Perte ou corruption de données                 | DBD                   | Faible      | Fort          | Moyen                | Sauvegardes chiffrées, revue droits        |
| 9  | Compromission de clés TLS                      | SSL                   | Faible      | Fort          | Élevé                | Rotation régulière, stockage sécurisé     |
| 10 | Altération des journaux                        | LOG                   | Moyenne     | Moyen         | Moyen                | Centralisation logs, integrity monitoring |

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

