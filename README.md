# ci-cd-team - Skill IA de CI/CD d'équipe

Skill universel (Claude Code, Cursor, GitHub Copilot) qui configure un dépôt GitHub :
pipeline CI multi-technologies, branches personnelles, protection de `main`, **code reviews obligatoires (5 par défaut, réglable)**
et **déploiement automatique à chaque fusion** dans `main`.

## Contenu
```
ci-cd-team/
├── SKILL.md   # instructions + TOUT le code (workflows, script de protection, démo)
└── README.md  # ce fichier
```
`SKILL.md` est autonome : une fois le skill installé, l'IA crée elle-même tous les fichiers dans le dépôt cible.

## Prérequis
- Dépôt GitHub (public, ou privé avec plan Pro/Team pour la protection de branche)
- [GitHub CLI](https://cli.github.com) connectée (`gh auth login`, droits admin), `jq`, Git

## Installation
| Agent | Installation |
|---|---|
| **Claude Code** | Copier le dossier `ci-cd-team/` dans `~/.claude/skills/` (global) ou `<projet>/.claude/skills/` |
| **Claude (claude.ai)** | Paramètres > Capacités > Skills > téléverser le `.skill` (zip du dossier) |
| **Cursor** | Créer `.cursor/rules/ci-cd-team.mdc` avec le contenu de `SKILL.md` (sans l'en-tête YAML) |
| **GitHub Copilot** | Copier `SKILL.md` dans le projet et ajouter dans `.github/copilot-instructions.md` : « Pour la CI/CD, suis `ci-cd-team/SKILL.md` » |

## Utilisation
Dans le dépôt cible, dire à l'agent : **« Mets en place la CI/CD d'équipe sur ce dépôt »**.
Il demande le nombre de reviews souhaité (5 proposé), crée les fichiers, amorce `main`, puis (après accord) applique la protection.

## Fonctionnement
1. **Pipeline universel** : le job `detect` cherche les fichiers marqueurs (`package.json`, `pom.xml`, `composer.json`, `Dockerfile`...) et ne lance que les jobs correspondants. Le job `CI Gate` résume le résultat.
2. **Branches d'équipe** : `Branch Name Policy` refuse toute PR dont la source n'est pas `feat/<nom>` ou `dev/<nom>`.
3. **Protection de `main`** : push direct refusé (admins inclus), PR obligatoire, checks `CI Gate` + `Branch Name Policy` + `Review Gate` obligatoires, branche à jour, force-push interdit.
4. **Code reviews** : `Review Gate` compte les approbations de personnes différentes (auteur exclu) et reste rouge tant que le seuil n'est pas atteint. Une nouvelle poussée annule les approbations périmées.
5. **Déploiement** : `deploy.yml` se lance à chaque fusion dans `main`. Seule une PR validée pouvant y entrer, tout ce qui est déployé a passé les tests et les reviews.

Avec N reviews requises, il faut au moins **N + 1 membres** (l'auteur ne peut pas approuver sa propre PR).

## Modifier le nombre de reviews (défaut : 5)
```bash
# Recommandé : met à jour la variable ET la protection native de GitHub
bash .github/setup-branch-protection.sh --reviews 3

# Variable seule
gh variable set REVIEW_THRESHOLD --body 3
```
Ou via l'interface : Settings > Secrets and variables > Actions > Variables > `REVIEW_THRESHOLD`.
Pour changer la valeur par défaut dans le code : remplacer `'5'` dans `review-gate.yml`.
Le réglage natif de GitHub plafonne à 6 ; au-delà, `Review Gate` impose seul le total. `0` désactive l'exigence.

## Autres variables (Settings > Secrets and variables > Actions > Variables)
| Variable | Défaut | Effet |
|---|---|---|
| `REVIEW_THRESHOLD` | `5` | Nombre de reviews approuvées requises |
| `BRANCH_REGEX` | `^(feat\|dev)/[a-z0-9][a-z0-9._-]*$` | Noms de branche autorisés |
| `NODE_VERSION`, `PYTHON_VERSION`, `JAVA_VERSION`, `PHP_VERSION`, `DOTNET_VERSION` | LTS / 3.12 / 21 / 8.3 / 8.0.x | Versions des runtimes |

Approbation manuelle avant déploiement : Settings > Environments > `production` > Required reviewers.

## Démonstration sur un dépôt de test
1. Créer un dépôt public de test avec un petit projet (ex. `package.json`), installer le skill et lui demander la mise en place.
2. Lancer le script de démo de l'annexe de `SKILL.md`.
3. Captures à fournir :
   - `git push origin main` refusé (`protected branch hook declined`) ;
   - une PR dont `Review Gate` est rouge (`0 / N`), puis verte après les approbations ;
   - une PR depuis une mauvaise branche : `Branch Name Policy` en échec ;
   - l'onglet **Actions** : `CI` (jobs de la stack), puis `Deploy` après la fusion ;
   - Settings > Branches : la règle sur `main`.
4. Pour tester l'universalité, refaire avec un projet Python, Spring Boot ou Laravel.

## Limites
- Protection de branche : dépôt public ou plan payant.
- `--naming` peut bloquer les branches de bots (`dependabot/*`).
- L'étape `Deploy` est un point d'extension : y placer la vraie commande de déploiement.
