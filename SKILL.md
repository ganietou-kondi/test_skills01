---
name: ci-cd-team
description: Met en place une architecture CI/CD d'équipe sur n'importe quel dépôt GitHub - pipeline GitHub Actions qui détecte automatiquement la stack (Node.js, Python, Java/Spring Boot, PHP/Laravel, Go, .NET, Rust, Docker), branches personnelles feat/<nom> ou dev/<nom>, protection de main (push direct interdit, Pull Request obligatoire), nombre de code reviews requises avant fusion (5 par défaut, réglable) et déploiement automatique à chaque fusion dans main. À utiliser dès que l'utilisateur parle de CI/CD, GitHub Actions, pipeline, protection de branche, branch protection, code review obligatoire, pull requests obligatoires, bloquer le push sur main ou déploiement automatique, même sans citer ce skill.
---

# ci-cd-team

Ce fichier est **autonome** : il contient tout le code nécessaire. L'agent crée lui-même, dans le dépôt cible,
les fichiers de la section « Fichiers à créer », puis applique les règles GitHub.

## Règles mises en place
1. **Personne ne pousse sur `main`** : push direct refusé, y compris pour les administrateurs.
2. **Une branche par membre** : `feat/<nom>` ou `dev/<nom>` (check `Branch Name Policy`).
3. **Pour entrer dans `main`, une PR doit avoir** : la CI verte (`CI Gate`), une branche conforme, et **N code reviews approuvées** (`Review Gate`). **N = 5 par défaut**, réglable.
4. **Déploiement automatique à chaque fusion** dans `main` (`deploy.yml`). Comme seule une PR validée peut entrer dans `main`, tout ce qui est déployé a passé les tests et les reviews.
5. **Pipeline universel** : build et tests s'adaptent à la stack détectée.

## Fichiers créés dans le dépôt cible
| Fichier | Rôle |
|---|---|
| `.github/workflows/ci.yml` | Détecte la stack, build + tests. Job final **`CI Gate`** |
| `.github/workflows/branch-policy.yml` | Contrôle du nom de branche. Job **`Branch Name Policy`** |
| `.github/workflows/review-gate.yml` | Compte les reviews approuvées. Job **`Review Gate`** |
| `.github/workflows/deploy.yml` | Déploiement à chaque fusion dans `main` |
| `.github/PULL_REQUEST_TEMPLATE.md` | Checklist de PR |
| `.github/setup-branch-protection.sh` | Protège `main` et fixe le nombre de reviews (exécuté une fois) |

## Procédure (suivre dans l'ordre)

### 1. Pré-vérifications et choix du nombre de reviews
- `git rev-parse --is-inside-work-tree` et `git remote get-url origin` : un remote GitHub est requis, sinon s'arrêter.
- `gh auth status` et `jq --version` : `gh` doit être connecté avec droits **admin** (sinon demander `gh auth login`).
- Branche par défaut : `main` (si `master`, remplacer dans les fichiers et utiliser `--branch master`).
- Dépôt privé en plan Free : la protection de branche est indisponible. Prévenir l'utilisateur.
- **Nombre de reviews** : demander à l'utilisateur combien de membres compte l'équipe, proposer **5 par défaut**, et le prévenir qu'une PR ne peut
  recevoir que les approbations des **autres** membres : avec N reviews requises il faut au moins **N + 1 personnes**. Pour une petite équipe, proposer
  une valeur plus basse (ex. 1 ou 2). Retenir la valeur choisie pour l'étape 5.
- Si `gh` est absent ou non authentifié, ne rien simuler : fournir les commandes à exécuter à la main.

### 2. Annoncer la stack détectée
Lister les marqueurs présents (3 niveaux de profondeur) : `package.json` (Node), `pyproject.toml`/`requirements.txt`/`setup.py`/`Pipfile` (Python),
`pom.xml` (Maven / Spring Boot), `build.gradle(.kts)` (Gradle), `composer.json` (PHP / Laravel), `go.mod` (Go), `*.sln`/`*.csproj` (.NET),
`Cargo.toml` (Rust), `Dockerfile` (Docker). Le workflow refait cette détection à chaque exécution : ne pas la coder en dur.
Pour une stack absente de cette liste, ajouter un job sur le modèle des autres, l'ajouter à `needs:` de `ci-gate` et aux `outputs` de `detect`.

