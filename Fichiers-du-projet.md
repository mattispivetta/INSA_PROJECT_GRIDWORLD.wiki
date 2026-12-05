# Fichiers du projet

Cette page décrit **chaque fichier** du dépôt : à quoi il sert, qui l'a écrit, et s'il faut
le modifier. Pour comprendre comment ces fichiers travaillent ensemble pendant une partie,
lire d'abord [[Fonctionnement du projet]].

> **Légende de la colonne « Origine »**
> - 🧑‍🎓 **groupe** : écrit par nous pendant une issue ; on peut le modifier (avec une branche et une PR).
> - 📦 **fourni** : donné par le cours (« Supplied ») ; **ne pas le modifier**, sauf si une issue le demande.
> - ⚙️ **généré** : produit par un outil ; ne pas l'écrire à la main.

## Vue d'ensemble

```text
INSA_PROJECT_GRIDWORLD/
├── gridworld/          le jeu (code Python)
│   ├── models/         les données : case, carte, joueur        (le M de MVC)
│   ├── views/          les affichages : terminal, Pygame        (le V)
│   ├── controllers/    le clavier → une action                  (le C)
│   └── s4/             ennemis, étoile, tours (S4)
├── levels/             les cartes jouables (JSON)
├── scenarios/          les coups gagnants de chaque carte (JSON)
├── tests/              les tests pytest
├── testing/            les doubles de test fournis pour S4
├── web-renderer/       la page web (JavaScript) qui affiche le jeu dans le navigateur
├── docs/sphinx/        le contrat du dialogue avec le sphinx
├── s4-preview/         des états d'exemple pour voir l'affichage S4
├── scripts/            l'outil qui fabrique l'archive livrée
└── .github/workflows/  la CI GitHub
```

## À la racine

| Fichier | Rôle | Origine |
| --- | --- | --- |
| `README.md` | présentation courte du projet et commandes de base | 📦 / 🧑‍🎓 |
| `pyproject.toml` | nom du projet, version de Python, dépendances (pygame-ce, Flask, Ruff…) et règles de Ruff (`F821`, `F401`, `F841`) | 📦 / 🧑‍🎓 ([[S3-04]]) |
| `uv.lock` | versions **exactes** de toutes les bibliothèques ; la CI les installe avec `uv sync --locked` | ⚙️ par `uv` |
| `.python-version` | version de Python utilisée par `uv` : `3.12` | 📦 |
| `.gitignore` | ce que Git ignore : `.venv/`, `__pycache__/`, `dist/`, `.env` | 📦 |
| `.gitattributes` | fins de ligne : `LF` pour `test.sh`, `CRLF` pour `test.cmd`, sinon les scripts cassent | 🧑‍🎓 ([[S3-01]]) |
| `test.cmd` | lance toute la suite sous Windows : `test` ou `.\test` | 🧑‍🎓 ([[S3-01]]) |
| `test.sh` | même chose sous macOS / Linux : `./test.sh` | 🧑‍🎓 ([[S3-01]]) |
| `initial_state.json` | l'état JSON **exact** de `levels/n0.json` au départ ; les tests comparent l'état du moteur à ce fichier | 📦 |
| `preview_s4.py` | montre 4 états S4 d'exemple (dossier `s4-preview/`) sans jouer : `uv run python preview_s4.py` | 📦 |

## `gridworld/` : le jeu

| Fichier | Rôle | Origine |
| --- | --- | --- |
| `__init__.py` | fait de `gridworld` un paquet Python | 📦 |
| `__main__.py` | **le lanceur** : lit `--render` et `--level`, crée la carte, l'entrée, la vue et le moteur, lance la boucle, ferme la vue dans tous les cas (`finally`) | 🧑‍🎓 ([[S0-05]]) |
| `contracts.py` | les **contrats** partagés : `Action`, `EntityState`, `LevelState`, `JsonState`, et les protocoles `Renderer` et `InputSource` | 📦 |
| `engine.py` | **le moteur** : les règles d'un tour (`apply_action`), l'état publié (`get_state`), la boucle (`run`), le sphinx et, depuis S4-05, les acteurs | 🧑‍🎓 ([[S0-03]], [[S2-04]], [[S4-05]]) |
| `api_render.py` | branche le moteur sur le serveur HTTP : `read_state` (lire) et `play_action` (jouer) ; se lance avec `python -m gridworld.api_render` | 🧑‍🎓 ([[S2-01]]) |
| `web_support.py` | la plomberie HTTP fournie : routes Flask (`/api/state`, `/api/actions`, `/api/answer`, `/api/cancel`), verrous, erreurs JSON, `FakeSphinx`, options `--level`, `--port`, `--fake-sphinx` | 📦 |
| `sphinx.py` | le **sphinx** : prépare une énigme (`get_question`) puis juge les réponses (`answer`) en gardant la conversation | 🧑‍🎓 ([[S2-03]]) |
| `llm_support.py` | parler au LLM : prompts, vérification du JSON reçu, appel à Ollama ; `fake_llm_json` pour les tests | 📦 |

