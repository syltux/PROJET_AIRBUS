# GUIDE DES PROCÉDURES OPÉRATIONNELLES (MÉMO EXPLOITATION) - ATELIER AIRBUS

Ce document est à destination exclusive des équipes de run (exploitation et support technique de proximité) de l'atelier Airbus. Il rassemble les procédures d'audit courantes, les manœuvres de secours du Plan de Reprise d'Activité, et les retours d'expérience (RETEX) capitaux pour le maintien en conditions de sécurité de l'infrastructure documentaire sur le long terme.

---

## FICHE A : Procédure de déploiement initial et d'audit de sécurité

**Objectif :** Vérifier que l'état de durcissement réseau et les droits d'accès correspondent strictement au cahier des charges de la Phase 1 suite à un déploiement serveur, une mise à jour ou un redémarrage.

**Étape 1 : Validation de l'état du pare-feu actif**
Le pare-feu UFW doit être verrouillé en mode "default deny" avec uniquement les ports de production autorisés.
```bash
sudo ufw status verbose
```
*Résultat attendu pour validation : La console doit retourner `Status : active`. La liste de ports ouverts doit se limiter exhaustivement à 443/tcp (HTTPS), 53 (DNS) et 2022/tcp uniquement depuis 172.16.10.50 (SSH Bastion Admin). Le port 80 (HTTP) ne doit PAS apparaître, car la redirection vers HTTPS est gérée par Nginx en interne.*

**Étape 2 : Audit de la résolution DNS locale**
S'assurer de l'étanchéité et de l'opérabilité du serveur de noms interne (Direct et Inverse).
```bash
# Vérification syntaxique stricte des zones configurées
sudo named-checkzone interne.airbus.lab /etc/bind/db.interne.airbus.lab
sudo named-checkzone 10.16.172.in-addr.arpa /etc/bind/db.172.16.10

# Test de requête client réelle (résolution directe)
dig @127.0.0.1 portail.interne.airbus.lab +short

# Test de résolution inverse (IP -> Nom)
dig @127.0.0.1 -x 172.16.10.10 +short
```
*Résultat attendu : `named-checkzone` doit afficher `OK`. La commande `dig` directe doit retourner exactement `172.16.10.10`. La commande `dig` inverse doit retourner `srv-portail-01.interne.airbus.lab.`*

**Étape 3 : Audit des droits granulaires (ACL) sur le stockage métier**
Garantir que seul le groupe métier autorisé possède les privilèges d'écriture sur les données Airbus.
```bash
getfacl /srv/portail
```
*Résultat attendu : Présence explicite des lignes `group:prod-tech:rwx` ainsi que la règle d'héritage `default:group:prod-tech:rwx`. Le groupe `other` ne doit avoir aucun droit d'écriture.*

**Étape 4 : Vérification Fail2ban et protection SSH**
```bash
fail2ban-client status sshd
```
*Résultat attendu : La jail `sshd` doit être `Active : true`. Le port monitoré doit être `2022`. La liste `Banned IP list` doit être vide en conditions normales.*

![Audit de conformité des déploiements](/medias/Capture%20d’écran%20(4303).png)

---

## FICHE B : Procédure de Secours — Test et Validation du PRA (Restauration)

**Objectif :** Simuler un crash système sévère (perte accidentelle ou corruption de `/srv`) et garantir la restauration complète à l'identique à partir de l'archive chiffrée stockée sur le Bastion d'Administration.

> **Architecture du flux de sauvegarde — Rappel critique :**
> - **En fonctionnement normal (Sauvegarde) :** Le script `backup.sh` tourne sur le **Serveur (`.10`)**. C'est LUI qui **POUSSE (PUSH)** l'archive chiffrée vers le **Bastion Admin (`.50`)** via SCP (`ssh-copy-id` a été déployé dans ce sens). Cette architecture garantit que le Bastion ne peut jamais "entrer" de lui-même sur le serveur.
> - **En mode restauration (PRA) :** On inverse le flux. Depuis le Serveur (`.10`) on **TIRE (PULL)** l'archive depuis le Bastion, ou on la copie depuis le répertoire local `/var/backup_local/` si le Bastion est inaccessible. Le Bastion est un coffre-fort de réception, pas une source active.

