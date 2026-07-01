# Configuration

Ce guide explique comment adapter le rôle à **votre** infrastructure sans modifier les fichiers du rôle. Toutes les valeurs ci-dessous se surchargent via `group_vars/`, `host_vars/`, extra-vars ou Semaphore Survey Variables.

## Principe

```
defaults/main.yml          →  valeurs génériques (example.internal)
        ↓ surcharge
group_vars/all.yml         →  votre environnement
        ↓ surcharge
extra-vars / Survey        →  paramètres par exécution (cert_name, ipa_action…)
```

Ne commitez **jamais** de secrets (`vault_token`, `freeipa_password`) dans Git. Utilisez Ansible Vault, Semaphore Key Store ou des lookups vers HashiCorp Vault.

## Checklist minimale

| Étape | Variable(s) | Action |
| --- | --- | --- |
| 1 | `ipa_base_domain`, `host_domain_suffix`, `ipa_realm` | Définir votre domaine DNS et realm Kerberos |
| 2 | `ipa_allowed_cas`, `ipa_ca_profiles` | Lister vos CA FreeIPA et leur profil `--profile-id` |
| 3 | `vault_api`, `vault_token` | Pointer vers votre instance Vault |
| 4 | `freeipa_principal`, `freeipa_password` | Identifiants FreeIPA (direct ou lookup Vault) |
| 5 | `csr_subject` | Identité organisationnelle du CSR |
| 6 | `tls_deploy_base_path` | Chemin de déploiement sur les hôtes cibles |
| 7 | `vault_cert_path_prefix`, `vault_ca_path` | Aligner avec votre arborescence Vault KV v2 |

## Domaine et inventaire

```yaml
# FQDN généré : {cert_name}.{nom_ca}.{ipa_base_domain}
ipa_base_domain: "example.internal"

# Suffixe ajouté à hostsname pour delegate_to (SSH)
# Vide si hostsname contient déjà le FQDN complet
host_domain_suffix: "example.internal"
```

| `hostsname` | `host_domain_suffix` | Cible SSH |
| --- | --- | --- |
| `web01` | `example.internal` | `web01.example.internal` |
| `web01.example.internal` | `""` (vide) | `web01.example.internal` |

## FreeIPA — CA et profils

```yaml
ipa_realm: "EXAMPLE.INTERNAL"
ipa_service_type: "HTTP"   # principal : HTTP/<fqdn>@<realm>

ipa_allowed_cas:
  - admin
  - prod
  - staging

ipa_ca_profiles:
  admin: caIPAserviceCert
  prod: caIPAserviceCert
  staging: caIPAserviceCert-staging

ipa_ca_profile_default: caIPAserviceCert  # fallback si CA absente du mapping
```

Pour lister vos profils disponibles :

```bash
ipa certprofile-find
```

> **Limitation** : le renouvellement dérive `gen_ca` comme **2ᵉ segment** du FQDN (`app.prod.example.internal` → `prod`). Votre convention `{cert}.{ca}.{domain}` doit respecter ce format.

## Authentification

### Identifiants en clair (dev / lab uniquement)

```yaml
vault_api: "https://vault.example.internal"
vault_token: "{{ lookup('file', '/etc/vault/token') }}"
freeipa_principal: "admin@EXAMPLE.INTERNAL"
freeipa_password: "{{ lookup('ansible.builtin.password', '/dev/null chars=ascii') }}"  # ne pas faire en prod
```

### Lookup HashiCorp Vault (recommandé)

```yaml
vault_api: "https://vault.example.internal"
vault_token: "{{ lookup('file', '/etc/vault/token') }}"
freeipa_principal: "{{ lookup('hashi_vault', 'secret=apps/freeipa:username token=' ~ vault_token ~ ' url=' ~ vault_api) }}"
freeipa_password: "{{ lookup('hashi_vault', 'secret=apps/freeipa:password token=' ~ vault_token ~ ' url=' ~ vault_api) }}"
```

## Chemins Vault

Le rôle utilise le moteur **KV v2**. Les chemins par défaut :

| Chemin | Contenu |
| --- | --- |
| `{{ vault_cert_path_prefix }}/<fqdn>` | Certificat, clé, métadonnées hôte |
| `{{ vault_ca_path }}` | Chaînes CA et root |

```yaml
vault_cert_path_prefix: "certs/data"
vault_ca_path: "certs/data/ca"
vault_ca_root_key: "ca_root"           # clé du certificat root dans le secret CA
vault_ca_chain_key_prefix: "ca_"      # chaîne intermédiaire : ca_<nom_ca>
```

Exemple de secret `certs/data/ca` :

```json
{
  "ca_root": "-----BEGIN CERTIFICATE-----\n...",
  "ca_prod": "-----BEGIN CERTIFICATE-----\n...",
  "ca_admin": "-----BEGIN CERTIFICATE-----\n..."
}
```

## Identité CSR

```yaml
csr_subject:
  organizational_unit_name: "IT"
  organization_name: "Example Organization"
  locality_name: "Paris"
  state_or_province_name: "Ile-de-France"
  country_name: "FR"

openssl_key_size: 4096
include_localhost_san: false   # ajoute localhost aux SAN si true
```

## Déploiement TLS

```yaml
tls_deploy_base_path: "/etc/pki/tls"
tls_default_service: "certs"     # sous-répertoire si service non défini
tls_default_group: "root"        # groupe propriétaire si service non défini
tls_dir_mode: "0755"
tls_cert_mode: "0644"
tls_key_mode: "0640"
tls_key_owner: "root"
```

Fichiers déployés sur l'hôte cible :

```
{tls_deploy_base_path}/{service}/{cert_name}.{nom_ca}.{ipa_base_domain}.crt
{tls_deploy_base_path}/{service}/{cert_name}.{nom_ca}.{ipa_base_domain}.crt.key
```

## Exemple complet

Voir [`examples/group_vars.example.yml`](../examples/group_vars.example.yml) pour un environnement multi-CA concret.