### `gridworld/models/` : les données (M)

| Fichier | Rôle | Origine |
| --- | --- | --- |
| `__init__.py` | paquet | 📦 |
| `tile.py` | `Tile` : une case (`floor`, `wall`, `exit`), avec `is_walkable()` et `is_exit()` | 🧑‍🎓 ([[S0-02]]) |
| `level.py` | `Level` : charge et **vérifie** une carte JSON (`LevelError` sinon), répond à « cette case est-elle praticable ? », place le sphinx, garde les acteurs (`get_actor_specs`, [[S4-05]]) | 🧑‍🎓 ([[S0-02]], [[S2-02]], [[S4-05]]) |
| `player.py` | `Player` : la position du joueur, `move_to`, son état JSON, et son `Invincibility` ([[S4-05]]) | 🧑‍🎓 ([[S0-02]], [[S4-05]]) |

### `gridworld/views/` : les affichages (V)

| Fichier | Rôle | Origine |
| --- | --- | --- |
| `__init__.py` | paquet | 📦 |
| `bash_render.py` | `BashRender` : transforme l'état en texte (`#`, `.`, `E`, `P`, `S`) et l'affiche | 🧑‍🎓 ([[S0-04]]) |
| `s4_bash_render.py` | `S4BashRender` : ajoute les symboles S4 (`H`, `V`, `C`, `*`, `@`) et la ligne `Invincible: N turns` ; utilisé par le lanceur | 📦 |
| `pygame_render.py` | `PygameRender` : la fenêtre graphique (couleurs des ennemis, halo d'invincibilité) | 📦 |

### `gridworld/controllers/` : les entrées (C)

| Fichier | Rôle | Origine |
| --- | --- | --- |
| `__init__.py` | paquet (n'importe pas Pygame) | 📦 |
| `controller.py` | `Controller` : traduit une touche (`z`, `ArrowUp`…) en action (`north`…) | 🧑‍🎓 ([[S0-04]]) |
| `terminal_input.py` | `TerminalInput` : lit une ligne au clavier ; fin de fichier ou Ctrl+C → `:quit` | 🧑‍🎓 ([[S0-04]]) |
| `pygame_input.py` | `PygameInput` : lit les touches de la fenêtre Pygame | 📦 |

### `gridworld/s4/` : ennemis, étoile, tours

| Fichier | Rôle | Origine |
| --- | --- | --- |
| `__init__.py` | paquet (sa phrase « not connected to Engine yet » date d'avant S4-05) | 📦 |
| `CONTRACT.md` | les règles communes de S4, à lire avant d'y toucher | 📦 |
| `contracts.py` | protocoles S4 : `TurnActor`, `WorldView`, `RandomSource`, `Collectible`, `InvincibilityEffect`, et `ActorSpec` (une entrée `actors` de la carte) | 📦 |
| `legacy_enemies.py` | les **anciens** ennemis, qui marchent mais avec des méthodes différentes (`walk`, `advance`, `chase`) : la référence de comportement | 📦 |
| `enemies.py` | `BaseEnemy` et ses trois sous-classes `HorizontalEnemy`, `VerticalEnemy`, `ChaserEnemy` | 🧑‍🎓 ([[S4-01]]) |
| `star.py` | `Star` : clignote au hasard, se ramasse une seule fois | 🧑‍🎓 ([[S4-02]]) |
| `invincibility.py` | `Invincibility` : compte les phases de protection (`activate`, `tick`) | 🧑‍🎓 ([[S4-02]]) |
| `factory.py` | la **fabrique** : vérifie les entrées `actors` de la carte et crée les objets (`create_actor`, `load_actors`) | 🧑‍🎓 ([[S4-03]]) |
| `turn_system.py` | le système de tours : `collect_at_player`, `resolve_contacts`, `advance_phase` | 🧑‍🎓 ([[S4-04]]) |
| `world.py` | `ActorWorld` : ce que les acteurs peuvent **lire** du jeu (position du joueur, cases permises) | 📦 |

## `levels/` et `scenarios/` : les cartes

Chaque carte de `levels/` a un fichier **du même nom** dans `scenarios/` : la liste des coups
qui la gagnent. Le test `tests/test_distributed_levels.py` rejoue chaque scénario ([[S3-03]]).

| Carte | Contenu |
| --- | --- |
| `n0.json` | la carte de départ (7×5) |
| `sphinx.json` | un couloir dont la sortie est gardée par le sphinx |
| `chapter1/n1.json` | petit labyrinthe ([[S3-03]]) |
| `chapter2/n1.json` à `n5.json` | le chapitre 2 : serpent, quatre salles, labyrinthe, spirale, finale avec sphinx |
| `s4-room.json` | la salle S4 : trois ennemis et une étoile ([[S4-05]]) |

Format d'une carte : `id`, `grid` (lignes de `#` et `.`), `start`, `exit`, `sphinx`
(facultatif) et `actors` (facultatif). Voir [[Jouer]] pour les lancer.

## `tests/` : les tests pytest

| Fichier | Ce qu'il vérifie | Issue |
| --- | --- | --- |
| `__init__.py` | paquet | |
| `conftest.py` | **fixtures** partagées : `level_data`, `level`, `input_source`, `renderer`, `engine` | [[S1-01]] |
| `helpers.py` | doubles de test : `ScriptedInput` (touches prévues) et `RecordingRenderer` (enregistre les états) | [[S1-01]] |
| `s3_support.py` | `play_scenario` : rejoue un scénario sur le vrai moteur, sans écran ni LLM | [[S3-03]] |
| `test_setup.py` | les doubles et les fixtures eux-mêmes | [[S1-01]] |
| `test_tile.py` | les trois sortes de case | [[S1-02]] |
| `test_level.py` | chargement et refus des cartes invalides | [[S1-02]] |
| `test_player.py` | positions des joueurs, indépendantes | [[S1-02]] |
| `test_movement.py` | déplacements, murs, tours | [[S1-02]] |
| `test_controller.py` | touches → actions | [[S1-03]] |
| `test_terminal_input.py` | lecture du clavier du terminal | [[S1-03]] |
| `test_bash_render.py` | texte du rendu terminal (dont le sphinx `S`) | [[S1-03]] |
| `test_state.py` | l'état publié : contrat, copies indépendantes | [[S1-03]] |
| `test_game_flow.py` | une partie complète jusqu'à la victoire | [[S1-04]] |
| `test_launcher.py` | le lanceur : choix du rendu, de la carte, fermeture même en cas d'erreur | [[S1-04]] |
| `test_api_render.py` | `GET` ne joue pas, `POST` déplace le joueur | [[S2-01]] |
| `test_web_support.py` | la plomberie HTTP fournie | [[S2-01]] |
| `test_sphinx_map.py` | le marqueur `"sphinx": true` des cartes | [[S2-02]] |
| `test_sphinx.py` | la conversation du sphinx, sans Ollama | [[S2-03]] |
| `test_sphinx_integration.py` | rencontre du sphinx par HTTP, avec un faux LLM | [[S2-04]] |
| `test_distributed_levels.py` | chaque carte de `levels/` se gagne avec son scénario | [[S3-03]] |
| `test_s4_enemies.py` | les trois ennemis, comparés aux anciens | [[S4-01]] |
| `test_s4_star.py` | l'étoile | [[S4-02]] |
| `test_s4_invincibility.py` | le compteur d'invincibilité | [[S4-02]] |
| `test_s4_factory.py` | la fabrique et ses 11 validations | [[S4-03]] |
| `test_s4_turns.py` | phases, contacts, ordre des acteurs | [[S4-04]] |
| `test_s4_integration.py` | tout S4 branché dans le vrai moteur | [[S4-05]] |

Tout lancer : `.\test` (Windows) ou `./test.sh`. Voir [[Tests et CI]].

## `testing/` : les doubles fournis pour S4

Ce dossier n'est **pas** du code du jeu : il sert seulement aux tests.

| Fichier | Rôle |
| --- | --- |
| `__init__.py` | paquet |
| `s4_fakes.py` | `FixedRandom`, `FakeWorld`, `FakeActor`, `FakeInvincibility`, `recording_constructor` |
| `s4_reference.py` | `legacy_trace` : rejoue un ancien ennemi pour comparer son trajet au nouveau |
| `s4-room.json` | la carte S4 d'origine (copiée dans `levels/`) |
| `s4-room-scenario.json` | son scénario : six `east` (copié dans `scenarios/`) |

## `web-renderer/` : l'affichage dans le navigateur 📦

Tout ce dossier est **fourni** : on n'écrit pas de JavaScript dans ce cours. Il se lance avec
`npm start -- --api http://127.0.0.1:8000`, puis <http://127.0.0.1:8080/>.

| Fichier ou dossier | Rôle |
| --- | --- |
| `README.md` | mode d'emploi du rendu web |
| `package.json` | les commandes `npm start`, `npm run demo`, `npm test` |
| `index.html`, `style.css`, `app.js` | la page du jeu et son démarrage |
| `preview.html`, `preview.js` | une page d'aperçu qui affiche des états d'exemple |
| `src/api-client.js` | parle à l'API Python : lit `GET /api/state` toutes les 150 ms, envoie les actions |
| `src/state.js` | vérifie et copie l'état JSON reçu |
| `src/input.js` | clavier du navigateur → action |
| `src/renderer.js` | l'interface autour du jeu (statut, tours, dialogue du sphinx, invincibilité) |
| `src/flat-view.js` | la vue 2D, vue de dessus |
| `src/diorama-view.js` | la vue 3D (avec Three.js) |
| `src/assets.js` | la liste des modèles et images |
| `tools/serve.mjs` | le petit serveur Node de la page (port 8080) |
| `tools/demo-world.mjs` | un faux jeu de démonstration (`--demo`) : **pas** notre moteur |
| `docs/API.md`, `docs/DIALOGUE.md` | le contrat HTTP et celui du dialogue |
| `fixtures/` | 17 états JSON d'exemple (victoire, sphinx, S4…) pour l'aperçu et les tests |
| `assets/` | modèles 3D (`.glb`), images, icônes, et leurs licences |
| `vendor/` | la bibliothèque Three.js, copiée telle quelle, avec sa `LICENSE` |

## Autres dossiers

| Fichier | Rôle | Origine |
| --- | --- | --- |
| `docs/sphinx/dialogue-proposal.md` | le contrat du dialogue avec le sphinx (routes, statuts, longueur des réponses) | 📦 ([[S2-02]]) |
| `docs/sphinx/examples.json` | 11 échanges HTTP d'exemple : requête, statut attendu, réponse | 📦 |
| `docs/sphinx/evaluation-corpus.json` | une énigme et des réponses à juger, pour évaluer le sphinx | 📦 ([[S2-03]]) |
| `s4-preview/visible.json`, `hidden.json`, `invincible.json`, `lost.json` | les 4 états montrés par `preview_s4.py` | 📦 |
| `scripts/build_archive.py` | fabrique `dist/gridworld-<commit>.zip`, l'archive livrée ([[S3-06]], complétée en [[S4-05]]) | 📦 / 🧑‍🎓 |
| `.github/workflows/check.yml` | la CI : installe, lance Ruff et pytest à chaque push ; sur `master`, livre l'archive | 🧑‍🎓 ([[S3-02]], [[S3-06]]) |
| `.github/workflows/branch-name.yml` | refuse les branches mal nommées (règle `prénom/issue-sujet`) | 🧑‍🎓 |

## Fichiers qui n'apparaissent pas dans Git

Ils existent sur ton PC mais Git les ignore (grâce à `.gitignore`, ou au petit `.gitignore`
que pytest et Ruff placent dans leur cache) : ne jamais les commiter.

| Dossier | Rôle |
| --- | --- |
| `.venv/` | l'environnement Python créé par `uv sync` |
| `__pycache__/` | du Python déjà compilé, recréé tout seul |
| `.pytest_cache/`, `.ruff_cache/` | caches de pytest et de Ruff |
| `dist/` | les archives produites par `scripts/build_archive.py` |
| `web-renderer/node_modules/` | dépendances Node, si on en installe |

## Où modifier quoi ?

| Je veux… | Fichier |
| --- | --- |
| changer une règle du jeu | `gridworld/engine.py` |
| ajouter une carte | `levels/…json` **et** `scenarios/…json` du même nom |
| changer une touche | `gridworld/controllers/controller.py` |
| changer l'affichage terminal | `gridworld/views/bash_render.py` |
| ajouter un type d'ennemi | `gridworld/s4/enemies.py` puis `CONSTRUCTORS` dans `engine.py` |
| changer l'énigme ou le jugement du sphinx | `gridworld/sphinx.py` |
| ajouter une dépendance | `uv add …` (modifie `pyproject.toml` **et** `uv.lock`) |

Voir aussi : [[Fonctionnement du projet]] · [[Architecture]] · [[Tests et CI]]
