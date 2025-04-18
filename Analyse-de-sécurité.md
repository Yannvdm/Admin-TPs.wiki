# Analyse de sécurité

## Schéma réseau du VPS

![IMG_0904](https://github.com/user-attachments/assets/55324d0c-edb2-4e84-82a8-87c276a227c1)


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
## Contre-mesures
## Gestion des risques résiduels et procédures de détection/réaction/récupération
## Amélioration continue