**Étape 1 : Depuis le Bastion Admin (`.50`), vérifier la présence des archives**
```bash
ssh admin_tssr@172.16.10.50
ls -lh /var/backup_central/
```
*Résultat attendu : Un ou plusieurs fichiers `backup_airbus_AAAAMMJJ_HHMMSS.tar.gz.enc` et leurs fichiers `.sha256` associés. Le plus récent correspond à la dernière exécution du cron.*

**Étape 2 : Depuis le Serveur (.10), rapatrier et vérifier cryptographiquement l'archive**
Se connecter au serveur et créer un répertoire de travail isolé pour la restauration.
```bash
# Connexion au serveur depuis le Bastion
ssh admin_tssr@172.16.10.10 -p 2022

# Préparation de l'environnement de restauration
mkdir -p /tmp/restoration_test && cd /tmp/restoration_test

# Copie de la dernière sauvegarde depuis le répertoire local de backup
cp /var/backup_local/backup_airbus_20260617_110555.tar.gz.enc* .
ls -la
```
*Résultat attendu : Les deux fichiers (`.enc` et `.enc.sha256`) sont présents dans le répertoire.*

**Étape 3 : Vérification d'intégrité avant déchiffrement**
Cette étape est **obligatoire** avant toute décompression. Elle garantit que l'archive n'a pas été corrompue ou altérée pendant le transfert.
```bash
sha256sum -c backup_airbus_20260617_110555.tar.gz.enc.sha256
```
*Résultat attendu impératif : La console doit afficher `backup_airbus_[DATE].tar.gz.enc: OK`. Tout autre résultat (FAILED) indique une corruption — NE PAS procéder au déchiffrement et alerter l'équipe sécurité.*

**Étape 4 : Déchiffrement AES-256 et remise en condition de production**
```bash
# Déchiffrement AES-256-CBC de l'archive chiffrée
openssl enc -aes-256-cbc -d -salt -in backup_airbus_20260617_110555.tar.gz.enc -out backup_airbus.tar.gz -k "AirbusSecure2026!" -pbkdf2

# Extraction du contenu (restaure /srv/portail, /etc/nginx, /etc/bind)
tar -xzf backup_airbus.tar.gz
ls -la
```
*Résultat attendu : Les répertoires `srv/`, `etc/nginx/` et `etc/bind/` apparaissent. La commande `openssl` ne doit afficher aucune erreur.*

**Étape 5 : Relance et validation de disponibilité des services**
```bash
sudo systemctl restart bind9 nginx fail2ban
sudo systemctl status bind9 nginx
```
*Résultat attendu : Les deux services affichent `Active: active (running)` en vert.*


---

## FICHE C : RETEX Opérationnel — Faille de Privilèges "Sudoers"

**Date de l'incident :** Constat effectué lors du Sprint 3 (Cloisonnement Sécurité).
**Contexte :** Audit de sécurité interne et application stricte du principe du moindre privilège.

**Description de la vulnérabilité découverte :**
Lors de la vérification des accès d'administration de l'utilisateur métier `ops-atelier`, il a été constaté que la directive globale d'origine configurée accordait des droits absolus sans aucune restriction (`ALL=(ALL)`). Cela constituait une faille majeure de sécurité, permettant une escalade de privilèges instantanée vers le compte `root` pour n'importe quelle commande système.

**Procédure de remédiation rigoureuse appliquée :**
La directive dangereuse a été immédiatement supprimée. Pour corriger la situation de manière chirurgicale, l'outil réglementaire `visudo` a été utilisé pour éditer le fichier `/etc/sudoers.d/ops`. Une règle stricte a été implémentée pour limiter l'utilisateur à redémarrer *uniquement* les services du projet sans nécessiter de mot de passe :