### 3. Créer les fichiers
Créer chaque fichier de la section « Fichiers à créer » **à l'identique** (indentation YAML comprise).
Ne jamais écraser un workflow existant sans demander. Puis : `chmod +x .github/setup-branch-protection.sh`.
Adapter l'étape `Deploy` de `deploy.yml` à la vraie cible de déploiement si l'utilisateur la connaît.

### 4. Amorcer main AVANT de la protéger
Les checks `CI Gate`, `Branch Name Policy` et `Review Gate` doivent exister sur `main` pour être sélectionnables. Une seule fois :
```bash
git add .github && git commit -m "ci: add ci-cd-team pipeline" && git push origin main
```
Si `main` est déjà protégée : passer par une branche `feat/ci-setup` et une PR.

### 5. Protéger main et fixer le nombre de reviews
Demander confirmation à l'utilisateur (action qui modifie les réglages du dépôt), puis, avec le nombre choisi à l'étape 1 :
```bash
bash .github/setup-branch-protection.sh --reviews 5 --dry-run     # aperçu
bash .github/setup-branch-protection.sh --reviews 5 --naming
```
Le script enregistre aussi la variable de dépôt `REVIEW_THRESHOLD`. Options : `--naming` (ruleset de nommage, plans qui le supportent),
`--admins-bypass` (laisse les admins contourner la protection), `--branch`, `--repo`.

### 6. Branches d'équipe
```bash
git switch -c feat/<prenom>     # ou dev/<prenom>, minuscules, sans espace
git push -u origin feat/<prenom>
gh pr create --base main
```
Regex autorisée : `^(feat|dev)/[a-z0-9][a-z0-9._-]*$` (modifiable via la variable de dépôt `BRANCH_REGEX`).

### 7. Fonctionnement au quotidien
1. Un membre ouvre une PR depuis sa branche : `CI Gate`, `Branch Name Policy` et `Review Gate` se lancent.
2. Les relecteurs approuvent. `Review Gate` affiche `n / N` dans le résumé du run et reste rouge tant que n < N.
3. Une nouvelle poussée sur la branche annule les approbations périmées (`dismiss_stale_reviews`) : il faut relire.
4. Quand tout est vert, la PR est fusionnée, ce qui déclenche `deploy.yml`.

### 8. Vérifier et rendre compte
Sur un dépôt de test, lancer le script de l'annexe (accord de l'utilisateur requis) : le push direct est refusé et la PR reste bloquée par `Review Gate`.
Vérifier l'onglet **Actions**. Résumer : fichiers créés, stack(s) détectée(s), nombre de reviews retenu, règles actives, et ce qui n'a pas pu être vérifié.

## Modifier le nombre de reviews requises
Le nombre vit à **un seul endroit logique**, la variable de dépôt `REVIEW_THRESHOLD` (défaut `5` dans `review-gate.yml`). Trois façons de le changer :
```bash
# 1) Recommandé : relancer le script (met à jour la variable ET la protection native)
bash .github/setup-branch-protection.sh --reviews 3

# 2) Seulement la variable, avec la CLI
gh variable set REVIEW_THRESHOLD --body 3

# 3) Via l'interface : Settings > Secrets and variables > Actions > Variables > REVIEW_THRESHOLD
```
Pour changer la valeur **par défaut** dans les fichiers, remplacer `'5'` par la valeur voulue dans `review-gate.yml` (ligne `THRESHOLD`).
Notes : le réglage natif de GitHub plafonne à 6 approbations ; au-delà, le check `Review Gate` seul impose le total. `0` désactive l'exigence de relecture.

## Règles pour l'agent
- Jamais de `git push --force` ; jamais de push direct sur `main` après l'étape 4.
- Ne pas exécuter `setup-branch-protection.sh` ni le script de démo sans l'accord explicite de l'utilisateur.
- Les noms de checks `CI Gate`, `Branch Name Policy` et `Review Gate` doivent rester identiques dans les workflows et dans le script.
- Ne jamais approuver une PR à la place d'un humain ni contourner `Review Gate`.

---

# Fichiers à créer

