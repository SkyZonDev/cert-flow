# Prérequis

## Contrôleur Ansible

| Composant | Version / détail |
| --- | --- |
| Ansible | ≥ 2.14 (voir `meta/main.yml`) |
| Python | 3.9+ recommandé |
| Collections | `community.hashi_vault`, `community.crypto` — voir [`requirements.yml`](../requirements.yml) |
| Client FreeIPA | `ipa` CLI installé et configuré (`/etc/ipa/default.conf`) |
| Kerberos | `kinit`, `kdestroy` |
| OpenSSL | CLI disponible (contrôleur et hôtes cibles) |
| Module expect | Fourni par la collection `ansible.builtin` (Ansible core) |

### Installation des collections

```bash
ansible-galaxy collection install -r requirements.yml
```

## FreeIPA

| Prérequis | Description |
| --- | --- |
| Accès réseau | Contrôleur joignable par le serveur FreeIPA (LDAP/Kerberos/HTTPS) |
| Compte de service | Principal avec droits d'émission de certificats et gestion DNS/services |
| Enregistrements DNS | L'enregistrement `{cert_name}` doit exister dans la zone `{nom_ca}.{ipa_base_domain}` |
| Profils certificat | Profils référencés dans `ipa_ca_profiles` doivent exister (`ipa certprofile-find`) |
| CA configurées | Chaque entrée de `ipa_allowed_cas` doit correspondre à une CA FreeIPA (`ipa ca-find`) |

## HashiCorp Vault

| Prérequis | Description |
| --- | --- |
| Moteur KV v2 | Chemins configurables via `vault_cert_path_prefix` et `vault_ca_path` |
| Token valide | Droits read/write sur les certificats, read sur le secret CA |
| Secret CA | Contient `ca_root` et les chaînes `ca_<nom_ca>` (voir [VARIABLES.md](VARIABLES.md)) |
| Connectivité HTTPS | `vault_api` accessible depuis le contrôleur |

## Hôtes cibles (déploiement)

| Prérequis | Description |
| --- | --- |
| SSH + become | Accès root ou sudo sans mot de passe depuis le contrôleur |
| OpenSSL | Pour validation post-déploiement |
| Répertoire TLS | Créé automatiquement sous `tls_deploy_base_path` |
| Service systemd | Optionnel — rechargé si `service` est défini |

## Matrice des CA (exemple par défaut)

Les CA par défaut dans `ipa_allowed_cas` sont des **exemples**. Adaptez-les à votre infra :

| CA (exemple) | Profil par défaut | Usage typique |
| --- | --- | --- |
| `admin` | `caIPAserviceCert` | Certificats administration |
| `prod` | `caIPAserviceCert` | Production |
| `hprod` | `caIPAserviceCert` | Pré-production |
| `services` | `SubCAservices` | Services applicatifs |

Configurez vos propres CA et profils dans `group_vars` — voir [CONFIGURATION.md](CONFIGURATION.md).

## Limitations connues

| # | Limitation | Impact |
| --- | --- | --- |
| 1 | Convention FQDN `{cert}.{ca}.{domain}` | Le renouvellement parse le 2e segment comme nom de CA |
| 2 | Clés RSA uniquement | Pas de support EC/Ed25519 |
| 3 | Principal HTTP fixe par défaut | Autres types via `ipa_service_type` |
| 4 | Sortie `ipa` FR/EN | Regex bilingues pour numéros de série |
| 5 | `service: reloaded` | Échoue silencieusement (`ignore_errors`) si le service ne supporte pas reload |
| 6 | Un seul realm | `ipa_realm` global, pas de multi-realm |
| 7 | Déploiement fichier | Pas de intégration native avec reverse proxy containers sans SSH |

## Vérification rapide

```bash
# FreeIPA
kinit admin@EXAMPLE.INTERNAL
ipa ping
ipa ca-find
ipa certprofile-find

# Vault
vault status
vault kv get certs/data/ca

# Ansible
ansible localhost -m ping
ansible-galaxy collection list | grep -E 'hashi_vault|crypto'
```

## Dépendances du rôle

Le rôle n'a **aucune dépendance** de rôle Ansible (`meta/main.yml`). Seules les collections listées dans `requirements.yml` sont requises.