```bash
# Édition sécurisée du fichier de délégation de privilèges
visudo -f /etc/sudoers.d/ops

# Contenu appliqué :
ops-atelier ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx, /usr/bin/systemctl restart named, /usr/bin/systemctl restart ufw, /usr/bin/systemctl restart fail2ban, /usr/bin/systemctl status *

# Vérification syntaxique du fichier avant fermeture
visudo -c
chmod 0440 /etc/sudoers.d/ops
```

**Règle d'Or (Charte de Production Airbus) :**
> L'utilisation de l'éditeur sécurisé `visudo` est **obligatoire** pour toute modification des privilèges. Il ne faut jamais éditer directement les fichiers sudoers avec un éditeur de texte classique (`nano`, `vim`), au risque de bloquer définitivement toute élévation de privilèges sur le système en cas de faute de frappe ou d'erreur de syntaxe.

---

## FICHE D : Spécifications Architectures pour la Phase 2 (L'Isolation Ultime Zero-Trust)

**Objectif cible de la prochaine évolution :** Faire transiter le réseau documentaire de l'atelier vers une architecture *Zero-Trust* totale. L'objectif est de déconnecter intégralement les postes clients de l'Internet public en utilisant des proxys d'inspection stricts, transformant le serveur applicatif en garde-barrière exclusif.

**1. Confinement réseau total à la source (Suppression de la Gateway Client) :**
Sur l'ensemble des postes clients (les machines des techniciens de l'atelier), la passerelle par défaut (Default Gateway) vers Internet sera **physiquement supprimée** de la configuration IP statique. Les terminaux n'auront aucune route connue pour faire sortir un paquet de données en dehors de l'atelier, neutralisant à la base les fuites d'informations (Data Loss) ou l'appel extérieur de malwares.

> **Note :** En Phase 1, les adresses IP de tous les hôtes sont attribuées **statiquement** (pas de DHCP actif). Un serveur DHCP pourrait être introduit en Phase 2 pour automatiser la distribution des paramètres réseau (IP, masque, gateway nulle, DNS interne), facilitant ainsi le déploiement du confinement à l'échelle.

**2. Mise à jour des postes clients — Solution Linux en maître :**

En Phase 2 avec le cloisonnement total, **les postes Windows ne peuvent plus joindre Internet directement**. Ils ne se mettent donc plus à jour d'eux-mêmes. Deux briques logicielles installées sur `srv-portail-01` prennent le relái :

- **Proxy Web Filtrant (Squid — port 3128) :** Squid agit comme intermédiaire de contrôle. Tous les postes (Linux et Windows) configurent leur proxy vers `172.16.10.10:3128`. Squid filtre le trafic selon une whitelist stricte (serveurs de mise à jour Microsoft, Debian, constructeurs métier), bloquant tout le reste. Pour les **mises à jour Windows**, Squid autorise les domaines `*.windowsupdate.com` et `*.microsoft.com` uniquement — les postes passent par Squid, qui va chercher les MAJ sur Internet et les re-transmet de manière contrôlée.

- **Partage réseau (Samba — port 445) :** Si l'on souhaite distribuer des installeurs ou des mises à jour offline en local (sans passer par Internet), Samba permet de créer un dossier partagé réseau visible depuis les postes Windows (comme un lecteur réseau `\\172.16.10.10\mises_a_jour`). Le service Informatique télécharge manuellement les mises à jour sur le serveur, puis les techniciens les récupèrent via ce partage, sans avoir besoin d'un accès Internet depuis leur poste.

- **Relais de paquets Debian (APT-Cacher-NG — port 3142) :** Pour les machines Linux du réseau, ce service met en cache les paquets déjà téléchargés, évitant que chaque machine contacte les dépôts externes. Un seul téléchargement, une distribution locale à tous.