## `.github/workflows/ci.yml`
```yaml
# ci-cd-team : pipeline CI universel (détection automatique de la stack)
# Le job final "CI Gate" est le SEUL check requis par la protection de main.
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: ['feat/**', 'dev/**']
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  # ---------------------------------------------------------------- détection
  detect:
    name: Detect stack
    runs-on: ubuntu-latest
    outputs:
      node_dir: ${{ steps.d.outputs.node_dir }}
      python_dir: ${{ steps.d.outputs.python_dir }}
      maven_dir: ${{ steps.d.outputs.maven_dir }}
      gradle_dir: ${{ steps.d.outputs.gradle_dir }}
      php_dir: ${{ steps.d.outputs.php_dir }}
      go_dir: ${{ steps.d.outputs.go_dir }}
      dotnet_dir: ${{ steps.d.outputs.dotnet_dir }}
      rust_dir: ${{ steps.d.outputs.rust_dir }}
      docker_dir: ${{ steps.d.outputs.docker_dir }}
    steps:
      - uses: actions/checkout@v4
      - id: d
        shell: bash
        run: |
          set -eu
          # Dossier du fichier marqueur le moins profond (3 niveaux max), vide si absent.
          dir_of() {
            local name f
            for name in "$@"; do
              f=$(find . -maxdepth 3 -name "$name" \
                    -not -path '*/node_modules/*' -not -path './.git/*' \
                    -not -path '*/vendor/*' -not -path '*/target/*' -not -path '*/.venv/*' 2>/dev/null \
                  | awk -F/ '{print NF" "$0}' | sort -n | head -n1 | cut -d' ' -f2-)
              if [ -n "$f" ]; then dirname "$f"; return 0; fi
            done
          }
          out() { echo "$1=$2" >> "$GITHUB_OUTPUT"; printf '%-10s %s\n' "$1" "${2:-<none>}"; }
          out node_dir   "$(dir_of package.json)"
          out python_dir "$(dir_of pyproject.toml requirements.txt setup.py Pipfile)"
          out maven_dir  "$(dir_of pom.xml)"
          out gradle_dir "$(dir_of build.gradle build.gradle.kts)"
          out php_dir    "$(dir_of composer.json)"
          out go_dir     "$(dir_of go.mod)"
          out dotnet_dir "$(dir_of '*.sln' '*.csproj')"
          out rust_dir   "$(dir_of Cargo.toml)"
          out docker_dir "$(dir_of Dockerfile)"

  # --------------------------------------------------------------------- Node
  node:
    name: Node.js
    needs: detect
    if: needs.detect.outputs.node_dir != ''
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ${{ needs.detect.outputs.node_dir }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ vars.NODE_VERSION || 'lts/*' }}
      - name: Install
        run: |
          if [ -f pnpm-lock.yaml ]; then corepack enable && pnpm install --frozen-lockfile
          elif [ -f yarn.lock ]; then corepack enable && yarn install --frozen-lockfile
          elif [ -f package-lock.json ]; then npm ci
          else npm install; fi
      - run: npm run lint --if-present
      - run: npm run build --if-present
      - run: npm test --if-present

  # ------------------------------------------------------------------- Python
  python:
    name: Python
    needs: detect
    if: needs.detect.outputs.python_dir != ''
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ${{ needs.detect.outputs.python_dir }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ vars.PYTHON_VERSION || '3.12' }}
      - name: Install
        run: |
          python -m pip install -U pip pytest
          [ -f requirements.txt ] && pip install -r requirements.txt
          if [ -f pyproject.toml ] || [ -f setup.py ]; then pip install -e . || true; fi
          true
      - name: Test (code 5 = aucun test collecté, toléré)
        run: pytest -q || [ $? -eq 5 ]

  # -------------------------------------------------------------------- Maven
  maven:
    name: Java (Maven / Spring Boot)
    needs: detect
    if: needs.detect.outputs.maven_dir != ''
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ${{ needs.detect.outputs.maven_dir }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: ${{ vars.JAVA_VERSION || '21' }}
          cache: maven
      - run: |
          if [ -f ./mvnw ]; then chmod +x ./mvnw && ./mvnw -B verify; else mvn -B verify; fi

  # ------------------------------------------------------------------- Gradle
  gradle:
    name: Java (Gradle)
    needs: detect
    if: needs.detect.outputs.gradle_dir != ''
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ${{ needs.detect.outputs.gradle_dir }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: ${{ vars.JAVA_VERSION || '21' }}
      - run: |
          if [ -f ./gradlew ]; then chmod +x ./gradlew && ./gradlew build --no-daemon; else gradle build --no-daemon; fi

  # ---------------------------------------------------------------------- PHP
  php:
    name: PHP / Laravel
    needs: detect
    if: needs.detect.outputs.php_dir != ''
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ${{ needs.detect.outputs.php_dir }}
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with:
          php-version: ${{ vars.PHP_VERSION || '8.3' }}
          tools: composer
      - run: composer install --no-interaction --prefer-dist --no-progress
      - name: Test
        run: |
          if [ -f artisan ]; then
            [ -f .env ] || cp .env.example .env
            php artisan key:generate
            php artisan test
          elif [ -x vendor/bin/phpunit ]; then
            vendor/bin/phpunit
          else
            echo "Aucun runner de tests PHP détecté"
          fi

  # ----------------------------------------------------------------------- Go
  go:
    name: Go
    needs: detect
    if: needs.detect.outputs.go_dir != ''
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ${{ needs.detect.outputs.go_dir }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version-file: ${{ needs.detect.outputs.go_dir }}/go.mod
      - run: go build ./...
      - run: go test ./...

  # --------------------------------------------------------------------- .NET
  dotnet:
    name: .NET
    needs: detect
    if: needs.detect.outputs.dotnet_dir != ''
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ${{ needs.detect.outputs.dotnet_dir }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: ${{ vars.DOTNET_VERSION || '8.0.x' }}
      - run: dotnet restore
      - run: dotnet build --no-restore
      - run: dotnet test --no-build

  # --------------------------------------------------------------------- Rust
  rust:
    name: Rust
    needs: detect
    if: needs.detect.outputs.rust_dir != ''
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ${{ needs.detect.outputs.rust_dir }}
    steps:
      - uses: actions/checkout@v4
      - run: cargo build --locked || cargo build
      - run: cargo test

  # ------------------------------------------------------------------- Docker
  docker:
    name: Docker build
    needs: detect
    if: needs.detect.outputs.docker_dir != ''
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t ci-image:${{ github.sha }} "${{ needs.detect.outputs.docker_dir }}"

  # --------------------------------------------------------------------- Gate
  ci-gate:
    name: CI Gate
    if: always()
    needs: [detect, node, python, maven, gradle, php, go, dotnet, rust, docker]
    runs-on: ubuntu-latest
    steps:
      - name: Evaluate results
        env:
          NEEDS: ${{ toJSON(needs) }}
        run: |
          echo "$NEEDS" | jq -r 'to_entries[] | "\(.key): \(.value.result)"' | tee -a "$GITHUB_STEP_SUMMARY"
          if echo "$NEEDS" | jq -e 'all(.[]; .result=="success" or .result=="skipped")' >/dev/null; then
            ran=$(echo "$NEEDS" | jq '[to_entries[] | select(.key!="detect" and .value.result=="success")] | length')
            [ "$ran" -gt 0 ] || echo "::warning::Aucune stack reconnue : rien à construire/tester."
            echo "CI OK"
          else
            echo "::error::Au moins un job a échoué ou été annulé."
            exit 1
          fi
```

