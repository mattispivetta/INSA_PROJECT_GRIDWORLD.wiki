# Tests et CI

## En local

```sh
uv sync --locked
uv run ruff check gridworld tests
uv run python -m pytest -q
```

### Raccourci Windows : `test`

À la racine du dépôt, le fichier `test.cmd` lance la même commande que
`uv run python -m pytest -q` :

```powershell
.\test                               # toute la suite (dans PowerShell)
.\test tests\test_s4_enemies.py      # un seul fichier
.\test -k horizontal                 # les tests dont le nom contient « horizontal »
```

Dans l'invite de commandes `cmd`, tapez simplement `test`. Les arguments sont transmis à
pytest, et la commande marche depuis n'importe quel dossier.

> Pourquoi un `.cmd` et pas un `.ps1` ? Par défaut, Windows interdit l'exécution des
> scripts PowerShell (« l'exécution de scripts est désactivée sur ce système ») ; un
> fichier `.cmd` fonctionne sans changer ce réglage de sécurité. Sur macOS ou Linux,
> utilisez directement `uv run python -m pytest -q`.

| Outil | Ce qu'il vérifie |
| --- | --- |
| **pytest** | les règles du jeu, en exécutant des scénarios (mouvements, victoire, API, sphinx, cartes) |
| **Ruff** | le code source sans l'exécuter : noms indéfinis (`F821`), imports inutiles (`F401`), variables inutilisées (`F841`) |

Les tests n'ont besoin ni de fenêtre, ni de clavier, ni de réseau, ni d'Ollama : ils
utilisent des doubles (entrée scriptée, rendu qui enregistre, faux sphinx).

Interdit pour « passer au vert » : `skip`, `xfail` ou supprimer un test. Si une règle
échoue, corrigez la règle.

## Toutes les cartes sont testées

`tests/test_distributed_levels.py` trouve **automatiquement** chaque carte
`levels/**/*.json`, joue le scénario de même nom dans `scenarios/` et vérifie la
victoire. Ajouter une carte, c'est ajouter son scénario, sans toucher au test :

```text
levels/chapter1/n1.json  →  scenarios/chapter1/n1.json
```

Un scénario est une liste d'actions ; `{"answer": "..."}` répond au sphinx :

```json
["east", "east", "east", "east", {"answer": "an echo"}]
```

## La CI GitHub

Le workflow `.github/workflows/check.yml` se lance à **chaque push et chaque PR** :

| Job | Étapes | Quand |
| --- | --- | --- |
| `tests` | `uv sync --locked`, Ruff, pytest | toujours |
| `delivery` | construit l'archive (voir [[Livraison]]) | seulement après `tests` vert, sur un push vers `master` |

Résultats : onglet **Actions**, ou la coche verte / croix rouge à côté du commit.

## Règle de fusion

Avant de fusionner une PR : relecture par un camarade **et** CI verte sur le
**dernier** commit. Un ancien résultat vert ne valide pas un commit plus récent.

> ⚠️ **S3-05 pas encore activé** : seul un administrateur du dépôt (Mattis) peut créer
> la règle GitHub (*Settings → Rules → Rulesets*) : branches `contribution` et
> `master`, PR obligatoire, 1 approbation, approbations annulées par un nouveau commit,
> check `tests` obligatoire, aucun contournement. D'ici là, la règle s'applique à la main.
