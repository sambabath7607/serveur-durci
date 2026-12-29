# Ce que j'ai compris sur ce projet

> Écrit fin décembre 2026, projet 1 de la formation DevOps.
> À lire en premier si je reviens ici après longtemps.

## 1. En une phrase
Mon serveur est décrit dans ce dépôt : je change le dépôt, je pousse, et le serveur se met à jour.

```text
git push → GitHub → CI (tests) → SSH (compte deploy) → serveur-durci-deployer → modules
```
Si un test est rouge, rien ne part sur le serveur.

## 2. Où se trouve quoi
| Dans le dépôt | À quoi ça sert |
|---|---|
| `deployer.sh` | Lance tous les modules |
| `modules/` | Un script par sujet (tableau suivant) |
| `fichiers/` | Les configurations copiées sur le serveur |
| `tests/` | Les tests lancés par la CI |
| `.github/workflows/ci.yml` | La CI et le déploiement automatique |
| `docs/decisions.md` | Pourquoi chaque choix |
| `docs/runbook.md` | Quoi faire en cas de panne |

| Module | Ce qu'il règle |
|---|---|
| `00-base` | Les outils, et la commande `serveur-durci-deployer` |
| `10-ssh` | Entrer par clé seulement, jamais par mot de passe |
| `20-pare-feu` | Seuls les ports 22, 80 et 443 sont ouverts |
| `30-fail2ban` | 5 échecs en 10 minutes : banni 1 heure |
| `40-mises-a-jour` | La sécurité s'installe seule, chaque jour |
| `50-site` | nginx et HTTPS |
| `90-deploiement-continu` | Le compte `deploy` et sa clé |

| Sur le serveur | Ce que c'est |
|---|---|
| `/opt/serveur-durci` | La copie du dépôt |
| `/usr/local/sbin/serveur-durci-deployer` | La commande de déploiement |
| `/etc/fail2ban/jail.d/serveur-durci.local` | Les réglages de fail2ban |
| `/home/deploy/.ssh/authorized_keys` | La clé publique de GitHub Actions |
| `/var/log/serveur-durci.log` | Le journal des déploiements |

## 3. Les fichiers que j'ai modifiés
| Fichier | Ce que j'ai changé | Pourquoi |
|---|---|---|
| `tests/configurations.sh` | Retiré `-q` de `grep` | La CI était rouge au hasard |
| `fichiers/deploiement/sudoers` | Retiré l'expression régulière | Mon serveur refusait la règle |
| `.github/workflows/ci.yml` | Ajouté `-x` à `bash` | Voir chaque commande du test |
| `fichiers/deploiement/github-actions.pub` | Créé, avec la clé publique | Laisser entrer GitHub Actions |
| `README.md` | Badge et liens | Montrer mon dépôt |

### `tests/configurations.sh`
```bash
# Avant
grep -qx 'passwordauthentication no'
# Après
grep -x 'passwordauthentication no' > /dev/null
```
`sshd -T` affiche tous les réglages SSH. Avec `-q`, `grep` s'arrête dès qu'il trouve :
`sshd -T` est coupé et renvoie une erreur. Avec `pipefail`, le test devient rouge.
C'était le test qui se trompait, pas ma configuration. Si le réglage était vraiment `yes`,
le test serait rouge, et c'est voulu.

### `fichiers/deploiement/sudoers`
```text
deploy ALL=(root) NOPASSWD: /usr/local/sbin/serveur-durci-deployer
```
Le compte `deploy` peut lancer cette commande en root, sans mot de passe, et rien d'autre.
Avant, la ligne vérifiait aussi que l'argument était un commit de 40 caractères.
Maintenant, c'est le script qui le vérifie.

### `.github/workflows/ci.yml`
```bash
# Avant
bash tests/configurations.sh
# Après
bash -x tests/configurations.sh
```

## 4. Ce que j'ai réglé hors du dépôt
Git ne garde pas ces réglages : ils sont à refaire sur un nouveau serveur ou un nouveau dépôt.

**Sur GitHub** (Settings → Secrets and variables → Actions)
| Nom | Type | Contenu |
|---|---|---|
| `CLE_DEPLOIEMENT` | Secret | La clé privée |
| `HOTE_CONNU` | Secret | La ligne affichée par `ssh-keyscan` |
| `SERVEUR` | Variable | L'adresse du serveur, sans `https://` ni espace |

**Sur le serveur**
```bash
sudo git config --system --add safe.directory /opt/serveur-durci
```

## 5. Refaire la clé de GitHub Actions
```bash
# 1. Fabriquer les deux clés : gha (privée) et gha.pub (publique)
ssh-keygen -t ed25519 -N "" -C "github-actions@serveur-durci" -f gha
# 2. Mettre la clé publique dans le dépôt, puis commit et push
cp gha.pub fichiers/deploiement/github-actions.pub
# 3. Coller le contenu de gha dans le secret CLE_DEPLOIEMENT, puis l'effacer
rm gha
# 4. Sur le serveur : installer la clé publique chez deploy
sudo serveur-durci-deployer
# 5. Obtenir la ligne à coller dans le secret HOTE_CONNU
ssh-keyscan -t ed25519 ADRESSE_DU_SERVEUR
```

## 6. Les pannes que j'ai eues
| Message | Cause | Solution |
|---|---|---|
| « il laisse encore entrer par mot de passe » | `grep -q` dans le test | Retirer le `q` |
| « invalid characters » | `SERVEUR` mal écrit | Le retaper à la main |
| « dubious ownership » | Le dossier appartient à un autre compte | La commande `safe.directory` |

## 7. Les mots à retenir
- **Clé publique** : le cadenas, posé sur le serveur.
- **Clé privée** : la clé du cadenas, jamais dans le dépôt.
- **chmod** : donne des droits sur un fichier.
- **sudoers** : dit qui peut lancer quoi en root.
- **PATH** : les dossiers où le terminal cherche les commandes.
- **Idempotent** : relancer ne casse rien, « Rien à changer ».

## 8. Si je reviens après longtemps
```bash
git pull                         # récupérer la dernière version
git log --oneline                # la liste de mes changements
git log -p -- CHEMIN_DU_FICHIER  # avant / après, pour un fichier
```
Sur le serveur, depuis `/opt/serveur-durci` :
```bash
sudo ./deployer.sh --essai                  # montre l'écart, sans rien changer
sudo tail -n 20 /var/log/serveur-durci.log  # les derniers déploiements
```

**Pour ne pas m'enfermer dehors** : garder une deuxième session SSH ouverte, et savoir ouvrir
la console de l'hébergeur.