**3. La Séquence d'Acheminement (Workflow de la Sécurité Zero-Trust) :**
- *L'Appel Client :* Le navigateur du technicien réclame l'accès à une ressource externe (théoriquement whitelistée).
- *L'Identification :* Le serveur Bind9 local (agissant désormais en relayeur via la directive `forwarders`) résout discrètement l'URL en adresse IP.
- *L'Aiguillage Interne :* Le poste client, sachant qu'il ne dispose d'aucune route vers l'extérieur, envoie l'intégralité du trafic HTTP vers le Proxy Squid au `172.16.10.10:3128`.
- *L'Inspection et Livraison :* Le proxy Squid réceptionne le paquet, l'inspecte en vertu de la politique Zero-Trust, confirme l'appartenance à la whitelist, télécharge la ressource requise via sa propre connexion WAN, et la livre enfin au client. Du point de vue réseau, le poste client n'aura à aucun moment été mis en présence d'Internet directement.

---

## FICHE E : Procédure Exhaustive de Reconstitution "From Scratch"

**Objectif :** Remonter l'intégralité de l'infrastructure de l'Atelier Airbus depuis zéro, machine par machine, en suivant les commandes réellement exécutées durant la Phase 1. Ce document est la base de connaissances (Knowledge Base) permettant à tout technicien de reprendre le projet de A à Z.

> **Périmètre de la procédure :** 4 machines virtuelles configurées sous VMware. Toutes les VMs utilisent un réseau interne **Host-Only** ou **LAN Segment** isolé. Les IPs sont **statiques** (pas de DHCP). Le Bastion Admin (`.50`) est le **seul** nœud autorisé à initier une connexion SSH vers le serveur.

---

### E.1 — Routeur de Bordure (`172.16.10.254` — Debian 12)

**Rôle :** Assurer la passerelle entre le réseau interne `172.16.10.0/24` et Internet. Active le routage IP (forwarding) et le NAT masquerade pour que les machines internes puissent accéder à l'extérieur.

**Configuration réseau initiale :**
```bash
# Édition de l'interface réseau : ens33 = WAN (DHCP depuis l'hôte), ens34 = LAN interne (statique)
nano /etc/network/interfaces
# Contenu appliqué pour l'interface LAN :
# auto ens34
# iface ens34 inet static
#   address 172.16.10.254
#   netmask 255.255.255.0

systemctl restart networking
ip a
# Résultat attendu : ens34 affiche l'IP 172.16.10.254/24

ping -c 3 8.8.8.8
# Résultat attendu : 3 paquets transmis, 3 reçus (0% packet loss)
```

**Activation du routage IP (forwarding) :**
Cette étape est capitale : sans elle, le routeur sait recevoir des paquets mais refuse de les retransmettre à destination, rendant Internet inaccessible depuis le réseau interne.
```bash
# Édition du fichier de contrôle du noyau pour activer le forwarding au démarrage
nano /etc/sysctl.conf
# Décommenter ou ajouter la ligne : net.ipv4.ip_forward=1

# Application immédiate sans redémarrage
sysctl -p
# Résultat attendu : La console affiche "net.ipv4.ip_forward = 1"
```

**Activation du NAT (Masquerade) et persistance :**
Le NAT permet aux hôtes du réseau interne (dont les IPs `172.16.10.x` ne sont pas routables sur Internet) de sortir via l'IP publique du routeur.
```bash
# Installation du paquet iptables-persistent pour conserver les règles après reboot
apt install iptables iptables-persistent -y

# Règle NAT : tout trafic sortant par l'interface WAN (ens33) voit son IP source masquée
iptables -t nat -A POSTROUTING -o ens33 -j MASQUERADE
# Résultat attendu : Aucune erreur. Le trafic des VMs internes peut désormais sortir vers Internet.

# Vérification que la règle est bien en place
iptables -t nat -L POSTROUTING -n -v
```

---

### E.2 — Serveur Portail Documentaire (`srv-portail-01` — `172.16.10.10` — Debian 12)

**Rôle :** Cœur de l'infrastructure. Héberge le portail HTTPS, le DNS interne Bind9, les logs Rsyslog, et exécute la sauvegarde chiffrée automatisée.

