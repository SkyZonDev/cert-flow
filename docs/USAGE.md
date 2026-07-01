# Cas d'usage

Exemples d'invocation via playbook, extra-vars ou Semaphore Survey Variables.

> Remplacez les valeurs d'exemple par votre configuration (voir [CONFIGURATION.md](CONFIGURATION.md)).

## Prérequis communs

Chaque scénario suppose que les variables d'authentification et de domaine sont déjà définies dans `group_vars/all.yml` :

```yaml
ipa_base_domain: "example.internal"
host_domain_suffix: "example.internal"
vault_api: "https://vault.example.internal"
vault_token: "{{ lookup('file', '/etc/vault/token') }}"
freeipa_principal: "certbot@EXAMPLE.INTERNAL"
freeipa_password: "{{ vault_freeipa_password }}"  # via Ansible Vault ou autre
```

---

## 1. Créer un certificat et le déployer

```yaml
ipa_action: create
cert_name: portail
nom_ca: prod
hostsname: web01,web02
service: nginx
san_dns: "portail.example.internal,www.portail.example.internal"
deploy_cert: true
```

**Résultat** : certificat `portail.prod.example.internal` généré, stocké dans Vault, déployé sur `web01` et `web02`, service `nginx` rechargé.

---

## 2. Créer un certificat sans déploiement

```yaml
ipa_action: create
cert_name: api
nom_ca: prod
hostsname: api01
deploy_cert: false
```

**Résultat** : génération + Vault uniquement. Utile pour validation avant mise en production.

---

## 3. Créer avec SAN IP

```yaml
ipa_action: create
cert_name: lb
nom_ca: prod
hostsname: lb01
san_ip: "10.0.1.50,10.0.1.51"
service: haproxy
```

---

## 4. Forcer la recréation d'un certificat existant

```yaml
ipa_action: create
cert_name: portail
nom_ca: prod
hostsname: web01
force_create: true
```

**Résultat** : écrase l'entrée Vault et émet un nouveau certificat FreeIPA. Affiche un avertissement si des certificats précédents existent encore dans FreeIPA.

---

## 5. Scanner les certificats proches de l'expiration

```yaml
ipa_action: scan
renewal_threshold_days: 14
```

**Résultat** : affiche `certs_to_renew` — liste des FQDN expirant dans les 14 prochains jours.

---

## 6. Scanner une CA spécifique

```yaml
ipa_action: scan
target_ca: prod
renewal_threshold_days: 30
```

---

## 7. Scanner un FQDN unique

```yaml
ipa_action: scan
target_fqdn: portail.prod.example.internal
```

**Résultat** : bypass le scan FreeIPA, `certs_to_renew = [portail.prod.example.internal]`.

---

## 8. Renouveler tous les certificats éligibles

```yaml
ipa_action: renew
renewal_threshold_days: 14
allow_deploy: true
```

**Résultat** : scan → régénération → déploiement pour chaque FQDN éligible avec `renew: true` dans Vault.

---

## 9. Renouvellement dry-run

```yaml
ipa_action: renew
dry_run: true
renewal_threshold_days: 14
```

**Résultat** : exécute le scan et affiche `certs_to_renew` sans régénérer ni déployer.

---

## 10. Renouveler sans déployer

```yaml
ipa_action: renew
allow_deploy: false
target_fqdn: portail.prod.example.internal
```

**Résultat** : nouveau certificat dans Vault, pas de push SSH.

---

## 11. Renouveler et supprimer les anciens certificats FreeIPA

```yaml
ipa_action: renew
target_fqdn: portail.prod.example.internal
remove_old_certs: true
```

**Attention** : vérifiez que tous les services utilisent le nouveau certificat avant d'activer en masse.

---

## 12. Mode test (certificats récents)

```yaml
ipa_action: scan
test_mode: true
test_threshold_days: 730
```

**Résultat** : sélectionne les certificats dont l'expiration est **au-delà** de 730 jours — utile pour valider le pipeline sur des certs récemment émis.

---

## Exécution CLI

```bash
ansible-galaxy collection install -r requirements.yml

ansible-playbook playbook.yml \
  -e ipa_action=create \
  -e cert_name=portail \
  -e nom_ca=prod \
  -e hostsname=web01 \
  -e service=nginx
```

## Exécution Semaphore

1. Projet Git → ce dépôt
2. Task Template → `playbook.yml`, inventaire `localhost`
3. Survey Variables pour les paramètres opérationnels (`ipa_action`, `cert_name`, `nom_ca`, `hostsname`…)
4. Variables d'infrastructure (`vault_api`, `ipa_base_domain`…) dans l'inventaire Semaphore ou un `group_vars` chiffré

## Exclure un certificat du renouvellement automatique

Lors de la création, ou en modifiant le secret Vault manuellement :

```yaml
renew: false
```

Au renouvellement, le FQDN est scanné mais `renew_single.yml` ignore la régénération si `renew: false` dans Vault.
