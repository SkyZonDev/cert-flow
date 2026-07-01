# CertFlow — Rôle Ansible PKI (FreeIPA & HashiCorp Vault)

Rôle Ansible **modulaire et générique** pour le cycle de vie des certificats TLS internes : émission via FreeIPA, stockage centralisé dans HashiCorp Vault, déploiement optionnel sur les hôtes cibles, et renouvellement automatisé avant expiration.

| Champ | Valeur |
| --- | --- |
| **Domaine** | Sécurité / Infrastructure / PKI |
| **Référentiels** | FreeIPA (CA), HashiCorp Vault (stockage secrets) |
| **Version** | 1.0 |
| **Statut** | Développement |
| **Licence** | MIT |

## Ce que fait le rôle

- **Création** (`ipa_action: create`) — génère un certificat signé par FreeIPA, le stocke dans Vault, le déploie en option sur les hôtes cibles.
- **Renouvellement** (`ipa_action: renew`) — scanne les certificats proches de l'expiration, les régénère et les redéploie.
- **Scan** (`ipa_action: scan`) — identifie les certificats éligibles au renouvellement sans action de régénération.

| Problème | Solution |
| --- | --- |
| Renouvellement manuel | Scan automatisé avec seuil configurable (`renewal_threshold_days`) |
| Dispersion des certificats | Centralisation dans Vault (`{{ vault_cert_path_prefix }}/<fqdn>`) |
| Clés privées exposées | Chiffrement Vault, `no_log: true`, fichiers `/tmp` supprimés après usage |
| Multi-CA / profils distincts | Mapping configurable via `ipa_ca_profiles` |
| Déploiement multi-hôtes | Boucle avec `delegate_to` et rollback automatique |

## Démarrage rapide

### 1. Installer le rôle et les collections

```bash
ansible-galaxy collection install -r requirements.yml

# Depuis GitHub (exemple)
ansible-galaxy install git+https://github.com/<user>/ansible-role-ipa-vault.git,main
```

### 2. Configurer votre environnement

Le rôle est livré avec des **valeurs d'exemple neutres** dans `defaults/main.yml`. Surchargez-les dans `group_vars/`, des extra-vars ou Semaphore — ne modifiez pas le rôle directement.

Un modèle complet est disponible dans [`examples/group_vars.example.yml`](examples/group_vars.example.yml).

Variables **obligatoires** (validées au démarrage) :

| Variable | Description |
| --- | --- |
| `ipa_base_domain` | Suffixe DNS de base (`example.internal`) |
| `vault_api` | URL de l'API Vault |
| `vault_token` | Token Vault |
| `freeipa_principal` | Compte FreeIPA pour `kinit` |
| `freeipa_password` | Mot de passe FreeIPA |

### 3. Exécuter

```yaml
# playbook.yml
---
- hosts: localhost
  roles:
    - { role: ../ }
```

Dans Semaphore, la Task Template pointe vers ce fichier et les variables du rôle (`ipa_action`, `cert_name`, `nom_ca`, `hostsname`, `service`...) sont passées via les **Survey Variables** ou les **Extra Variables** de la template — pas via `--extra-vars` en CLI. Concrètement :

1. Créer un projet Semaphore pointant sur ce dépôt Git
2. Créer une Task Template avec :
   - **Playbook** : `tests/playbook.yml`
   - **Inventaire** : `localhost` (le rôle s'exécute sur le contrôleur, il ne se connecte aux hôtes cibles que pour le déploiement via `delegate_to`)
   - **Survey Variables** : une entrée par variable du rôle que vous voulez exposer (voir [docs/VARIABLES.md](docs/VARIABLES.md) pour la liste complète)
3. Lancer la template avec les valeurs souhaitées (ex : `ipa_action=create`, `cert_name=portail`, `nom_ca=prod`...)

## Convention de nommage FQDN

```
{cert_name}.{nom_ca}.{ipa_base_domain}
```

Exemple avec `ipa_base_domain: example.internal` :

```
portail.prod.example.internal
│        │    └── ipa_base_domain
│        └── nom_ca (doit être dans ipa_allowed_cas)
└── cert_name
```

## Structure du dépôt

```
cert-flow/
├── README.md
├── requirements.yml          # collections Ansible requises
├── playbook.yml              # playbook minimal (dev local)
├── defaults/main.yml         # variables par défaut (génériques)
├── meta/main.yml             # métadonnées Galaxy
├── examples/
│   └── group_vars.example.yml
├── tasks/
│   ├── main.yml              # validation, auth Kerberos, routage
│   ├── create.yml            # flux de création
│   ├── generate.yml          # clé/CSR, signature, stockage Vault
│   ├── deploy.yml            # déploiement SSH sur hôtes cibles
│   ├── scan.yml              # scan des certificats éligibles
│   ├── renew.yml             # orchestration du renouvellement
│   └── renew_single.yml      # renouvellement unitaire
└── docs/
    ├── ARCHITECTURE.md
    ├── CONFIGURATION.md      # adapter le rôle à votre PKI
    ├── TASKS.md
    ├── VARIABLES.md
    ├── USAGE.md
    ├── SECURITY.md
    └── PREREQUISITES.md
```

## Documentation

| Document | Contenu |
| --- | --- |
| [docs/CONFIGURATION.md](docs/CONFIGURATION.md) | Guide pratique : domaine, CA, profils FreeIPA, chemins Vault et déploiement |
| [docs/VARIABLES.md](docs/VARIABLES.md) | Référentiel complet des variables et modèle de données Vault |
| [docs/USAGE.md](docs/USAGE.md) | Cas d'usage et exemples d'invocation |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Architecture, flux de données, décisions de conception |
| [docs/TASKS.md](docs/TASKS.md) | Détail tâche par tâche de chaque fichier |
| [docs/SECURITY.md](docs/SECURITY.md) | Gestion des secrets, matrice `no_log` |
| [docs/PREREQUISITES.md](docs/PREREQUISITES.md) | Prérequis infra, collections, limitations |

## Prérequis rapides

- Client FreeIPA (`ipa`), `kinit`/`kdestroy`, module `expect` sur le contrôleur
- Collections `community.hashi_vault` et `community.crypto` (voir `requirements.yml`)
- Accès réseau à FreeIPA et Vault

Détail complet : [docs/PREREQUISITES.md](docs/PREREQUISITES.md).

## Licence

Ce projet est distribué sous [licence MIT](LICENSE).