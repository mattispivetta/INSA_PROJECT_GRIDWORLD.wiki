# Installation

## Prérequis

| Outil | Pourquoi | Vérifier |
| --- | --- | --- |
| Python 3.12 | langage du jeu | `python --version` |
| [uv](https://docs.astral.sh/uv/getting-started/installation/) | installe les dépendances verrouillées | `uv --version` |
| Git | récupérer le code | `git --version` |
| [Node.js 22 ou plus](https://nodejs.org/en/download) | seulement pour le rendu navigateur | `node --version` |
| [Ollama](https://ollama.com/) | seulement pour le vrai sphinx | `ollama --version` |

## Récupérer et installer

```sh
git clone https://github.com/mattispivetta/INSA_PROJECT_GRIDWORLD.git
cd INSA_PROJECT_GRIDWORLD
git switch contribution
uv sync --locked
```

`uv sync --locked` installe **exactement** les versions écrites dans `uv.lock`
(Flask, Pygame, pytest, Ruff). Il échoue si `pyproject.toml` et `uv.lock` ne
correspondent plus : c'est voulu, cela évite que chacun ait des versions différentes.

Pour vérifier que tout marche :

```sh
uv run python -m pytest -q
```

Tous les tests doivent passer, sans fenêtre, clavier, réseau ni Ollama. Le raccourci
**`.\test`** (Windows) ou **`./test.sh`** (macOS, Linux) fait la même chose (voir [[Tests et CI]]).

## Ajouter une dépendance

```sh
uv add nom-du-paquet          # dépendance du jeu
uv add --dev nom-du-paquet    # outil de développement (tests, lint)
```

Commitez **toujours ensemble** `pyproject.toml` et `uv.lock`.

## Le vrai modèle du sphinx (facultatif)

```sh
ollama pull qwen2.5:1.5b-instruct-q4_K_M
```

Le modèle tourne sur le processeur : la première réponse peut prendre du temps.
Sans Ollama, utilisez le faux sphinx (voir [[Jouer]]).
