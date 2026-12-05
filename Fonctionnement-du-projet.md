# Comment fonctionne le projet

Cette page raconte **ce qui se passe quand on joue**, de la commande tapée jusqu'à
l'image à l'écran. Pour la liste des fichiers et de leurs rôles, voir [[Fichiers du projet]] ;
pour les commandes, voir [[Jouer]].

## En une phrase

Une **carte** JSON est chargée dans un **moteur** qui applique les règles. Des
**entrées** (clavier, navigateur) lui envoient des actions, et des **vues** (terminal,
Pygame, navigateur) affichent l'**état** qu'il publie. Le moteur ne sait pas comment il
est affiché, et les vues ne connaissent pas les règles : c'est le principe **MVC**.

```mermaid
flowchart LR
    carte["levels/*.json<br/>la carte"] --> level["Level<br/>vérifie la carte"]
    level --> engine["Engine<br/>les règles"]
    clavier["clavier"] --> input["InputSource<br/>lit une touche"]
    input --> controller["Controller<br/>touche → action"]
    controller -- "north, wait…" --> engine
    engine -- "état JSON" --> vues["Vues<br/>terminal · Pygame"]
    page["page web"] <-- "HTTP" --> node["serveur Node<br/>web-renderer"]
    node <-- "HTTP" --> api["API Flask<br/>api_render.py"]
    api <--> engine
    engine -.-> sphinx["Sphinx<br/>énigme via Ollama"]
```

## 1. Le lancement

```sh
uv run python -m gridworld --render pygame --level levels/chapter2/n1.json
```

Cette commande exécute `gridworld/__main__.py`, qui **assemble** les pièces :

| Étape | Code | Ce qui se passe |
| --- | --- | --- |
| 1 | `argparse` | lit `--render` (`terminal` par défaut) et `--level` (`levels/n0.json` par défaut) |
| 2 | `Level.load(chemin)` | lit le JSON et **vérifie la carte** : grille rectangulaire de `#` et `.`, départ et sortie sur du sol. Sinon `LevelError` et le jeu ne démarre pas |
| 3 | choix de la vue | terminal : rendu texte + `TerminalInput` ; Pygame : `PygameRender` + `PygameInput` |
| 4 | `Controller(entrée)` puis `Engine(level, controller, vue)` | le moteur place le `Player` sur le départ, avec `turn = 0` et `status = "playing"` |
| 5 | `renderer.start()` puis `engine.run()` | ouvre l'affichage et lance la boucle de jeu |
| 6 | `finally: renderer.close()` | ferme la fenêtre proprement, même après une erreur |

Le moteur reçoit la vue et l'entrée **toutes faites** : il ne sait pas s'il tourne dans
un terminal ou dans une fenêtre. C'est ce qui permet de le tester avec de fausses entrées
et une fausse vue.

## 2. La boucle de jeu

`Engine.run()` (`gridworld/engine.py`) répète toujours la même chose :

```python
def run(self):
    self.render(self.get_state())               # première image
    while self.running:
        action = self.get_action()              # lire une touche et la traduire
        if action is not None:
            self.apply_action(action)           # appliquer les règles
            if self.running:
                self.render(self.get_state())   # nouvelle image
```

```mermaid
sequenceDiagram
    participant E as Engine
    participant C as Controller
    participant I as InputSource
    participant V as Vue
    E->>C: get_action()
    C->>I: read_key()
    I-->>C: "z"
    C-->>E: "north"
    E->>E: apply_action("north")
    E->>V: update_render(get_state())
```

- **L'entrée** (`InputSource.read_key`) lit une touche **brute** : `"z"`, `"ArrowUp"`…
  Dans le terminal, `input()` attend qu'on tape la touche puis **Entrée**. Dans Pygame,
  `read_key` n'attend pas : il regarde le clavier jusqu'à 60 fois par seconde et renvoie
  `None` s'il n'y a rien.
- **Le contrôleur** (`Controller.key_to_action`) traduit la touche en **action** :
  `Z`/↑ → `north`, `D`/→ → `east`, `S`/↓ → `south`, `Q`/← → `west`, Espace → `wait`,
  Échap → `quit`. Une touche inconnue donne `None` : la boucle l'ignore.
- **Le moteur** applique l'action, puis envoie le nouvel état à la vue.

## 3. Les règles d'un tour

`Engine.apply_action(action)` suit cet ordre :

1. Action qui n'existe pas → `ValueError` : c'est un bug dans le code, pas une erreur du joueur.
2. `quit` → `running = False` : la boucle s'arrête.
3. Partie gagnée ou perdue, ou dialogue du sphinx ouvert → l'action est **ignorée**.
4. Déplacement : on calcule la case visée.
   - Sphinx présent et case visée = sortie → le **dialogue s'ouvre**, le joueur reste sur place.
   - Case praticable → le joueur s'y déplace. Mur → il reste sur place.
