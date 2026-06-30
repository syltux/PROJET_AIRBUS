# RAPPORT TECHNIQUE DE SYNTHÈSE - PROJET ATELIER AIRBUS (PHASE 1)

## 1. CONTEXTE ET OBJECTIFS MÉTIER
**Problématique métier :**
Airbus a identifié la nécessité critique de disposer d'un espace documentaire étanche, destiné à l'hébergement et au partage sécurisé des fiches d'équipements pour les techniciens de l'atelier de fabrication.

**Gestion de projet :**
La directive principale dictée par la direction est « Sécurité First ». L'expérience utilisateur (UX) et la flexibilité fonctionnelle passent au second plan face à l'impératif de protection des données industrielles contre toute compromission interne ou externe. Le suivi de ce projet a été géré selon une méthodologie Agile, découpée en 5 Sprints (correspondant à 5 jours de travail intensif), sous la supervision quotidienne du Product Owner (Formateur).

**Choix de l'OS :**
Le système d'exploitation retenu est **Debian 12 (Bookworm)**. Ce choix s'impose pour sa stabilité reconnue en milieu industriel, l'absence de coûts de licences (par rapport à Windows Server), et sa robustesse prouvée pour les infrastructures critiques ne nécessitant pas d'interface graphique superflue.

## 2. INGÉNIERIE DE L'ARCHITECTURE ET DU RÉSEAU
**Plan d'adressage IP :**
Le réseau local de l'atelier est défini de manière statique afin de garantir un contrôle total des flux et faciliter les règles de pare-feu.
- Réseau global de l'atelier : `172.16.10.0/24`
- Serveur applicatif `srv-portail-01` : IP fixe `172.16.10.10`

**Résolution de noms locale (Bind9) :**
Un serveur DNS local est configuré pour gérer le domaine interne exclusif à l'atelier : `interne.airbus.lab`. Ce service évite d'exposer les requêtes DNS de l'atelier sur le réseau public.

*Configuration de la zone directe (`/etc/bind/db.interne.airbus.lab`) :*
```zone
$TTL    604800
@       IN      SOA     srv-portail-01.interne.airbus.lab. admin.interne.airbus.lab. (
                              2         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      srv-portail-01.interne.airbus.lab.
srv-portail-01  IN      A       172.16.10.10
portail IN      CNAME   srv-portail-01
```

*Configuration de la zone inverse (`/etc/bind/db.172.16.10`) :*
```zone
$TTL    604800
@       IN      SOA     srv-portail-01.interne.airbus.lab. admin.interne.airbus.lab. (
                              1         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      srv-portail-01.interne.airbus.lab.
10      IN      PTR     srv-portail-01.interne.airbus.lab.
```


## 3. STRATÉGIE DE STOCKAGE ET PRINCIPE DU MOINDRE PRIVILÈGE
**Implémentation LVM (Logical Volume Manager) :**
Afin de prévenir tout risque de crash système dû à une saturation d'espace disque par l'accumulation de lourdes fiches documentaires, une séparation physique et logique stricte a été appliquée. Le volume racine (`/`) héberge le système de base, tandis qu'un volume logique extensible exclusif de 4 Go est dédié aux données documentaires.
```bash
# Création du volume de données et formatage
lvcreate -L 4G -n lv_data srv-portail-01-vg
mkfs.ext4 /dev/srv-portail-01-vg/lv_data

# Montage permanent et résilient au redémarrage dans /etc/fstab
/dev/srv-portail-01-vg/lv_data /srv ext4 defaults 0 2
```

**Gestion des Droits Fins (ACLs) :**
L'accès au répertoire documentaire (les données métier) est strictement restreint au seul groupe d'exploitation autorisé.
```bash
# Attribution des droits exclusifs en lecture/écriture/exécution au groupe prod-tech sur /srv (récursif)
setfacl -R -m g:prod-tech:rwx /srv
# Application de l'héritage par défaut pour s'assurer que les futurs fichiers maintiennent cette sécurité
setfacl -R -d -m g:prod-tech:rwx /srv
```

**Fichier Sudoers Strict :**
Un fichier dédié est créé via l'outil sécurisé `visudo` pour l'équipe d'exploitation, appliquant le principe du moindre privilège. L'accès `root` global lui est formellement interdit, évitant ainsi les erreurs de manipulation sur le noyau.
*Fichier de configuration `/etc/sudoers.d/ops` :*
```bash
# Autorise uniquement le redémarrage et la consultation du statut des services métier
# Créé via : echo "ops-atelier ALL=(ALL) /usr/bin/systemctl..." > /etc/sudoers.d/ops
ops-atelier ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx, /usr/bin/systemctl restart named, /usr/bin/systemctl restart ufw, /usr/bin/systemctl restart fail2ban, /usr/bin/systemctl status *
```

## 4. DURCISSEMENT ET TRAÇABILITÉ DU SYSTÈME (HARDENING)