**Étape 1 — Socle Système & Gestion des Privilèges**

Cette étape pose les fondations de sécurité. On ne travaille jamais en `root` en production : on crée un compte de service dédié avec des droits limités et précis.
```bash
# Mise à jour de l'index des dépôts et installation des correctifs de sécurité
apt update && apt upgrade -y

```
!["Capture d'écran"](/medias/Capture%20d’écran%20(4303).png)
```bash
# Création du compte de service opérationnel et assignation du mot de passe
echo "ops-atelier:AirbusOps2026" | chpasswd

# Installation du paquet sudo pour permettre la délégation contrôlée de privilèges
apt install sudo -y

# Définition des droits précis pour ops-atelier via l'outil sécurisé visudo
# JAMAIS avec nano directement sur /etc/sudoers (risque de lockout système)
echo "ops-atelier ALL=(ALL) /usr/bin/systemctl restart nginx, /usr/bin/systemctl restart named, /usr/bin/systemctl restart ufw, /usr/bin/systemctl restart fail2ban, /usr/bin/systemctl status *" > /etc/sudoers.d/ops
chmod 0440 /etc/sudoers.d/ops
visudo -c
# Résultat attendu : "parsed OK"

cat /etc/sudoers.d/ops
```

**Étape 2 — Stockage LVM & Droits Granulaires ACL**

Le LVM permet une séparation propre entre l'OS et les données métier. Les ACL permettent une gestion des droits plus fine que les permissions Unix classiques.
```bash
# Création d'un volume logique de 4 Go dédié aux données documentaires
lvcreate -L 4G -n lv_data srv-portail-01-vg
# Résultat attendu : "Logical volume "lv_data" created."

# Formatage en ext4 (noter le double tiret dans le nom du mapper : convention LVM)
mkfs.ext4 /dev/mapper/srv--portail--01--vg-lv_data
# Résultat attendu : Messages de création du superbloc et des groupes de blocs

# Création du point de montage et montage immédiat
mkdir -p /srv/portail
mount /dev/mapper/srv--portail--01--vg-lv_data /srv

# Vérification que le montage est bien effectif
df -h /srv/portail
# Résultat attendu : Une ligne affiche /dev/mapper/srv--portail--01--vg-lv_data avec 4.0G de capacité

# Ajout dans /etc/fstab pour que le montage soit persistant au redémarrage
nano /etc/fstab
# Ajouter : /dev/mapper/srv--portail--01--vg-lv_data /srv ext4 defaults 0 2

# Installation du paquet ACL (gestion fine des droits au-delà du modèle Unix standard)
apt install acl -y

# Attribution des droits complets (rwx) au groupe métier 'prod-tech' de manière récursive
setfacl -R -m g:prod-tech:rwx /srv
# Application des ACL par défaut : tout fichier créé ultérieurement héritera automatiquement de ces droits
setfacl -R -d -m g:prod-tech:rwx /srv

# Vérification des permissions appliquées
getfacl /srv/portail
# Résultat attendu : Présence de "group:prod-tech:rwx" et "default:group:prod-tech:rwx"

# Droits spécifiques sur le dossier portail pour l'utilisateur ops-atelier
setfacl -m u:ops-atelier:rwx /srv/portail
setfacl -d -m u:ops-atelier:rwx /srv/portail
```

**Étape 3 — Infrastructure DNS (Bind9)**