5. `turn += 1`, **même contre un mur, même pour `wait`**.
6. Si le joueur est entré sur une nouvelle case : il ramasse l'étoile qui s'y trouve (S4).
7. Joueur sur la sortie → `status = "won"`, `message = "Victory!"`, et l'action s'arrête.
8. Sinon, **une phase des acteurs** (S4) : chaque ennemi et chaque étoile joue une fois.
   Un ennemi qui touche le joueur sans protection → `status = "lost"`, `message = "Game over!"`.
   Sur une carte sans acteurs, cette phase ne fait rien.

Exemple sur `levels/n0.json` (départ en `(1, 1)`, mur en `(3, 1)`) :

| Action | Position | `turn` | Pourquoi |
| --- | --- | --- | --- |
| départ | `(1, 1)` | 0 | |
| `east` | `(2, 1)` | 1 | case libre |
| `east` | `(2, 1)` | 2 | `(3, 1)` est un mur : on ne bouge pas, mais le tour compte |
| touche `x` | `(2, 1)` | 2 | touche inconnue : aucun tour |

## 4. L'état : ce que reçoivent les vues

Après chaque action, `Engine.get_state()` fabrique un **dictionnaire neuf**, au format
JSON. Voici le départ de `levels/n0.json` (grille abrégée) :

```json
{
  "level": {"id": "n0", "width": 7, "height": 5, "tiles": [["wall", "wall", "…"], "…"]},
  "entities": [{"id": "player-1", "kind": "player", "x": 1, "y": 1, "appearance": "player"}],
  "player_id": "player-1",
  "status": "playing",
  "turn": 0,
  "message": "",
  "interaction": null,
  "extras": {}
}
```

- C'est le **même état** qui part vers le terminal, Pygame ou le navigateur : chaque vue
  le dessine à sa façon.
- La vue reçoit une **copie** : si elle modifie ce dictionnaire, la partie ne change pas.
- Les tests comparent simplement des dictionnaires, sans écran ni clavier.

Le détail des huit champs est dans [[Architecture]].

## 5. Trois façons d'afficher la même partie

| | Terminal | Pygame | Navigateur |
| --- | --- | --- | --- |
| Lancer | `--render terminal` | `--render pygame` | `gridworld.api_render` + `npm start` (voir [[Jouer]]) |
| Entrée | `TerminalInput` : touche puis Entrée | `PygameInput` : clavier de la fenêtre | clavier ou boutons de la page |
| Vue | texte (`views/s4_bash_render.py`) | fenêtre, cases de 48 px (`views/pygame_render.py`) | page 2D/3D (`web-renderer/`) |
| Qui fait avancer la partie | `Engine.run()` | `Engine.run()` | **une requête HTTP = une action** |

### Le chemin d'une action dans le navigateur

En mode navigateur, `Engine.run()` n'est pas utilisé. Il y a deux serveurs : le serveur
**Node** (port 8080) sert la page et **relaie** les appels `/api/…` ; l'**API Flask**
(port 8000) possède la partie.

```mermaid
sequenceDiagram
    participant P as Page web
    participant N as Serveur Node (8080)
    participant A as API Flask (8000)
    participant E as Engine
    P->>N: POST /api/actions {"action": "east"}
    N->>A: même requête
    A->>E: play_action → apply_action("east")
    E-->>A: get_state()
    A-->>N: réponse : revision + état
    N-->>P: réponse
    P->>P: redessine la carte
```

| Route | Rôle |
| --- | --- |
| `GET /api/state` | lire l'état **sans jouer** ; la page la rappelle environ chaque seconde |
| `POST /api/actions` | jouer une action |
| `POST /api/answer` | répondre au sphinx |
| `POST /api/cancel` | fermer le dialogue du sphinx |

- `gridworld/api_render.py` (écrit par le groupe) branche le moteur : `read_state` renvoie
  l'état, `play_action` applique une action puis renvoie l'état.
- `gridworld/web_support.py` (fourni, à ne pas modifier) gère les routes, les erreurs
  et un **verrou** pour que deux requêtes ne modifient jamais la partie en même temps.
- `revision` augmente à chaque changement d'état : la page sait ainsi s'il faut redessiner.

## 6. Le sphinx

Sur une carte avec `"sphinx": true`, le sphinx se tient **sur la sortie** (`Level.get_sphinx()`).

- **Au démarrage de l'API**, `Sphinx()` génère **une** énigme avec le modèle local
  d'Ollama (`qwen2.5:1.5b`, sur le processeur). Sans Ollama, `--fake-sphinx accepted` ou
  `rejected` le remplace par un faux sphinx.
- **Le joueur tente d'entrer sur la sortie** → le dialogue s'ouvre (`interaction`), un
  tour est compté, le joueur ne bouge pas.
- **Il répond** (`POST /api/answer`) → statut `pending`, et la réponse est jugée dans un
  **fil d'exécution séparé** pour que la page ne se fige pas pendant que le modèle réfléchit.