**Sécurisation du Serveur Web Nginx :**
Le serveur rejette tout trafic non chiffré. La redirection HTTP→HTTPS est gérée **exclusivement par Nginx** via un second bloc `server` écoutant sur le port 80. Ce port 80 n'est **pas ouvert dans UFW** — il est accessible uniquement depuis la machine locale (loopback). Depuis le réseau interne, seul le port 443 (HTTPS) est atteignable. L'authentification HTTP Basic est imposée avant le chargement de toute ressource.
```nginx
# Extrait de /etc/nginx/sites-available/portail-airbus (configuration réelle déployée)
server {
    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;
    server_name portail.interne.airbus.lab;

    # Certificats OpenSSL auto-signés (RSA 2048 bits, 365 jours)
    ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;

    # Journalisation syslog dédiée (facility local6 vers Rsyslog)
    access_log syslog:server=127.0.0.1:514,facility=local6,tag=nginx_portail,severity=info;
    error_log  syslog:server=127.0.0.1:514,facility=local6,tag=nginx_portail_err;

    # Racine web sur le volume LVM dédié
    root /srv/portail;
    index index.html index.htm;

    # Pages d'erreur personnalisées Airbus (401, 404)
    error_page 401 /401.html;
    error_page 404 /404.html;

    # Page de statut Nginx réservée au Bastion Admin uniquement
    location /status {
        stub_status;
        allow 172.16.10.50;
        deny all;
        auth_basic off;
    }

    location / {
        try_files $uri $uri/ =404;
        # Authentification HTTP Basic : verrou avant tout accès aux fiches
        auth_basic "Accès Restreint - Administration Airbus";
        auth_basic_user_file /etc/nginx/.htpasswd;
    }
}

# Bloc de redirection HTTP → HTTPS (Nginx gère seul — port 80 fermé par UFW)
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    return 301 https://portail.interne.airbus.lab$request_uri;
}
```

**Centralisation des Journaux (Rsyslog) :**
Pour des questions d'auditabilité, les journaux d'accès web sont redirigés directement depuis Nginx vers Rsyslog via le protocole syslog interne (UDP 514 loopback). Les logs sont isolés dans le volume LVM métier.
*Directive Nginx dans `sites-available/portail-airbus` :*
```nginx
access_log syslog:server=127.0.0.1:514,facility=local6,tag=nginx_portail,severity=info;
error_log  syslog:server=127.0.0.1:514,facility=local6,tag=nginx_portail_err;
```
*Fichier Rsyslog (`/etc/rsyslog.d/20-nginx-portail.conf`) — règle de routage :*
```syslog
# Route toutes les entrées facility local6 vers le fichier de log dédié du portail
local6.*    /srv/portail/portail_access.log
```

**Les 3 Piliers du Hardening Actif :**
La réduction de la surface d'attaque est la clé de la stratégie Airbus.
1. **Pare-feu UFW :** Politique de liste blanche pure — seuls les flux strictement nécessaires sont autorisés, et le SSH est verrouillé à la seule IP du Bastion Admin.
   ```bash
   ufw default deny incoming
   ufw allow 53             # DNS interne (clients -> serveur)
   ufw allow 443/tcp        # HTTPS portail (seul port web ouvert)
   ufw allow from 172.16.10.50 to any port 2022 proto tcp comment 'SSH Admin TSSR uniquement'
   ufw enable
   ```
2. **SSH Durci (`/etc/ssh/sshd_config`) :** Suppression des vecteurs d'attaque classiques.
   ```text
   Port 2022
   PermitRootLogin no
   PasswordAuthentication no
   PubkeyAuthentication yes
   ```
3. **Fail2ban (`/etc/fail2ban/jail.local`) :** Réaction dynamique face aux attaques de force brute.
   ```ini
   [sshd]
   enabled  = true
   port     = 2022
   filter   = sshd
   logpath  = /var/log/auth.log
   maxretry = 3
   bantime  = 3600
   # Protection anti-lockout : le Bastion Admin et le loopback ne sont jamais bannis
   ignoreip = 127.0.0.1/8 172.16.10.50
   ```


## 5. AUTOMATISATION ET RÉSILIENCE (PRA)
Un script de Plan de Reprise d'Activité (PRA) automatisé garantit la sauvegarde chiffrée et certifiée de l'architecture. La stratégie de sauvegarde s'inspire de la **règle 3-2-1** :
- **3** copies des données : originale dans `/srv/portail`, archive locale dans `/var/backup_local/`, archive externe sur le Bastion.
- **2** supports différents : le disque du Serveur et le disque du Bastion Admin (VM distincte).
- **1** copie externalisée : le Bastion Admin (`.50`) joue le rôle de site de réplication, isolé du serveur applicatif. *(En contexte production réel, ce Bastion serait physiquement séparé ou sur un site distant.)*

*Fichier `/usr/local/bin/backup.sh` :*
```bash
#!/bin/bash
# Script de Plan de Reprise d'Activité (PRA) étanche - Airbus

DATE=$(date +"%Y%m%d_%H%M%S")
BACKUP_DIR="/var/backup_local"
ARCHIVE_NAME="backup_airbus_$DATE.tar.gz"
ENC_NAME="$ARCHIVE_NAME.enc"
SHA_FILE="$ENC_NAME.sha256"
TARGET_SCP="admin_tssr@172.16.10.50:/var/backup_central/"

mkdir -p $BACKUP_DIR
cd $BACKUP_DIR

# Archivage des données et des configurations critiques
tar -czvf $ARCHIVE_NAME /srv/portail /etc/nginx /etc/bind

# Chiffrement fort OpenSSL AES-256-CBC
openssl enc -aes-256-cbc -salt -in $ARCHIVE_NAME -out $ENC_NAME -k "AirbusSecure2026!" -pbkdf2
rm $ARCHIVE_NAME # Suppression de l'archive en clair

# Calcul de l'empreinte cryptographique pour l'intégrité anti-altération
sha256sum $ENC_NAME > $SHA_FILE

# Externalisation sécurisée automatisée via SCP
scp $ENC_NAME $SHA_FILE $TARGET_SCP
```

*Planification (`crontab -e`) :*
```text
# Exécution du script de sauvegarde de manière autonome toutes les nuits à 02h30 du matin.
30 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