Le DNS interne évite d'utiliser des IPs brutes pour accéder au portail, ce qui est obligatoire pour que le certificat SSL soit validé correctement par le navigateur.
```bash
# Installation du serveur DNS Bind9 et des outils de diagnostic réseau
apt update && apt install bind9 bind9utils dnsutils -y

# Édition de la zone directe (Nom -> IP) et de la zone inverse (IP -> Nom)
nano /etc/bind/named.conf.local
nano /etc/bind/db.interne.airbus.lab
nano /etc/bind/db.172.16.10

# Vérification de la syntaxe globale du service (évite un crash au redémarrage)
named-checkconf
# Résultat attendu : Aucune sortie (silence = succès)

# Validation syntaxique de chaque fichier de zone
named-checkzone interne.airbus.lab /etc/bind/db.interne.airbus.lab
named-checkzone 10.16.172.in-addr.arpa /etc/bind/db.172.16.10
# Résultat attendu pour chaque commande : "zone interne.airbus.lab/IN: loaded serial X" puis "OK"

systemctl restart bind9
systemctl status bind9
# Résultat attendu : "Active: active (running)"

# Tests de résolution DNS fonctionnels
dig @127.0.0.1 portail.interne.airbus.lab +short
# Résultat attendu : 172.16.10.10

dig @127.0.0.1 -x 172.16.10.10 +short
# Résultat attendu : srv-portail-01.interne.airbus.lab.
```

**Étape 4 — Portail Web Sécurisé (Nginx & TLS)**

Nginx est configuré ici en serveur web classique (pas en reverse proxy). Il sert directement les fichiers HTML depuis `/srv/portail`, protégés par HTTPS (TLS via certificat auto-signé) et une authentification HTTP Basic.
```bash
# Installation de Nginx et des utilitaires Apache (pour la commande htpasswd)
apt install nginx apache2-utils -y

# Génération d'un certificat SSL auto-signé RSA 2048 bits, valide 365 jours
# Ce certificat chiffre les flux pour garantir la confidentialité des fiches de montage
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/nginx-selfsigned.key -out /etc/ssl/certs/nginx-selfsigned.crt
# Le prompt interactif demandera des informations (pays, organisation...) - remplir avec les données Airbus

# Création du fichier de mots de passe chiffrés pour l'accès Basic Auth au portail
htpasswd -c /etc/nginx/.htpasswd technicien
# Résultat attendu : Prompt de saisie du mot de passe pour l'utilisateur "technicien"

# Déploiement du Virtual Host via l'éditeur
nano /etc/nginx/sites-available/portail-airbus
# Le bloc server doit pointer root vers /srv/portail, écouter sur 443 ssl,
# et inclure les directives auth_basic pour protéger l'accès

# Activation du site via un lien symbolique
ln -sf /etc/nginx/sites-available/portail-airbus /etc/nginx/sites-enabled/

# Suppression du site par défaut pour éviter tout conflit de VirtualHost
rm -f /etc/nginx/sites-enabled/default

# Test de la configuration (OBLIGATOIRE avant tout redémarrage en production)
nginx -t
# Résultat attendu : "nginx: configuration file /etc/nginx/nginx.conf test is successful"

systemctl restart nginx
systemctl status nginx
# Résultat attendu : "Active: active (running)"

# Vérification de la disponibilité HTTPS en local
curl -k -I https://127.0.0.1/
# Résultat attendu : HTTP/1.1 401 Unauthorized (preuve que l'auth Basic est bien active)
```

!["Capture d'écran"](/medias/Capture%20d’écran%20(4320).png)

**Étape 5 — Durcissement (UFW + Fail2ban + Rsyslog)**

C'est l'étape de blindage. UFW ferme tous les ports sauf les indispensables, Fail2ban détecte et bloque les attaques par force brute, Rsyslog isole les journaux d'accès web.

