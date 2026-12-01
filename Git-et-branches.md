# Git et branches : comment travailler à plusieurs

> **À lire avant toute contribution.** Sept personnes modifient le même dépôt : sans
> règle commune, on écrase le travail des autres ou on casse la version de tout le
> monde. Cette page dit **où** travailler, **comment** partager son travail, et **quoi
> faire** quand ça se passe mal.

## 1. Les branches du dépôt

```text
master ─────────────●──────────────────●────────►  version finale (livrée par la CI)
                    ▲                  ▲
contribution ──●────●────●────●────●───●────────►  intégration : le travail de tous
               ▲         ▲    ▲    ▲
               │         │    │    └── marius/s4-01-ennemis
               │         │    └─────── marie/s4-02-etoile
               │         └──────────── oscar/s4-04-tours
               └────────────────────── justin/s4-03-fabrique
```

| Branche | Qui y écrit | Comment |
| --- | --- | --- |
| `master` | personne directement | une PR `contribution → master`, quand tout est stable |
| `contribution` | personne directement | **uniquement par Pull Request** relue et verte |
| `prenom/issue-sujet` | **toi seul** | commits et pushes libres |

**Règle d'or : on ne commite jamais directement sur `master` ni sur `contribution`.**
Tout passe par une branche personnelle, puis par une Pull Request (PR).

## 2. Nommer sa branche

```text
<prénom>/<issue>-<sujet-court>
```

| ✅ Bon nom | ❌ À éviter |
| --- | --- |
| `marius/s4-01-ennemis` | `test`, `ma-branche`, `dev2` |
| `marie/s4-02-etoile` | `origin/correction` (« origin/ » est réservé au dépôt distant) |
| `oscar/fix-turn-counter` | `S4 Ennemis` (espaces, majuscules) |

Le prénom dit **à qui** est la branche : on ne pousse jamais sur la branche d'un
camarade sans lui demander.

> 🤖 **Vérification automatique** : à chaque push, le workflow *Branch name* contrôle le
> nom de la branche (minuscules, chiffres et tirets, `prénom/issue-sujet`). Un nom non
> conforme donne une **croix rouge** dans l'onglet *Actions*, avec un lien vers cette
> page et les commandes pour renommer la branche :
>
> ```sh
> git branch -m prenom/issue-sujet
> git push -u origin prenom/issue-sujet
> git push origin --delete ancien-nom
> ```
>
> Le push n'est pas bloqué : renommez la branche avant d'ouvrir une PR. La vérification
> s'applique aux branches créées depuis `contribution` une fois le fichier
> `.github/workflows/branch-name.yml` fusionné dans `contribution`.

## 3. Le cycle complet d'une contribution

### a. Partir d'une base à jour

```sh
git switch contribution
git pull
git switch -c marius/s4-01-ennemis
```

Toujours créer sa branche **depuis `contribution` à jour**, jamais depuis `master` ni
depuis la branche d'un autre.

### b. Travailler et commiter souvent

```sh
git status                      # ce qui a changé
git add gridworld/s4/enemies.py tests/test_s4_enemies.py
git commit -m "S4-01 : BaseEnemy et patrouille horizontale"
```

- Des commits **petits et fréquents**, un message qui dit *ce que* fait le commit.
- `git add` fichier par fichier : évite `git add .` qui embarque n'importe quoi.
- Avant chaque push, vérifiez en local :

```sh
uv run ruff check gridworld tests
uv run python -m pytest -q
```

### c. Pousser sa branche

```sh
git push -u origin marius/s4-01-ennemis     # la première fois
git push                                    # les fois suivantes
```

Pousser sa branche personnelle est **sans risque** : ça sauvegarde le travail sur
GitHub et lance la CI, sans toucher à `contribution`.

### d. Ouvrir une Pull Request

Sur GitHub : **Pull requests → New pull request**, base **`contribution`** ← compare
**votre branche**. Dans la description : l'issue (`Closes #26`), ce qui a changé et
comment c'est testé.

### e. Relecture et fusion

