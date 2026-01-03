# o2Cloud User Manager

Application web professionnelle de création et gestion d'utilisateurs Active Directory avec interface moderne et système de permissions basé sur les groupes AD.

![PHP](https://img.shields.io/badge/PHP-8.0%2B-blue?logo=php&logoColor=white)
![Composer](https://img.shields.io/badge/Composer-Dependency_Manager-885630?logo=composer)
![LDAP](https://img.shields.io/badge/LDAP-Active_Directory-blue?logo=microsoft&logoColor=white)
![LDAPS](https://img.shields.io/badge/LDAPS-Secure-green?logo=letsencrypt&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.x-38BDF8?logo=tailwindcss&logoColor=white)
![Font Awesome](https://img.shields.io/badge/Font_Awesome-7.x-528DD7?logo=fontawesome&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-Compatible-D22128?logo=apache)
![Nginx](https://img.shields.io/badge/Nginx-Compatible-009639?logo=nginx)
![License](https://img.shields.io/badge/License-MIT-green)

![Screen](https://usermanager.o2cloud.fr/logo.png)

## 🚀 Fonctionnalités

- ✨ Interface moderne avec mode clair/sombre (détection automatique du système)
- 🔐 Authentification sécurisée via Active Directory
- 👥 Contrôle d'accès basé sur les groupes AD
- 🆕 Création d'utilisateurs Active Directory avec validation complète
- 📋 Attribution automatique ou manuelle de groupes AD
- 🎨 Design responsive avec TailwindCSS
- 📱 Compatible mobile, tablette et desktop
- 🔧 Installation simple via interface web
- 🌐 Support multilingue (français/anglais)
- 📊 Génération automatique de noms d'utilisateur
- 🔑 Génération de mots de passe sécurisés
- 📧 Validation des adresses email
- 🏢 Configuration flexible des OU (Organizational Units)

## 📋 Prérequis

- PHP 8.0 ou supérieur
- Extension PHP LDAP (`php-ldap`)
- Extension PHP OpenSSL (`php-openssl`)
- Composer
- Serveur web (Apache/Nginx)
- Accès à un serveur Active Directory
- Certificat SSL (recommandé pour la production)
- Compte de service AD avec permissions de création d'utilisateurs

## 🛠️ Installation

### 1. Cloner le repository

```bash
git clone https://github.com/o2Cloud-fr/o2Cloud-User-Manager.git
cd o2Cloud-User-Manager
```

### 2. Installer les dépendances

```bash
composer install
```

### 3. Configuration des certificats SSL pour LDAPS (Windows/XAMPP)

Pour permettre à PHP de se connecter en LDAPS (port 636) à Active Directory, vous devez configurer le certificat de votre autorité de certification.

#### Étape 1 : Exporter le certificat CA depuis Active Directory

**Sur le contrôleur de domaine Windows, ouvrez PowerShell en administrateur :**

```powershell
# Créer le dossier temporaire
New-Item -Path "C:\temp" -ItemType Directory -Force

# Exporter le certificat CA
$caName = "Votre-CA-Name"  # Ex: contoso-DC-CA
$cert = Get-ChildItem -Path "Cert:\LocalMachine\Root" | Where-Object {$_.Subject -match $caName}

if ($cert) {
    # Export en format Base64 (PEM)
    $base64 = [System.Convert]::ToBase64String($cert.RawData)
    
    # Créer le fichier PEM
    $pem = "-----BEGIN CERTIFICATE-----`r`n"
    for ($i = 0; $i -lt $base64.Length; $i += 64) {
        $len = [Math]::Min(64, $base64.Length - $i)
        $pem += $base64.Substring($i, $len) + "`r`n"
    }
    $pem += "-----END CERTIFICATE-----`r`n"
    
    # Sauvegarder
    [System.IO.File]::WriteAllText("C:\temp\ca-cert.pem", $pem)
    
    Write-Host "✓ Certificat exporté dans C:\temp\ca-cert.pem" -ForegroundColor Green
} else {
    Write-Host "✗ Certificat CA introuvable" -ForegroundColor Red
}
```

#### Étape 2 : Installer le certificat dans XAMPP/PHP

**Sur le serveur web Windows (XAMPP) :**

```cmd
REM Créer le dossier de configuration OpenLDAP
mkdir C:\openldap\sysconf

REM Copier le certificat (transférez d'abord le fichier depuis le DC)
copy C:\temp\ca-cert.pem C:\openldap\sysconf\cacert.pem

REM Créer le fichier de configuration
notepad C:\openldap\sysconf\ldap.conf
```

**Contenu du fichier `C:\openldap\sysconf\ldap.conf` :**

```ini
# Configuration OpenLDAP pour XAMPP
# Certificat de l'autorité de certification
TLS_CACERT C:/openldap/sysconf/cacert.pem

# Niveau de vérification du certificat
TLS_REQCERT demand

# Protocole TLS minimum
TLS_PROTOCOL_MIN 3.1
```

### 4. Configuration du serveur web

#### Apache

Créer un VirtualHost :

```apache
<VirtualHost *:443>
    ServerName users.exemple.com
    DocumentRoot /var/www/o2Cloud-User-Manager/public
    
    <Directory /var/www/o2Cloud-User-Manager/public>
        AllowOverride All
        Require all granted
    </Directory>
    
    SSLEngine on
    SSLCertificateFile /path/to/certificate.crt
    SSLCertificateKeyFile /path/to/private.key
</VirtualHost>
```

#### Nginx

```nginx
server {
    listen 443 ssl;
    server_name users.exemple.com;
    root /var/www/o2Cloud-User-Manager/public;
    
    ssl_certificate /path/to/certificate.crt;
    ssl_certificate_key /path/to/private.key;
    
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
    
    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

### 5. Permissions des fichiers

```bash
# Linux
chmod 755 /var/www/o2Cloud-User-Manager
chmod 755 /var/www/o2Cloud-User-Manager/public
chmod 644 /var/www/o2Cloud-User-Manager/public/index.php
chmod 775 /var/www/o2Cloud-User-Manager/config
chown www-data:www-data /var/www/o2Cloud-User-Manager/config
```

### 6. Installation via l'interface web

1. Accéder à `https://users.exemple.com/install.php`
2. Suivre l'assistant d'installation
3. Configurer les paramètres Active Directory :
   - **Serveur AD** : dc.contoso.com
   - **Port LDAP** : 636 (LDAPS recommandé) ou 389 (LDAP + STARTTLS)
   - **Base DN** : DC=contoso,DC=com
   - **Compte de service** : CN=Service Account,OU=Service Accounts,DC=contoso,DC=com
   - **Mot de passe du compte de service**
4. Configurer l'OU de destination des nouveaux utilisateurs
5. Configurer le groupe d'administration (qui peut créer des utilisateurs)
6. Configurer les groupes par défaut (attribution automatique)
7. Valider la configuration

L'assistant testera automatiquement la connexion à Active Directory.

## ⚙️ Configuration

### Structure de configuration

```php
return [
    'ad' => [
        'server' => 'dc.contoso.com',
        'port' => 636,
        'use_ssl' => true,
        'base_dn' => 'DC=contoso,DC=com',
        'service_account_dn' => 'CN=Service Account,OU=Service Accounts,DC=contoso,DC=com',
        'service_account_password' => 'VotreMotDePasseSecurise',
        'users_ou' => 'OU=Users,DC=contoso,DC=com', // OU où créer les nouveaux utilisateurs
    ],
    'security' => [
        'admin_group_enabled' => true,
        'admin_group_dn' => 'CN=User_Admins,OU=Security,OU=Grps,DC=contoso,DC=com',
        'session_timeout' => 900,
        'max_login_attempts' => 5,
    ],
    'user_creation' => [
        'default_groups' => [ // Groupes attribués automatiquement
            'CN=All_Users,OU=Security,OU=Grps,DC=contoso,DC=com',
            'CN=VPN_Access,OU=Security,OU=Grps,DC=contoso,DC=com',
        ],
        'available_groups' => [ // Groupes disponibles pour attribution manuelle
            'CN=Developers,OU=Grps,DC=contoso,DC=com' => 'Développeurs',
            'CN=Marketing,OU=Grps,DC=contoso,DC=com' => 'Marketing',
            'CN=Sales,OU=Grps,DC=contoso,DC=com' => 'Ventes',
        ],
        'username_format' => 'firstname.lastname', // ou 'flastname', 'firstnamel'
        'email_domain' => 'contoso.com',
        'require_manager' => false,
        'require_employee_number' => false,
    ],
    'password_policy' => [
        'min_length' => 12,
        'require_uppercase' => true,
        'require_lowercase' => true,
        'require_numbers' => true,
        'require_special_chars' => true,
        'must_change_at_next_logon' => true,
    ],
];
```

## 🔑 Configuration Active Directory

### Compte de service

Le compte de service doit avoir les permissions suivantes dans AD :

1. **Lecture** sur l'annuaire pour authentifier les utilisateurs
2. **Create User Objects** dans l'OU spécifiée
3. **Write All Properties** sur les objets utilisateurs créés
4. **Read Members** sur les groupes (admin et attribution)
5. **Write Members** sur les groupes pour l'attribution

### Délégation de contrôle

Pour déléguer les permissions au compte de service :

1. Ouvrir **Active Directory Users and Computers**
2. Clic droit sur l'OU où créer les utilisateurs → **Delegate Control**
3. Ajouter le compte de service
4. Sélectionner **Create, delete, and manage user accounts**
5. Dans les permissions avancées, ajouter :
   - Create User objects
   - Write all properties (sur User objects)
6. Pour chaque groupe à attribuer, ajouter la permission **Write Members**

### Groupe d'administration

Exemple de groupe AD pour le contrôle d'accès :

```
DN: CN=User_Admins,OU=Security,OU=Grps,DC=contoso,DC=com
Description: Utilisateurs autorisés à créer des comptes via le portail web
Type: Security Group - Global
Membres: Ajouter les administrateurs autorisés
```

### Groupes par défaut

Exemple de groupes attribués automatiquement :

```
CN=All_Users,OU=Security,OU=Grps,DC=contoso,DC=com
CN=VPN_Access,OU=Security,OU=Grps,DC=contoso,DC=com
CN=Email_Access,OU=Security,OU=Grps,DC=contoso,DC=com
```

## 📝 Utilisation

### Création d'un utilisateur

1. Se connecter avec un compte membre du groupe admin
2. Remplir le formulaire de création :
   - Prénom et nom (obligatoires)
   - Nom d'utilisateur (généré automatiquement ou personnalisé)
   - Email (validé automatiquement)
   - Téléphone, département, titre (optionnels)
   - Manager (optionnel)
   - Groupes additionnels (sélection multiple)
3. Le mot de passe est généré automatiquement
4. L'utilisateur est créé avec les attributs et groupes configurés
5. Les informations de connexion sont affichées (à transmettre à l'utilisateur)

### Fonctionnalités avancées

- **Génération automatique du nom d'utilisateur** : basée sur le format configuré
- **Validation en temps réel** : email, nom d'utilisateur (unicité)
- **Recherche de manager** : recherche dynamique dans l'annuaire
- **Prévisualisation** : affichage des groupes et paramètres avant création
- **Historique** : journalisation de toutes les créations

## 🔒 Sécurité

### Bonnes pratiques implémentées

- ✅ Connexion LDAPS (LDAP over SSL) ou LDAP+STARTTLS
- ✅ Validation des certificats SSL/TLS
- ✅ Protection CSRF
- ✅ Validation des entrées utilisateur
- ✅ Politique de mots de passe forte
- ✅ Timeout de session
- ✅ Limitation des tentatives de connexion
- ✅ Logs des actions sensibles (création, modification)
- ✅ Vérification des permissions avant création
- ✅ Sanitisation des noms d'utilisateur et emails

### Recommandations

1. **Utiliser HTTPS** : Toujours déployer avec un certificat SSL/TLS valide
2. **Firewall** : Limiter l'accès aux ports LDAP/LDAPS uniquement depuis le serveur web
3. **Audit** : Surveiller les logs de création d'utilisateurs
4. **Backup** : Sauvegarder régulièrement la configuration
5. **Principe du moindre privilège** : Le compte de service ne doit avoir que les permissions nécessaires

## 📊 Structure du projet

```
o2Cloud-User-Manager/
├── composer.json
├── config/
│   ├── config.php           # Configuration générée
│   └── config.example.php   # Exemple de configuration
├── logs/
│   ├── access.log
│   ├── user_creation.log
│   └── errors.log
├── public/
│   ├── index.php           # Page principale
│   ├── install.php         # Assistant d'installation
│   ├── diagnostic.php      # Page de diagnostic
│   └── .htaccess
├── src/
│   ├── ADConnector.php     # Gestion connexion AD
│   ├── UserManager.php     # Logique création utilisateurs
│   └── Security.php        # Fonctions de sécurité
├── views/
│   ├── login.php
│   ├── create-user.php
│   └── install.php
└── README.md
```

## 🎨 Thème et personnalisation

L'application détecte automatiquement le thème du système (clair/sombre) et permet à l'utilisateur de basculer manuellement.

## 📝 Logs

Les logs sont stockés dans le répertoire `logs/` :

- `access.log` : Connexions et authentifications
- `user_creation.log` : Créations d'utilisateurs avec détails
- `errors.log` : Erreurs de l'application

## 🛠 Dépannage

### Erreur "Insufficient access rights"

**Cause** : Le compte de service n'a pas les permissions nécessaires.

**Solutions** :
1. Vérifier les permissions sur l'OU cible
2. Vérifier les permissions sur les groupes à attribuer
3. Utiliser la page de diagnostic pour tester

### Nom d'utilisateur déjà existant

**Cause** : Le nom généré existe déjà dans AD.

**Solutions** :
1. L'application ajoute automatiquement un suffixe numérique
2. Ou personnaliser manuellement le nom d'utilisateur

### Erreur d'attribution de groupe

**Cause** : Permissions insuffisantes sur le groupe.

**Solutions** :
1. Vérifier que le compte de service a "Write Members" sur le groupe
2. Vérifier que le DN du groupe est correct

## 📄 License

MIT License - Voir le fichier LICENSE pour plus de détails

## 👥 Support

Pour toute question ou problème :
- Ouvrir une issue sur GitHub
- Consulter la documentation
- Utiliser la page de diagnostic intégrée

## 🔄 Mises à jour

```bash
git pull origin main
composer update
```

Après une mise à jour, vérifiez le fichier `CHANGELOG.md` pour les éventuelles modifications de configuration nécessaires.

---

Développé avec ❤️ pour simplifier la gestion des utilisateurs Active Directory