> **Note Fail2ban & Bastion :** Fail2ban analyse les tentatives de connexion SSH échouées et bannit l'IP source après `maxretry` échecs. Même l'IP du Bastion Admin (`.50`) peut être bannie ! Pour éviter un auto-lockout accidentel, la directive `ignoreip` protège l'IP de l'administrateur.
```bash
# Installation des trois composants de sécurité
apt update && apt install ufw fail2ban rsyslog -y

# --- PARE-FEU UFW ---
# Règle d'or : tout ce qui n'est pas explicitement autorisé est bloqué
sudo ufw default deny incoming

# Autorisation DNS (UDP et TCP port 53 pour les résolutions des clients internes)
sudo ufw allow 53

# Autorisation HTTPS uniquement (le HTTP est géré en interne par Nginx -> redirection 301)
sudo ufw allow 443/tcp

# Règle chirurgicale : seul le Bastion Admin (.50) peut ouvrir une session SSH sur le port 2022
sudo ufw allow from 172.16.10.50 to any port 2022 proto tcp comment 'SSH Admin TSSR uniquement'

# Activation et vérification
sudo ufw enable
ufw status verbose
# Résultat attendu : Status: active. Trois règles visibles : 53, 443/tcp et 2022/tcp from 172.16.10.50

# --- FAIL2BAN ---
# Copie du fichier de configuration original pour ne jamais modifier l'original (bonnes pratiques)
cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
nano /etc/fail2ban/jail.local
# Paramètres clés à configurer dans la section [sshd] :
# enabled  = true
# port     = 2022
# maxretry = 3
# bantime  = 3600
# ignoreip = 127.0.0.1/8 172.16.10.50   <- CRITIQUE : protège le Bastion Admin du bannissement

systemctl restart fail2ban
systemctl status fail2ban
# Résultat attendu : "Active: active (running)"

fail2ban-client status sshd
# Résultat attendu : Jail "sshd" active sur le port 2022

# --- RSYSLOG (Journalisation externe des logs Nginx) ---
# Création du fichier de log dédié au portail (Nginx y écrit via le protocole syslog UDP)
touch /srv/portail/access.log

# Octroi des droits d'écriture aux démons de journalisation
setfacl -m u:syslog:rw /srv/portail/access.log
setfacl -m u:rsyslog:rw /srv/portail/access.log

# Édition du fichier de règle rsyslog pour router les logs Nginx vers ce fichier
nano /etc/rsyslog.d/20-nginx-portail.conf

# Prise en compte de la nouvelle configuration
systemctl restart rsyslog
systemctl status rsyslog
# Résultat attendu : "Active: active (running)"
```

**Étape 6 — Sauvegarde Chiffrée & Externalisation Automatisée (PRA)**

Le script de PRA génère automatiquement une archive des données critiques, la chiffre en AES-256, calcule son empreinte numérique (hash SHA-256), puis la **pousse (PUSH)** vers le Bastion Admin (.50) via SCP. Ce sens Push->Bastion est intentionnel : le Bastion ne peut jamais "entrer" sur le serveur de lui-même, ce qui réduit la surface d'attaque.
```bash
# Génération d'une paire de clés SSH Ed25519 pour les transferts SCP automatiques sans mot de passe
# Ed25519 est l'algorithme moderne recommandé (plus sécurisé et performant que RSA 4096)
ssh-keygen -t ed25519 -C "backup-airbus-atelier"
# Résultat attendu : Génération de ~/.ssh/id_ed25519 (privée) et ~/.ssh/id_ed25519.pub (publique)

# Dépôt de la clé publique sur le Bastion Admin pour autoriser les connexions SCP sans mot de passe
ssh-copy-id -i ~/.ssh/id_ed25519.pub admin_tssr@172.16.10.50
# Résultat attendu : "Number of key(s) added: 1"

# Test de la connexion sans mot de passe (validation de l'autorisation)
ssh admin_tssr@172.16.10.50
# Résultat attendu : Connexion directe sans prompt de mot de passe

# Création et édition du script de sauvegarde
nano /usr/local/bin/backup.sh
chmod +x /usr/local/bin/backup.sh

# Création du répertoire local de staging pour les archives temporaires
mkdir -p /var/backup_local

# Test manuel du script complet
/usr/local/bin/backup.sh

# Vérification dans les logs syslog que l'exécution s'est bien déroulée
tail -n 20 /var/log/syslog | grep backup_script
# Résultat attendu : Lignes avec [backup_script] indiquant les étapes (archive, chiffrement, SCP)

# Planification automatique : exécution chaque nuit à 02h30
sudo crontab -e
# Ligne à ajouter : 30 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

---

### E.3 — Poste Bastion Admin (`POSTE-ADMIN-01` — `172.16.10.50` — Debian 12)

**Rôle :** Point d'administration central. Seul hôte autorisé par UFW à atteindre le port SSH 2022 du serveur. Réceptionne les archives chiffrées (backup) en provenance du serveur. Ce rôle de "Bastion" tient son nom du fait qu'il est le seul point d'entrée administrable vers l'infrastructure critique — à l'image d'un bastion militaire qui contrôle l'unique accès à une forteresse.
```bash
# Création du répertoire de réception des sauvegardes distantes
sudo mkdir -p /var/backup_central
sudo chown -R admin_tssr:admin_tssr /var/backup_central