## `.github/workflows/branch-policy.yml`
```yaml
# ci-cd-team : impose que les PR vers main viennent d'une branche personnelle feat/<nom> ou dev/<nom>
name: Branch Policy

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, edited]

permissions:
  contents: read

jobs:
  branch-name:
    name: Branch Name Policy
    runs-on: ubuntu-latest
    steps:
      - name: Check head branch name
        env:
          HEAD_REF: ${{ github.head_ref }}
          # Modifiable via Settings > Variables > BRANCH_REGEX
          REGEX: ${{ vars.BRANCH_REGEX || '^(feat|dev)/[a-z0-9][a-z0-9._-]*$' }}
        run: |
          if [[ "$HEAD_REF" =~ $REGEX ]]; then
            echo "Branche '$HEAD_REF' conforme à $REGEX"
          else
            echo "::error::Branche '$HEAD_REF' refusée. Utiliser feat/<nom> ou dev/<nom> (regex: $REGEX)."
            exit 1
          fi
```

## `.github/workflows/review-gate.yml`
```yaml
# ci-cd-team : exige N code reviews approuvées (N = 5 par défaut, variable REVIEW_THRESHOLD)
# Compte les approbations de personnes DIFFÉRENTES, hors auteur de la PR.
# Une approbation retirée, rejetée (changes requested) ou périmée (nouveau commit) n'est plus comptée.
name: Review Gate

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, ready_for_review]
  pull_request_review:
    types: [submitted, edited, dismissed]

permissions:
  contents: read
  pull-requests: read

jobs:
  review-count:
    name: Review Gate
    runs-on: ubuntu-latest
    steps:
      - name: Count approving reviews
        env:
          GH_TOKEN: ${{ github.token }}
          REPO: ${{ github.repository }}
          PR: ${{ github.event.pull_request.number }}
          AUTHOR: ${{ github.event.pull_request.user.login }}
          THRESHOLD: ${{ vars.REVIEW_THRESHOLD || '5' }}
        run: |
          # Dernier avis "décisif" de chaque relecteur ; on garde les APPROVED, auteur exclu.
          approvals=$(gh api --paginate "repos/$REPO/pulls/$PR/reviews" \
            | jq -s --arg author "$AUTHOR" '
                add
                | map(select(.state=="APPROVED" or .state=="CHANGES_REQUESTED" or .state=="DISMISSED"))
                | group_by(.user.login)
                | map(max_by(.submitted_at))
                | map(select(.state=="APPROVED" and .user.login != $author))
                | length')
          echo "Reviews approuvées : ${approvals} / ${THRESHOLD}" | tee -a "$GITHUB_STEP_SUMMARY"
          if [ "$approvals" -ge "$THRESHOLD" ]; then
            echo "Seuil atteint."
          else
            echo "::error::${approvals} review(s) approuvée(s) sur ${THRESHOLD} requises."
            exit 1
          fi
```

