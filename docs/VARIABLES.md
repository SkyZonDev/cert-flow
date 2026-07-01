# Variables

Référentiel des variables du rôle. Les valeurs par défaut sont définies dans [`defaults/main.yml`](../defaults/main.yml).

## Légende

| Colonne | Signification |
| --- | --- |
| **Requis** | Validé par une assertion au démarrage ou dans le flux |
| **Défaut** | Valeur dans `defaults/main.yml` |

---

## Action et routage

| Variable | Type | Requis | Défaut | Description |
| --- | --- | --- | --- | --- |
| `ipa_action` | string | oui | `create` | Action : `create`, `renew` ou `scan` |

---

## Domaine et nommage

| Variable | Type | Requis | Défaut | Description |
| --- | --- | --- | --- | --- |
| `ipa_base_domain` | string | **oui** | `example.internal` | Suffixe DNS pour construire les FQDN |
| `host_domain_suffix` | string | non | `example.internal` | Suffixe inventaire pour `delegate_to`. Vide si hostname déjà FQDN |

**FQDN généré (create)** : `{{ cert_name }}.{{ nom_ca }}.{{ ipa_base_domain }}`

---

## FreeIPA

| Variable | Type | Requis | Défaut | Description |
| --- | --- | --- | --- | --- |
| `ipa_realm` | string | non | `EXAMPLE.INTERNAL` | Realm Kerberos FreeIPA |
| `ipa_allowed_cas` | list | oui (create/scan) | `[admin, prod, hprod, services]` | CA autorisées pour `nom_ca` et `target_ca` |
| `ipa_ca_profiles` | dict | non | voir defaults | Mapping `nom_ca` → `--profile-id` FreeIPA |
| `ipa_ca_profile_default` | string | non | `caIPAserviceCert` | Profil fallback si CA absente du mapping |
| `ipa_service_type` | string | non | `HTTP` | Type de principal service (`HTTP/<fqdn>@<realm>`) |

---

## Authentification

| Variable | Type | Requis | Défaut | Description |
| --- | --- | --- | --- | --- |
| `vault_api` | string | **oui** | `""` | URL de l'API HashiCorp Vault |
| `vault_token` | string | **oui** | `""` | Token d'authentification Vault |
| `freeipa_principal` | string | **oui** | `""` | Principal Kerberos pour `kinit` |
| `freeipa_password` | string | **oui** | `""` | Mot de passe FreeIPA (`no_log`) |

---

## Chemins Vault (KV v2)

| Variable | Type | Requis | Défaut | Description |
| --- | --- | --- | --- | --- |
| `vault_cert_path_prefix` | string | non | `certs/data` | Préfixe du chemin secret certificat |
| `vault_ca_path` | string | non | `certs/data/ca` | Chemin du secret contenant les chaînes CA |
| `vault_ca_root_key` | string | non | `ca_root` | Clé du certificat root dans le secret CA |
| `vault_ca_chain_key_prefix` | string | non | `ca_` | Préfixe des clés de chaîne intermédiaire (`ca_<nom_ca>`) |

---

## CSR et clé privée

| Variable | Type | Requis | Défaut | Description |
| --- | --- | --- | --- | --- |
| `openssl_key_size` | int | non | `4096` | Taille de la clé RSA |
| `include_localhost_san` | bool | non | `false` | Ajouter `localhost` aux SAN |
| `csr_subject` | dict | non | voir defaults | Champs DN du CSR (OU, O, L, ST, C) |

---

## Déploiement TLS

| Variable | Type | Requis | Défaut | Description |
| --- | --- | --- | --- | --- |
| `tls_deploy_base_path` | string | non | `/etc/pki/tls` | Répertoire racine de déploiement |
| `tls_default_service` | string | non | `certs` | Sous-répertoire si `service` vide |
| `tls_default_group` | string | non | `root` | Groupe propriétaire si `service` vide |
| `tls_dir_mode` | string | non | `0755` | Permissions du répertoire TLS |
| `tls_cert_mode` | string | non | `0644` | Permissions du fichier `.crt` |
| `tls_key_mode` | string | non | `0640` | Permissions du fichier `.key` |
| `tls_key_owner` | string | non | `root` | Propriétaire des fichiers TLS |

