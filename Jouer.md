# Jouer

## Terminal et Pygame

```sh
uv run python -m gridworld --render terminal
uv run python -m gridworld --render pygame
```

`--render` vaut `terminal` par défaut et `--level` vaut `levels/n0.json`.

| Touche | Action |
| --- | --- |
| `Z` ou ↑ | nord |
| `D` ou → | est |
| `S` ou ↓ | sud |
| `Q` ou ← | ouest |
| Espace | attendre un tour |
| Échap, fermeture de la fenêtre ou `:quit` | quitter |

Dans le terminal, tapez la touche puis **Entrée**.

## Navigateur

Il faut **deux terminaux ouverts en même temps**.

1. L'API Python, qui possède la partie (port **8000**) :

   ```sh
   uv run python -m gridworld.api_render --level levels/n0.json
   ```

2. Le rendu fourni, qui sert la page (port **8080**) :

   ```sh
   cd web-renderer
   npm start -- --api http://127.0.0.1:8000
   ```

   Si PowerShell répond « l'exécution de scripts est désactivée », tapez `npm.cmd` au lieu de `npm`.

3. Ouvrez **<http://127.0.0.1:8080/>** et laissez « API connection » vide.

> ⚠️ N'ouvrez pas `http://127.0.0.1:8000/` : c'est l'API. Elle répond
> `{"error": {"code": "http_error", "message": "Not Found"}}` à la racine.

Vues 2D/3D, grille et zoom se changent dans la page sans consommer de tour.

## Les cartes

| Carte | Option `--level` | Particularité |
| --- | --- | --- |
| N0 | `levels/n0.json` | carte de départ |
| Sphinx | `levels/sphinx.json` | un sphinx garde la sortie |
| N1 | `levels/chapter1/n1.json` | petit labyrinthe (S3-03) |

Pour changer de carte dans le navigateur : arrêtez l'API (Ctrl+C), relancez-la
avec un autre `--level`, laissez `npm start` tourner et rechargez la page.

## Le sphinx

Le sphinx n'apparaît que sur une carte qui contient `"sphinx": true`, et seulement
en mode navigateur. Sans LLM, choisissez le verdict au lancement :

```sh
uv run python -m gridworld.api_render --level levels/sphinx.json --fake-sphinx rejected
uv run python -m gridworld.api_render --level levels/sphinx.json --fake-sphinx accepted
```

Allez 4 fois vers l'est : le sphinx pose sa question. Une mauvaise réponse donne un
indice, une bonne réponse fait gagner. Sans `--fake-sphinx`, le vrai modèle Ollama
est utilisé (voir [[Sphinx]]).

En terminal et Pygame, aucun sphinx n'est branché : la sortie de cette carte est libre.
