# Tâches

Description des fichiers de tâches et de leur enchaînement.

## main.yml — Point d'entrée

| Tâche | Module | Description |
| --- | --- | --- |
| Valider les variables d'authentification requises | `assert` | Vérifie `vault_api`, `vault_token`, `freeipa_principal`, `freeipa_password`, `ipa_base_domain` |
| Authentification Kerberos (kinit) | `expect` | Obtient un ticket Kerberos (`no_log`) |
| Routage vers l'action demandée | `include_tasks` | Branche sur `create.yml`, `renew.yml` ou `scan.yml` selon `ipa_action` |
| Détruire le ticket Kerberos (kdestroy) | `command` | Bloc `always` — nettoie le ticket même en cas d'erreur |

---

## create.yml — Flux de création

| Tâche | Description |
| --- | --- |
| Valider les variables requises | `nom_ca ∈ ipa_allowed_cas`, `hostsname` et `cert_name` non vides |
| Initialiser les variables du certificat cible | Calcule `gen_fqdn`, `gen_domain`, `vault_base_data` |
| Vérifier si l'entrée Vault existe déjà | `vault_read` sur `{{ vault_cert_path_prefix }}/{{ gen_fqdn }}` |
| Arrêt / Avertissement Vault existant | Fail ou warning selon `force_create` |
| Vérifier certificat FreeIPA existant | `ipa cert-find --status=VALID --subject=<fqdn>` |
| Arrêt si certificat valide existe | Fail sauf `force_create` |
| Générer le certificat | `include_tasks: generate.yml` |
| Déployer le certificat | `include_tasks: deploy.yml` en boucle sur `hostsname` si `deploy_cert` |
| Avertissement certificats existants | Message de migration manuelle si `force_create` |

---

## generate.yml — Génération et stockage

**Prérequis** : `gen_fqdn`, `gen_domain`, `gen_cert_name`, `gen_ca`, `vault_base_data`

| Tâche | Description |
| --- | --- |
| Initialiser les chemins temporaires | `/tmp/<fqdn>.{key,csr,crt}`, `ipa_service_principal`, `ipa_cert_profile` |
| Vérifier enregistrement DNS | `ipa dnsrecord-show <gen_domain> <gen_cert_name>` — fail si rc=2 |
| Vérifier / créer service FreeIPA | `ipa service-find` puis `service-add` si absent |
| Générer la clé privée | `openssl_privatekey` (taille `openssl_key_size`) |
| Construire la liste des SAN | FQDN + optionnel localhost + `san_dns` / `san_ip` |
| Générer le CSR | `openssl_csr` avec `csr_subject` |
| Soumettre le CSR à FreeIPA | `ipa cert-request` avec profil depuis `ipa_ca_profiles` |
| Extraire l'ID du certificat | Regex numéro de série (FR/EN) |
| Attendre la signature et exporter | `ipa cert-show` avec retry (10×5s) |
| Lire certificat et clé | `slurp` (`no_log`) |
| Récupérer la CA root depuis Vault | `vault_read` sur `vault_ca_path` |
| Isoler la chaîne CA | Clés `vault_ca_root_key` et `vault_ca_chain_key_prefix + gen_ca` |
| Concaténer certificat + chaîne | `full_cert_content`, `full_key_content` (`no_log`) |
| Pousser dans Vault | `vault_write` avec métadonnées + crt/key (`no_log`) |
| Nettoyer fichiers temporaires | Suppression csr/crt/key dans `/tmp` |

---

## deploy.yml — Déploiement SSH

**Prérequis** : `target_host`, `gen_cert_name`, `gen_domain`, `full_cert_content`, `full_key_content`, `gen_ca`

| Tâche | Description |
| --- | --- |
| Définir chemins de déploiement | Sous `tls_deploy_base_path/<service>/` |
| Créer répertoire TLS | Permissions `tls_dir_mode` |
| Déposer certificat / clé | `copy` avec backup |
| Valider certificat x509 | `openssl x509 -noout` |
| Vérifier non-expiration | `openssl x509 -checkend 0` |
| Valider clé privée | `openssl rsa -check` (`no_log`) |
| Vérifier correspondance cert/key | Comparaison modulus MD5 (`no_log`) |
| Vérifier chaîne de confiance | `openssl verify` contre bundle CA temporaire |
| Vérifier permissions clé | `stat` + assert mode/propriétaire |
| Recharger service | `service: reloaded` si `service` défini |

**Rescue (rollback)** :

- Restaure les backups `.crt` / `.key` ou supprime les fichiers créés
- Nettoie les fichiers backup temporaires
- Propage l'échec avec message explicite

Exécution : `delegate_to: <target_host>[.<host_domain_suffix>]`, `become: true`

---

## scan.yml — Scan des certificats

| Tâche | Description |
| --- | --- |
| Valider target_ca | Doit être dans `ipa_allowed_cas` si défini |
| Collecter facts date_time | Requis pour `ansible_date_time.epoch` |
| Court-circuiter si target_fqdn | `certs_to_renew = [target_fqdn]` |
| Récupérer certificats valides | `ipa cert-find --raw`, filtre optionnel par CA + domaine |
| Extraire CN et expiration | Parsing regex sur stdout |
| Dédupliquer par CN | Conserve le certificat avec expiration la plus lointaine |
| Calculer limites temporelles | `renewal_limit`, `test_limit` en epoch |
| Identifier certificats éligibles | Filtre par seuil ou mode test + CA reconnue |
| Afficher résultat | `debug: certs_to_renew` |

---

## renew.yml — Orchestration renouvellement

| Tâche | Description |
| --- | --- |
| Scanner les certificats éligibles | `include_tasks: scan.yml` |
| Traiter chaque certificat | `include_tasks: renew_single.yml` si `dry_run: false` |

---

## renew_single.yml — Renouvellement unitaire

| Tâche | Description |
| --- | --- |
| Dériver variables depuis FQDN | Split FQDN → `gen_cert_name`, `gen_ca`, `gen_domain` |
| Récupérer informations Vault | `vault_read` métadonnées + crt/key existants |
| Isoler variables Vault | `hosts`, `service`, `renew` flag |
| Bloc renouvellement | Exécuté si `renew: true` dans Vault |
| → Génération | `include_tasks: generate.yml` |
| → Déploiement | `include_tasks: deploy.yml` si `allow_deploy` |
| → Nettoyage anciens certs | `ipa cert-del` si `remove_old_certs` (sauf certificat courant) |

---

## Graphe d'inclusion

```
main.yml
├── create.yml ──→ generate.yml
│              └──→ deploy.yml (× N hôtes)
├── renew.yml ──→ scan.yml
│             └──→ renew_single.yml (× N FQDN)
│                      ├── generate.yml
│                      └── deploy.yml (× N hôtes)
└── scan.yml
```
