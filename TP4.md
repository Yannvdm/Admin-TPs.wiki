# # TP4 : Mise en place et sécurisation du DNS public

Noms des auteurs : Brico Nathan, Devis Xavier, Vandermeulen Yann Date de réalisation : 16/03/2025


# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

## 1.1 Mise en place de l'environnement de travail

### Organisation du VPS

#### Hiérarchie de répertoires

Voici la structure des répertoires utilisée pour l'organisation du VPS :

```bash
/var/named/            # Contient les fichiers de zone
/etc/named/            # Configuration de Bind
/etc/named.conf        # Fichier principal de configuration
/var/log/named/        # Logs du serveur DNS
/scripts/              # Scripts pour la gestion et l'automatisation
```

### Repository GitHub et son Wiki

#### Structure du repository

```bash
/[TP4](https://github.com/Yannvdm/Admin-TPs/tree/main/TP4)/
│-- /[config_file](https://github.com/Yannvdm/Admin-TPs/tree/main/TP4/config_file)/          # Contient les fichiers de configuration
│-- /[Dockerfile](https://github.com/Yannvdm/Admin-TPs/blob/main/TP4/Dockerfile)/           # Contient les fichiers de zone
│-- /[docker-compose.yml](https://github.com/Yannvdm/Admin-TPs/blob/main/TP4/docker-compose.yml)/          # Contient le Dockerfile et les scripts liés
/[README.md](https://github.com/Yannvdm/Admin-TPs/blob/main/README.md)        # Documentation principale
```

#### Structure du Wiki

- **Introduction** : Présentation du projet et objectifs
- **Installation** : Étapes pour installer et configurer Bind
- **Configuration** : Explication des fichiers de configuration
- **Validation et tests** : Méthodes pour tester et valider la configuration

### Nom de domaine 
m1-8.ephec-ti.be



---

## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

#### Observations et conclusions

Lors du premier test, nous observons que Bind démarre avec une configuration par défaut :

- Il fonctionne en mode récursif
- Il n’a pas de zones définies
- Les logs par défaut sont actifs

Nous concluons que nous devons désactiver la récursion et définir nos zones autoritaires.

### 1.2.2 Configuration du mode autoritaire

#### Instructions utilisées pour chaque fonctionnalité

- **Définition de la zone** :

```bash
zone "m1-8.ephec-ti.be" IN {
    type master;
    file "/var/named/m1-8.ephec-ti.be.zone";
};
```

- **Désactivation de la récursion** :

```bash
recursion no;
```

- **Configuration des logs** :

```bash
logging {
    channel default_log {
        file "/var/log/named/bind.log";
        severity info;
    };
    category default {
        default_log;
    };
};
```

#### Justification de l'interdiction de la récursion

Un serveur autoritaire ne doit pas effectuer de requêtes récursives pour éviter les abus et les attaques DDoS.

#### Faut-il configurer une zone inverse ?

Oui, si nous souhaitons une résolution inverse des adresses IP associées à notre domaine.

### Fichiers de configuration

- **named.conf** : [Lien vers le fichier GitHub](https://github.com/Yannvdm/Admin-TPs/blob/main/TP4/config_file/named.conf)
- **Fichier de zone** : [Lien vers le fichier GitHub](https://github.com/Yannvdm/Admin-TPs/blob/main/TP4/config_file/m1-8.zone)

### Validation et bilan

#### Commandes utilisées

```bash
named-checkconf
named-checkzone m1-8.ephec-ti.be /var/named/m1-8.ephec-ti.be.zone
dig @localhost m1-8.ephec-ti.be
```

#### Résultats et conclusions

- La configuration est valide.
- Le serveur répond aux requêtes sur la zone configurée.

#### Configuration des logs

Les logs sont stockés dans `/var/log/named/bind.log` et sont accessibles avec :

```bash
tail -f /var/log/named/bind.log
```

---

## 1.2.3. Construction d'une image pour le serveur autoritaire

### Dockerfile

[Dockerfile](https://github.com/Yannvdm/Admin-TPs/blob/main/TP4/Dockerfile)


### Validation de l’image

[Docker-compose.yml](https://github.com/Yannvdm/Admin-TPs/blob/main/TP4/docker-compose.yml)


---

## 1.3. Délégation de la zone

### Resource Records à transférer

```bash
m1-8.ephec-ti.be.    IN  NS  ns1.m1-8.ephec-ti.be.
m1-8.ephec-ti.be.    IN  NS  ns2.m1-8.ephec-ti.be.
```

### Preuve de la délégation (screenshot)

![Screenshot de la délégation](chemin/vers/image.png)

---

## 1.4. Validation du serveur autoritaire

### Validation avec Zonemaster

![Screenshot Zonemaster](chemin/vers/image.png)

### Explication des tests Zonemaster

- **Syntaxe des enregistrements** : Vérifie que la zone est correcte
- **Accessibilité des serveurs DNS** : Vérifie que le serveur répond bien
- **Délégation correcte** : Assure que la zone parente reconnaît la délégation

### Bilan du TP 

- **Installation de Bind** sur le VPS avec une organisation claire des répertoires.
- **Configuration du serveur autoritaire** : désactivation de la récursion et définition des zones sans erreurs.
- **Validation** avec `named-checkconf`, `named-checkzone`, et `dig` confirmant une configuration correcte.
- **Délégation de la zone** réussie avec les enregistrements NS correctement configurés.
- **Tests Zonemaster** validant la zone, l'accessibilité et la délégation.

Tout fonctionne correctement avec une configuration sécurisée et validée.