- **Verdict** → bonne réponse : le joueur passe sur la sortie, `Victory!`. Mauvaise :
  statut `rejected` et un indice. Les réponses ne consomment aucun tour.
- La **réponse attendue ne quitte jamais Python** : la page ne reçoit que la question et
  les messages.

En terminal et Pygame, aucun sphinx n'est créé côté moteur (`engine.sphinx` reste `None`) :
on gagne simplement en entrant sur la sortie. Le sphinx est quand même dessiné sur la
sortie : un `S` doré dans Pygame, un `S` dans le terminal. Détails : [[Sphinx]].

## 7. Les cartes et leurs scénarios

| Carte | Fichier | Particularité |
| --- | --- | --- |
| N0 | `levels/n0.json` | carte de départ |
| Sphinx | `levels/sphinx.json` | couloir gardé par le sphinx |
| 1-1 | `levels/chapter1/n1.json` | petit labyrinthe |
| 2-1 à 2-5 | `levels/chapter2/n1.json` … `n5.json` | serpent, quatre salles, labyrinthe, spirale, finale du sphinx |

Chaque carte a un **scénario** au même chemin dans `scenarios/` : la liste des coups qui
la gagnent, par exemple `["south", "south", "east", …]`. Le test de [[S3-03]] trouve
**tout seul** chaque fichier de `levels/`, joue son scénario sur le vrai moteur et exige
`Victory!`. Une carte sans scénario, ou impossible à gagner, fait échouer la CI.

**Ajouter une carte** :

1. Créer `levels/<dossier>/<nom>.json` (grille, départ, sortie, `"sphinx": true` facultatif).
2. Créer `scenarios/<dossier>/<nom>.json` avec les coups gagnants (et `{"answer": "…"}` à la fin s'il y a un sphinx).
3. Lancer `test` : la carte est testée automatiquement, sans toucher au code.

## 8. Comment on sait que tout marche

| Vérification | Ce qu'elle fait | Où |
| --- | --- | --- |
| **pytest** | plus de 200 tests : modèles, contrôleur, règles, vues, API, sphinx, cartes, S4 | `tests/` |
| **Doubles de test** | faux clavier, fausse vue, faux LLM, hasard fixé : aucun test n'ouvre de fenêtre ni n'appelle Ollama | `tests/helpers.py`, `testing/` |
| **Ruff** | repère les noms inconnus, imports et variables inutiles | `pyproject.toml` |
| **`test`** | lance toute la suite d'un coup (`test.cmd` sous Windows, `./test.sh` ailleurs) | racine |
| **CI GitHub** | refait tout ça à chaque push et chaque PR ; vérifie aussi le nom de la branche | `.github/workflows/` |
| **Livraison** | sur `master`, fabrique une archive du commit vérifié | [[Livraison]] |

Plus de détails : [[Tests et CI]].

## 9. Ce qu'apporte S4

S4 ajoute des **acteurs** qui jouent après le joueur : ennemis `H` (horizontal), `V`
(vertical), `C` (poursuivant) et une **étoile** qui rend invincible.

| Pièce | Rôle | Issue |
| --- | --- | --- |
| `BaseEnemy` et trois ennemis | chacun avance d'une case par tour avec `update(world, rng)` | [[S4-01]] |
| `Star`, `Invincibility` | étoile qui clignote ; 5 phases d'invincibilité | [[S4-02]] |
| Fabrique | crée les acteurs listés dans la carte (`"actors": […]`) | [[S4-03]] |
| Système de tours | fait jouer chaque acteur, gère les contacts (défaite ou ennemi éliminé) | [[S4-04]] |
| Intégration | branche tout ça dans `Engine` et `Level` | [[S4-05]] |

Depuis [[S4-05]], le jeu les utilise : `Engine` crée les acteurs listés dans la carte, puis,
après chaque action acceptée du joueur, ramasse l'étoile éventuelle et fait jouer les
acteurs (règles 6 à 8 ci-dessus). L'état ajoute les acteurs dans `entities` et
`extras["invincible_turns"]` pendant l'invincibilité. Pour essayer :
`uv run python -m gridworld --level levels/s4-room.json`.

## Où modifier quoi

| Je veux… | Fichier |
| --- | --- |
| changer une règle (tours, victoire) | `gridworld/engine.py` |
| changer les touches | `gridworld/controllers/controller.py` |
| ajouter une carte | `levels/` et `scenarios/` (aucun code) |
| changer les données de la carte ou du joueur | `gridworld/models/` |
| brancher le moteur à l'API | `gridworld/api_render.py` |
| changer l'énigme ou le juge | les prompts de `gridworld/llm_support.py` |
| ajouter un ennemi | `gridworld/s4/enemies.py` |

Fichiers **fournis**, à ne pas modifier : `views/pygame_render.py`,
`controllers/pygame_input.py`, `web_support.py`, `web-renderer/`.

Voir aussi : [[Architecture]] · [[Jouer]] · [[Sphinx]] · [[Tests et CI]] · [[S4]]
