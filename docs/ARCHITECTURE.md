# Architecture

## Vue d'ensemble

Le rôle s'exécute sur le **contrôleur Ansible** (localhost). Il communique avec FreeIPA et Vault via le CLI/API, puis se connecte en SSH aux hôtes cibles uniquement pour le déploiement TLS.

```mermaid
flowchart TB
    subgraph controller [Contrôleur Ansible]
        ROLE[ipa_vault role]
    end

    subgraph external [Services externes]
        IPA[FreeIPA\nipa CLI + Kerberos]
        VAULT[HashiCorp Vault\nKV v2]
    end

    subgraph targets [Hôtes cibles]
        H1[web01]
        H2[web02]
    end

    ROLE -->|kinit / ipa cert-request| IPA
    ROLE -->|vault_read / vault_write| VAULT
    ROLE -->|delegate_to + become| H1
    ROLE -->|delegate_to + become| H2
```

## Couches fonctionnelles

| Couche | Fichiers | Responsabilité |
| --- | --- | --- |
| **Orchestration** | `main.yml`, `renew.yml` | Validation, auth Kerberos, routage par `ipa_action` |
| **Métier** | `create.yml`, `scan.yml`, `renew_single.yml` | Logique create / scan / renew unitaire |
| **Génération** | `generate.yml` | DNS, service FreeIPA, CSR, signature, stockage Vault |
| **Déploiement** | `deploy.yml` | Push TLS, validation OpenSSL, rollback, reload service |

## Flux par action

### Création

```mermaid
sequenceDiagram
    participant M as main.yml
    participant C as create.yml
    participant G as generate.yml
    participant D as deploy.yml
    participant IPA as FreeIPA
    participant V as Vault
    participant H as Hôte cible

    M->>M: kinit
    M->>C: ipa_action=create
    C->>V: vault_read (existence)
    C->>IPA: cert-find (existence)
    C->>G: include_tasks
    G->>IPA: dnsrecord-show, service-add, cert-request
    G->>V: vault_read (CA chains)
    G->>V: vault_write (cert + key)
    C->>D: loop hostsname
    D->>H: copy crt/key, verify, reload
    M->>M: kdestroy
```

### Renouvellement

```mermaid
flowchart LR
    A[renew.yml] --> B[scan.yml]
    B --> C{certs_to_renew}
    C -->|dry_run=false| D[renew_single.yml]
    D --> E[generate.yml]
    D --> F[deploy.yml]
    D --> G[cert-del optionnel]
```

### Scan

Le scan interroge FreeIPA (`ipa cert-find --status=VALID --raw`), parse les CN et dates d'expiration, déduplique par CN (conserve l'expiration la plus lointaine), puis filtre selon `renewal_threshold_days` ou `test_mode`.

## Convention FQDN

```
{cert_name}.{nom_ca}.{ipa_base_domain}
     │          │            │
     │          │            └── configurable (ipa_base_domain)
     │          └── 2e segment = gen_ca (ipa_allowed_cas)
     └── 1er segment = gen_cert_name
```

Cette convention est **implicite** dans `renew_single.yml` qui dérive `gen_ca` depuis le 2e segment du FQDN. Si votre schéma de nommage diffère, adaptez `ipa_base_domain` et la structure des CN, ou modifiez la logique de dérivation.

## Modèle de sécurité (résumé)

| Zone | Traitement |
| --- | --- |
| Clés privées | `no_log: true`, stockage Vault chiffré, fichiers `/tmp` supprimés |
| Auth Kerberos | `kinit`/`kdestroy` dans un bloc `always` |
| Déploiement | Rollback automatique en cas d'échec de validation |
| Secrets en transit | SSH vers hôtes cibles, HTTPS vers Vault |

Détail : [SECURITY.md](SECURITY.md).

## Décisions de conception

### Pourquoi localhost + delegate_to ?

Le client `ipa` et le ticket Kerberos vivent sur le contrôleur. Le déploiement cible les hôtes via SSH sans exiger le client FreeIPA sur chaque serveur.

### Pourquoi Vault comme source de vérité au renouvellement ?

Lors du renouvellement, les métadonnées (`hosts`, `service`, `san_*`, `renew`) sont relues depuis Vault. FreeIPA ne porte pas ces informations opérationnelles.

### Pourquoi des variables configurables plutôt que du code en dur ?

Le rôle est publié en open source : domaine, profils CA, chemins TLS et identité CSR varient selon l'organisation. Toute spécificité se configure via `group_vars` (voir [CONFIGURATION.md](CONFIGURATION.md)).

### Profils FreeIPA

Le mapping `ipa_ca_profiles` isole la connaissance des profils `--profile-id` du code des tâches. Le fallback `ipa_ca_profile_default` couvre les CA non listées explicitement.

## Limitations connues

| Limitation | Contournement |
| --- | --- |
| FQDN à 3+ segments avec CA non en 2e position | Adapter la convention de nommage ou `renew_single.yml` |
| Sortie `ipa` en français ou anglais | Regex bilingues (Numéro de série / Serial number) |
| Rechargement service générique | `service: reloaded` — adapter si votre service ne supporte pas reload |
| Clés EC (courbe elliptique) | Le rôle génère des clés RSA uniquement |

Voir aussi [PREREQUISITES.md](PREREQUISITES.md).
