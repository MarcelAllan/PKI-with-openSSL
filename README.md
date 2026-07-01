# Public Key Infrastructure (PKI) - Lab Architecture

Ce dépôt contient l'architecture et la configuration d'une infrastructure de clés publiques (PKI) complète à deux niveaux (Two-Tier PKI), conçue pour la gestion sécurisée des certificats.

## 📁 Structure du Projet

L'arborescence générale du projet est organisée comme suit :

* **`root-ca/`** : Autorité de Certification Racine (Root CA). Gère la confiance globale de l'infrastructure.
* **`signing-ca/`** : Autorité de Certification Intermédiaire (Signing CA). Utilisée pour la signature des certificats finaux (serveurs, clients, VPN).
* **`etc/`** : Fichiers de configuration OpenSSL (`openssl.cnf`) pour chaque niveau d'autorité.
* **`certs/`** : Certificats émis et stockés par la PKI.
* **`crl/`** : Listes de révocation de certificats (Certificate Revocation Lists).
* **`images/`** : Captures d'écran et diagrammes illustrant le déploiement et les validations de la PKI.

### 🌳 Arborescence détaillée des fichiers

```text
/ (Racine du dépôt)
├── pki.zip
├── ca/
│   ├── root-ca.crt
│   ├── root-ca.csr
│   ├── signing-ca.crt
│   ├── signing-ca.csr
│   ├── root-ca/
│   │   ├── 1737C5A998DE6D0AD978B7771E52E4E1D202700E.pem
│   │   ├── 2B06210A9C675E07EBBC341931B4CF05248C5B9F.pem
│   │   ├── db/
│   │   │   ├── root-ca.crl.srl
│   │   │   ├── root-ca.crt.srl
│   │   │   ├── root-ca.db
│   │   │   └── root-ca.db.attr
│   │   └── private/
│   │       └── root-ca.key
│   └── signing-ca/
│       ├── 042A0E0BD90340332288C27EE795C6A5120E0E4E.pem
│       ├── 750D036D66AC0A2230D627622F449FFEDCF9074B.pem
│       ├── db/
│       │   ├── signing-ca.crl.srl
│       │   ├── signing-ca.crt.srl
│       │   ├── signing-ca.db
│       │   └── signing-ca.db.attr
│       └── private/
│           └── signing-ca.key
├── certs/
│   ├── fred.crt
│   ├── fred.csr
│   ├── fred.key
│   ├── simple-org.crt
│   ├── simple-org.csr
│   └── simple-org.key
├── crl/
│   └── signing-ca.crl
├── etc/
│   ├── email.conf
│   ├── root-ca.conf
│   ├── server.conf
│   └── signing-ca.conf
└── livrables/
    ├── projetFinalCRYPTO.pdf
    └── rapportCryptoOpenssl.pdf

🛠️ Architecture de la PKI
La PKI repose sur un modèle de confiance hiérarchique à deux niveaux afin d'isoler la clé racine des entités finales :

```Plaintext
[ Offline Root CA ]
               │
               ▼
       [ Subordinate / Signing CA ]
               │
       ┌───────┴───────┐
       ▼               ▼
[ Server Certs ] [ Client Certs ]

- Root CA (Autorité Racine) : Destinée à rester hors ligne (offline) en production pour garantir une sécurité maximale. Elle signe uniquement le certificat de la CA intermédiaire.
- Signing CA (Autorité Émettrice) : Autorité en ligne chargée de valider les demandes de signature de certificat (CSR) et de délivrer les certificats applicatifs.

🚀 Guide d'Utilisation Rapide
1. Initialisation de la structure
S'assurer que les répertoires et les fichiers de base (comme index.txt et serial) sont correctement initialisés.

2. Génération d'une CSR (Demande de Signature)
Pour générer une clé privée et une demande de certificat pour un service :
```bash
openssl req -config etc/openssl.cnf -new -nodes -keyout private/server.key -out csr/server.csr

3. Signature du Certificat par la Signing CA
Pour signer la demande avec l'autorité intermédiaire :
```bash
openssl ca -config etc/openssl.cnf -extensions server_cert -days 375 -notext -md sha256 -in csr/server.csr -out certs/server.crt

4. Vérification de la Chaîne de Confiance
Pour valider qu'un certificat applicatif remonte correctement jusqu'à la Root CA :
openssl verify -CAfile certs/ca.crt certs/server.crt
Une fois que tu auras enregistré ce fichier sous le nom `README.md` à la racine de ton dossier `D:\crypto\PKI-with-openSSL`, tu pourras publier la mise à jour sur GitHub en exécutant ces trois commandes dans ton terminal :

```bash
git add README.md
git commit -m "Ajout du fichier README.md"
git push
