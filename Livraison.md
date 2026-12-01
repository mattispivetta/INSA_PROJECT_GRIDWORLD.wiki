# Livraison

Quand un push sur `master` passe la CI, le job `delivery` produit une archive
**`gridworld-<SHA>.zip`** (le SHA identifie le commit vérifié). Les PR et les autres
branches sont vérifiées, mais jamais livrées.

## Récupérer une version

1. Onglet **Actions** → l'exécution verte du push sur `master` → **Artifacts** →
   `gridworld-<SHA>` (conservé 7 jours, compte GitHub avec accès au dépôt).
2. GitHub donne un ZIP qui contient l'archive : extrayez les deux dans un dossier neuf.
3. Vérifiez que `REVISION.txt` contient le même SHA que l'exécution.
4. Depuis le dossier qui contient `pyproject.toml` :

```sh
uv sync --locked
uv run ruff check gridworld tests
uv run python -m pytest -q
uv run python -m gridworld --render terminal --level levels/n0.json
```

## Contenu de l'archive

Le jeu (`gridworld/`), les cartes, les scénarios, les tests, le README,
`pyproject.toml`, `uv.lock`, `initial_state.json` et `REVISION.txt`. **Pas**
d'environnement virtuel, de cache ni de poids de modèle. Le rendu navigateur et
Ollama s'installent à part.

C'est un artefact d'Actions, pas une release, un tag ou un déploiement. L'archive est
construite par `scripts/build_archive.py` ; une archive construite à la main ne prouve
pas que les tests ont passé.