## `.github/workflows/deploy.yml`
```yaml
# ci-cd-team : déploiement à CHAQUE fusion dans main.
# Une fusion n'est possible qu'avec CI verte + nom de branche conforme + reviews requises
# (protection de main), donc tout ce qui arrive ici est déjà validé.
name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: deploy
  cancel-in-progress: false

jobs:
  deploy:
    name: Deploy to production
    runs-on: ubuntu-latest
    environment: production   # Settings > Environments : approbation manuelle possible
    steps:
      - uses: actions/checkout@v4
      - name: Deploy
        run: |
          echo "Déploiement du commit $GITHUB_SHA"
          echo "Remplacer cette étape par la vraie commande (SSH, cloud, registry, Vercel...)."
          echo "Déployé : $GITHUB_SHA" >> "$GITHUB_STEP_SUMMARY"
```

## `.github/PULL_REQUEST_TEMPLATE.md`
```markdown
## Description
<!-- Que fait cette PR ? -->

## Checklist
- [ ] Ma branche est `feat/<nom>` ou `dev/<nom>`
- [ ] La CI (`CI Gate`) est verte
- [ ] J'ai demandé les relectures nécessaires (`Review Gate`)
```

## `.github/setup-branch-protection.sh`
```bash
#!/usr/bin/env bash
# ci-cd-team : protège main et fixe le nombre de code reviews requises.
# Usage : bash .github/setup-branch-protection.sh [--reviews 5] [--repo owner/name]
#         [--branch main] [--naming] [--admins-bypass] [--dry-run]
# Prérequis : gh authentifié (droits admin) et jq.
set -euo pipefail

BRANCH="main"; REVIEWS=5; REPO=""; NAMING=false; DRY=false; ENFORCE_ADMINS=true
REGEX='^(feat|dev)/[a-z0-9][a-z0-9._-]*$'
CHECKS='["CI Gate","Branch Name Policy","Review Gate"]'

while [ $# -gt 0 ]; do
  case "$1" in
    --repo)          REPO="$2"; shift 2 ;;
    --branch)        BRANCH="$2"; shift 2 ;;
    --reviews)       REVIEWS="$2"; shift 2 ;;
    --naming)        NAMING=true; shift ;;
    --admins-bypass) ENFORCE_ADMINS=false; shift ;;
    --dry-run)       DRY=true; shift ;;
    -h|--help)       sed -n '2,5p' "$0"; exit 0 ;;
    *) echo "Option inconnue: $1" >&2; exit 2 ;;
  esac
done

case "$REVIEWS" in ''|*[!0-9]*) echo "--reviews doit être un entier" >&2; exit 2 ;; esac
command -v jq >/dev/null || { echo "jq est requis" >&2; exit 1; }
if ! $DRY; then
  command -v gh >/dev/null || { echo "gh (GitHub CLI) est requis" >&2; exit 1; }
  [ -n "$REPO" ] || REPO=$(gh repo view --json nameWithOwner -q .nameWithOwner)
fi

# GitHub plafonne le réglage natif à 6 approbations : au-delà, c'est le check "Review Gate" qui exige le total.
NATIVE=$(( REVIEWS > 6 ? 6 : REVIEWS ))

PROTECTION=$(jq -n --argjson checks "$CHECKS" --argjson n "$NATIVE" --argjson adm "$ENFORCE_ADMINS" '{
  required_status_checks: { strict: true, contexts: $checks },
  enforce_admins: $adm,
  required_pull_request_reviews: {
    dismiss_stale_reviews: true,
    required_approving_review_count: $n
  },
  restrictions: null,
  required_linear_history: false,
  allow_force_pushes: false,
  allow_deletions: false,
  required_conversation_resolution: true
}')

RULESET=$(jq -n --arg re "$REGEX" --arg b "refs/heads/$BRANCH" '{
  name: "team-branch-naming", target: "branch", enforcement: "active",
  conditions: { ref_name: { include: ["~ALL"], exclude: [$b] } },
  rules: [ { type: "branch_name_pattern",
             parameters: { name: "feat-or-dev", negate: false, operator: "regex", pattern: $re } } ]
}')

if $DRY; then
  echo "== Reviews requises : $REVIEWS (réglage natif GitHub : $NATIVE)"
  echo "== Protection de ${REPO:-<dépôt>}:$BRANCH"; echo "$PROTECTION"
  $NAMING && { echo "== Ruleset de nommage"; echo "$RULESET"; }
  exit 0
fi

echo "-> Variable REVIEW_THRESHOLD = $REVIEWS"
gh variable set REVIEW_THRESHOLD --body "$REVIEWS" --repo "$REPO"

echo "-> Protection de la branche $BRANCH sur $REPO"
echo "$PROTECTION" | gh api -X PUT "repos/$REPO/branches/$BRANCH/protection" --input - >/dev/null

echo "-> Suppression automatique des branches fusionnées"
gh api -X PATCH "repos/$REPO" -F delete_branch_on_merge=true >/dev/null

if $NAMING; then
  echo "-> Ruleset de nommage des branches (feat/* ou dev/*)"
  echo "$RULESET" | gh api -X POST "repos/$REPO/rulesets" --input - >/dev/null \
    || echo "   (échec : rulesets indisponibles sur ce plan ; le workflow Branch Policy fait foi)"
fi

echo "-> Vérification"
gh api "repos/$REPO/branches/$BRANCH/protection" \
  --jq '{checks: .required_status_checks.contexts, strict: .required_status_checks.strict,
         enforce_admins: .enforce_admins.enabled,
         reviews_natives: .required_pull_request_reviews.required_approving_review_count,
         force_push: .allow_force_pushes.enabled}'
echo "OK : push direct sur $BRANCH refusé ; PR + CI + $REVIEWS review(s) obligatoires."
```