1. La CI (job `tests` : Ruff puis pytest) doit être **verte** sur le dernier commit.
2. Un camarade ouvre **Files changed**, lit le code et les tests, puis
   **Review changes → Approve**. Un commentaire « OK » ne compte pas, et l'auteur ne
   peut pas approuver sa propre PR.
3. S'il demande des corrections : commitez et poussez **sur la même branche**. La PR se
   met à jour toute seule, mais il faut une nouvelle approbation.
4. Fusionner avec **Merge pull request**, puis **Delete branch**.

### f. Après la fusion

```sh
git switch contribution
git pull
git branch -d marius/s4-01-ennemis
```

Pour la tâche suivante, recréez une nouvelle branche depuis `contribution` (étape a).

## 4. Rester à jour pendant qu'on travaille

Si `contribution` a avancé pendant votre travail (une autre PR a été fusionnée),
intégrez ces changements **dans votre branche** :

```sh
git switch contribution
git pull
git switch marius/s4-01-ennemis
git merge contribution
```

Faites-le **avant** d'ouvrir la PR, et chaque fois que GitHub signale « This branch
is out-of-date » ou un conflit.

## 5. Résoudre un conflit

Un conflit arrive quand deux personnes ont modifié les mêmes lignes. Git s'arrête et
marque le fichier :

```text
<<<<<<< HEAD
    votre version
=======
    la version de contribution
>>>>>>> contribution
```

1. `git status` liste les fichiers en conflit.
2. Ouvrez chaque fichier, gardez le bon code (souvent un mélange des deux) et
   **supprimez les trois lignes de marqueurs**.
3. Relancez Ruff et pytest.
4. `git add fichier` puis `git commit`.

En cas de doute, demandez à l'auteur de l'autre modification. Pour annuler une fusion
en cours : `git merge --abort`.

## 6. Situations courantes

| Situation | Commande |
| --- | --- |
| Voir sur quelle branche je suis | `git status` ou `git branch` |
| Voir toutes les branches, y compris sur GitHub | `git fetch --prune` puis `git branch -a` |
| Mettre de côté un travail non commité pour changer de branche | `git stash`, puis `git stash pop` au retour |
| J'ai commencé sur `contribution` par erreur, sans commiter | `git switch -c prenom/issue-sujet` (les modifications suivent) |
| J'ai commité sur `contribution` par erreur, sans pousser | `git branch prenom/issue-sujet`, puis `git reset --hard origin/contribution` (le commit reste sur la nouvelle branche) |
| Annuler les modifications d'un fichier non commité | `git restore fichier` |
| Retirer un fichier de l'index (`git add` de trop) | `git restore --staged fichier` |
| Corriger le message du dernier commit **non poussé** | `git commit --amend` |
| Récupérer la branche d'un camarade pour la tester | `git fetch` puis `git switch sa-branche` |

## 7. À ne jamais faire

- ❌ Commiter ou pousser directement sur `master` ou `contribution`.
- ❌ `git push --force` sur une branche partagée : cela efface le travail des autres.
  Sur votre propre branche, préférez `git push --force-with-lease`, et seulement si
  vous savez pourquoi.
- ❌ Fusionner sa propre PR sans relecture, ou avec une CI rouge.
- ❌ Supprimer la branche d'un camarade.
- ❌ Commiter `.venv/`, `dist/`, `__pycache__/`, des mots de passe ou des fichiers `.env`.
- ❌ Écrire `git push origin/contribution` : la bonne syntaxe est
  **`git push origin contribution`** (le dépôt, un espace, la branche).

## 8. Aide-mémoire

```sh
git switch contribution && git pull           # se mettre à jour
git switch -c prenom/s4-xx-sujet              # nouvelle branche
git status                                    # où j'en suis
git add fichier && git commit -m "message"    # enregistrer
git push -u origin prenom/s4-xx-sujet         # partager (puis ouvrir la PR)
git merge contribution                        # récupérer le travail des autres
```

Voir aussi : [[Tests et CI]] pour la vérification avant fusion, et [[Dépannage]].
