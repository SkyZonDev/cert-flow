# Sécurité

Principes de sécurité appliqués par le rôle et bonnes pratiques pour son utilisation.

## Gestion des secrets

| Secret | Stockage recommandé | Dans le rôle |
| --- | --- | --- |
| `vault_token` | Fichier restreint, variable chiffrée Ansible Vault, Semaphore Key Store | Jamais en clair dans Git |
| `freeipa_password` | Ansible Vault, lookup HashiCorp Vault | `no_log: true` sur kinit |
| Clé privée TLS | HashiCorp Vault KV v2 | `no_log` sur slurp, vault_write, deploy |
| Certificats | Vault + fichiers hôtes (0644) | Chaîne publique, pas de restriction `no_log` |

### Ne pas commiter

- Tokens Vault, mots de passe FreeIPA
- Fichiers `group_vars/` non chiffrés contenant des secrets
- Clés privées ou dumps PEM

Utilisez [`examples/group_vars.example.yml`](../examples/group_vars.example.yml) comme modèle **sans valeurs réelles**.

## Matrice `no_log`

| Fichier | Tâche | `no_log` |
| --- | --- | --- |
| `main.yml` | Authentification Kerberos (kinit) | oui |
| `generate.yml` | Lire certificat et clé (slurp) | oui |
| `generate.yml` | Isoler la chaîne CA | oui |
| `generate.yml` | Concaténer certificat + clé | oui |
| `generate.yml` | Pousser dans Vault | oui |
| `deploy.yml` | Déposer la clé privée | oui |
| `deploy.yml` | Valider clé privée (openssl rsa) | oui |
| `deploy.yml` | Vérifier correspondance cert/key | oui |
| `deploy.yml` | Rollback clé privée | oui |

Les tâches `debug` en cas d'échec de déploiement n'affichent **pas** le contenu des clés.

## Fichiers temporaires

| Emplacement | Contenu | Durée de vie |
| --- | --- | --- |
| `/tmp/<fqdn>.key` | Clé privée (contrôleur) | Supprimé en fin de `generate.yml` |
| `/tmp/<fqdn>.csr` | CSR | Supprimé en fin de `generate.yml` |
| `/tmp/<fqdn>.crt` | Certificat signé | Supprimé en fin de `generate.yml` |
| `/tmp/<ca>.ca.pem` | Bundle CA (hôte cible) | Supprimé après vérification OpenSSL |

## Authentification Kerberos

- Ticket obtenu via `kinit` au début de l'exécution
- Détruit via `kdestroy` dans un bloc `always`, même si le playbook échoue
- Le mot de passe n'apparaît pas dans les logs grâce à `no_log: true`

## Déploiement TLS

| Mesure | Détail |
| --- | --- |
| Permissions clé | `0640`, propriétaire `tls_key_owner` (défaut `root`) — vérifié par assert |
| Backup | `copy: backup: true` avant remplacement |
| Rollback | Restauration automatique en cas d'échec de validation |
| Validation | x509 valide, non expiré, modulus cert/key, chaîne CA |

## HashiCorp Vault

- Moteur KV v2 attendu (`path` avec `/data/` pour les modules `community.hashi_vault`)
- Le token doit avoir accès en lecture/écriture sur `vault_cert_path_prefix/*` et lecture sur `vault_ca_path`
- Appliquez des policies Vault restrictives par chemin

Exemple de policy minimale :

```hcl
path "certs/data/*" {
  capabilities = ["create", "read", "update"]
}

path "certs/data/ca" {
  capabilities = ["read"]
}
```

## Recommandations opérationnelles

1. **Principe du moindre privilège** — compte FreeIPA dédié à l'émission de certificats, token Vault scoped
2. **Rotation des tokens** — ne pas utiliser de root token Vault en production
3. **Audit Vault** — activer l'audit log sur les chemins `certs/`
4. **Inventaire SSH** — accès `become` limité aux hôtes de déploiement
5. **Semaphore** — stocker les secrets dans le Key Store, pas dans les Survey Variables visibles

## Limitations

- `no_log` masque les logs Ansible mais pas les processus système (`ipa`, `openssl`) si le contrôleur a un logging externe activé
- Les backups créés par `copy: backup: true` sur les hôtes cibles contiennent d'anciennes clés — nettoyés par le rollback en cas d'échec, mais persistent en cas de succès (comportement Ansible standard)