# Annexe : script de démonstration (dépôt de TEST uniquement)
Enregistrer sous `demo.sh`, puis `bash demo.sh`.
```bash
#!/usr/bin/env bash
# ci-cd-team : démonstration sur un dépôt de TEST uniquement.
# Prouve : (1) push direct sur main refusé ; (2) une PR est bloquée tant que les reviews manquent.
set -euo pipefail
git checkout -q main && git pull -q --ff-only

echo "== Test 1 : push direct sur main (doit être REFUSÉ)"
echo "direct $(date -u)" > DIRECT_PUSH_TEST.txt
git add DIRECT_PUSH_TEST.txt && git commit -qm "test: direct push"
if git push origin main 2>/dev/null; then
  echo "ECHEC : push direct accepté, la protection n'est pas active"; exit 1
else
  echo "OK : push direct bloqué"
fi
git reset -q --hard origin/main

echo "== Test 2 : PR depuis une branche personnelle"
b="feat/demo-review"
git checkout -q -b "$b"
mkdir -p demo && echo "demo $(date -u)" > demo/demo.txt
git add demo && git commit -qm "feat: demo review gate"
git push -q -u origin "$b"
gh pr create --base main --head "$b" --title "feat: demo review gate" --body "PR de démonstration"
sleep 20
gh pr checks "$b" || true
echo "Attendu : CI Gate et Branch Name Policy verts ; Review Gate en échec (0 / N)."
echo "Faites relire la PR par N personnes, puis : gh pr merge $b --squash --delete-branch"
echo "La fusion déclenche le workflow Deploy (onglet Actions)."
```