---

## Création (`ipa_action: create`)

| Variable | Type | Requis | Défaut | Description |
| --- | --- | --- | --- | --- |
| `cert_name` | string | **oui** | `""` | Nom court du certificat (1er segment FQDN) |
| `nom_ca` | string | **oui** | `""` | CA FreeIPA (2e segment FQDN, doit être dans `ipa_allowed_cas`) |
| `hostsname` | string | **oui** | `""` | Hôtes cibles, séparés par virgule |
| `service` | string | non | `""` | Nom du service systemd à recharger + sous-répertoire TLS |
| `san_dns` | string | non | `""` | SAN DNS supplémentaires, séparés par virgule |
| `san_ip` | string | non | `""` | SAN IP supplémentaires, séparés par virgule |
| `renew` | bool | non | `true` | Flag stocké dans Vault : éligible au renouvellement auto |
| `deploy_cert` | bool | non | `true` | Déployer sur les hôtes après génération |
| `force_create` | bool | non | `false` | Écraser une entrée Vault / certificat FreeIPA existant |

---

## Renouvellement et scan (`ipa_action: renew` ou `scan`)

| Variable | Type | Requis | Défaut | Description |
| --- | --- | --- | --- | --- |
| `renewal_threshold_days` | int | non | `14` | Jours avant expiration pour déclencher le renouvellement |
| `test_mode` | bool | non | `false` | Mode test : sélectionne les certs avec expiration > `test_threshold_days` |
| `test_threshold_days` | int | non | `730` | Seuil en mode test (certificats « jeunes ») |
| `allow_deploy` | bool | non | `true` | Renouveler sans déployer si `false` |
| `dry_run` | bool | non | `false` | Scan uniquement, pas de renouvellement (`renew` uniquement) |
| `target_ca` | string | non | `""` | Filtrer le scan par CA |
| `target_fqdn` | string | non | `""` | Forcer un FQDN unique (bypass scan FreeIPA) |
| `remove_old_certs` | bool | non | `false` | Supprimer les anciens certificats FreeIPA après renouvellement |
| `certs_to_renew` | list | non | `[]` | Liste remplie par le scan (sortie) |

---

## Modèle de données Vault

Secret à `{{ vault_cert_path_prefix }}/<fqdn>` :

| Clé | Type | Description |
| --- | --- | --- |
| `crt` | string (PEM) | Certificat serveur + chaîne intermédiaire |
| `key` | string (PEM) | Clé privée |
| `hosts` | string | Hôtes de déploiement (virgule-séparés) |
| `service` | string | Service systemd + sous-répertoire TLS |
| `san_dns` | string | SAN DNS enregistrés |
| `san_ip` | string | SAN IP enregistrés |
| `renew` | bool | `false` pour exclure du renouvellement automatique |

Secret à `{{ vault_ca_path }}` :

| Clé | Description |
| --- | --- |
| `{{ vault_ca_root_key }}` | Certificat root (PEM) |
| `{{ vault_ca_chain_key_prefix }}<nom_ca>` | Chaîne intermédiaire par CA (PEM) |

---

## Variables internes (set_fact)

Ces variables sont calculées par le rôle ; ne les définissez pas manuellement sauf cas avancé.

| Variable | Définie dans | Description |
| --- | --- | --- |
| `gen_fqdn` | create, renew_single | FQDN complet du certificat |
| `gen_domain` | create, renew_single | Zone DNS (`<nom_ca>.<ipa_base_domain>`) |
| `gen_cert_name` | create, renew_single | 1er segment du FQDN |
| `gen_ca` | create, renew_single | Nom de la CA FreeIPA |
| `vault_base_data` | create, renew_single | Métadonnées sans crt/key |
| `full_cert_content` | generate | PEM certificat + chaîne |
| `full_key_content` | generate | PEM clé privée |
| `current_cert_id` | generate | Numéro de série FreeIPA du certificat émis |
| `certs_to_renew` | scan | Liste des FQDN éligibles |