# Vérification de la connectivité vers le serveur
ping -c 3 172.16.10.10
# Résultat attendu : 3 paquets transmis, 3 reçus (0% packet loss)

# Test de la connexion SSH vers le serveur (connexion légitime depuis le Bastion)
ssh admin_tssr@172.16.10.10
# Résultat attendu : Connexion SSH établie (si la clé est déployée) ou prompt de mot de passe

# Vérification de la réception des archives de sauvegarde
ls -lh /var/backup_central/
# Résultat attendu : Fichiers .tar.gz.enc et .sha256 correspondant aux exécutions du cron serveur

# Validation d'intégrité d'une archive reçue (contrôle d'intégrité anti-corruption)
cd /var/backup_central/
sha256sum -c backup_airbus_20260617_101501.tar.gz.enc.sha256
# Résultat attendu : backup_airbus_20260617_101501.tar.gz.enc: OK
```

---

### E.4 — Poste Client Technicien (`172.16.10.20` — Windows 10)

**Rôle :** Poste de consultation des fiches documentaires Airbus. Se connecte au portail HTTPS uniquement. Aucun accès SSH ou administratif vers l'infrastructure serveur.

**Configuration réseau statique (Panneau de configuration Windows) :**
- Adresse IP : `172.16.10.20`
- Masque de sous-réseau : `255.255.255.0`
- Passerelle par défaut : `172.16.10.254` (Routeur de Bordure)
- Serveur DNS préféré : `172.16.10.10` (Serveur Portail Airbus)

**Tests de validation depuis le Poste Client :**
```powershell
# Test de connectivité réseau vers le serveur
ping 172.16.10.10
# Résultat attendu : Réponse de 172.16.10.10 (TTL=64, temps <1ms)

# Test de résolution DNS interne (doit retourner l'IP du serveur, pas une IP externe)
nslookup portail.interne.airbus.lab
# Résultat attendu : Server: 172.16.10.10, Address: 172.16.10.10, Name: portail.interne.airbus.lab, Address: 172.16.10.10

# Test d'accès au portail HTTPS (navigateur Edge/Chrome)
# URL : https://portail.interne.airbus.lab
# Résultat attendu : Avertissement de certificat auto-signé -> Continuer -> Fenêtre de login HTTP Basic
# Saisir : technicien / [mot de passe défini avec htpasswd]
# Résultat attendu : Portail documentaire Airbus affiché

# Test de blocage : tentative de ping vers Internet (doit échouer si le cloisonnement est en place)
ping 8.8.8.8
# Résultat attendu en configuration sécurisée Phase 2 : "La requête a expiré" (timeout)
```

---

> **Récapitulatif de l'architecture VMware :**
> | Machine | Hostname | IP Fixe | OS | Adaptateur Réseau |
> |---|---|---|---|---|
> | Routeur de Bordure | routeur-bordure | 172.16.10.254 / WAN DHCP | Debian 12 | ens33 (WAN NAT) + ens34 (LAN) |
> | Serveur Portail | srv-portail-01 | 172.16.10.10 | Debian 12 | LAN Segment interne |
> | Bastion Admin | POSTE-ADMIN-01 | 172.16.10.50 | Debian 12 | LAN Segment interne |
> | Client Technicien | PC-TECHNICIEN | 172.16.10.20 | Windows 10 | LAN Segment interne |
