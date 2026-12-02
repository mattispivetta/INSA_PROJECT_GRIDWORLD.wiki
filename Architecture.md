# Architecture

Le projet suit le modèle **MVC** : chaque composant a une seule responsabilité, et
ils communiquent par des interfaces (`gridworld/contracts.py`).

> Pour suivre une partie pas à pas (lancement, boucle, règles, navigateur, sphinx),
> voir [[Fonctionnement du projet]].

```text
touche → InputSource → Controller → action → Engine.apply_action()
                                              ↓
                   vue ← Renderer.update_render(état) ← Engine.get_state()
```

| Rôle | Fichiers | Responsabilité |
| --- | --- | --- |
| Modèle | `gridworld/models/` (`Tile`, `Level`, `Player`) | données de la carte et du joueur |
| Règles | `gridworld/engine.py` (`Engine`) | déplacements, tours, victoire, rencontre du sphinx |
| Contrôleur | `gridworld/controllers/` | traduit une touche en action (`z` → `north`) |
| Vues | `gridworld/views/` | affichent l'état (terminal, Pygame) sans décider des règles |
| Web | `gridworld/api_render.py`, `gridworld/web_support.py` | API HTTP autour du moteur |
| Sphinx | `gridworld/sphinx.py`, `gridworld/llm_support.py` | énigme, historique, appel à Ollama |
| Lanceur | `gridworld/__main__.py` | assemble niveau, entrée, vue et moteur |

## L'état partagé

`Engine.get_state()` renvoie un dictionnaire JSON indépendant avec **huit champs**
(exemple : `initial_state.json`) :

| Champ | Contenu |
| --- | --- |
| `level` | `id`, `width`, `height`, `tiles[y][x]` (`floor`, `wall`, `exit`) |
| `entities` | liste d'entités (`id`, `kind`, `x`, `y`, `appearance`) ; **le joueur est la dernière** |
| `player_id` | `player-1` |
| `status` | `playing`, `won` (ou `lost` en S4) |
| `turn` | nombre de tours joués |
| `message` | vide, puis `Victory!` |
| `interaction` | `null`, ou le dialogue du sphinx |
| `extras` | données facultatives (ex. `invincible_turns` en S4) |

Les vues ne reçoivent qu'une **copie** : modifier l'état exporté ne change jamais la partie.

## Règles du jeu

- Chaque tentative de déplacement, même bloquée par un mur, et chaque `wait` consomment un tour.
- Une touche inconnue ou l'absence de touche ne consomment rien.
- Atteindre la sortie : `status = "won"`, `message = "Victory!"` ; ensuite, plus rien ne bouge.
- `quit` arrête la partie sans changer l'état.

## Les cartes

Une carte est un fichier JSON dans `levels/` :

```json
{
  "id": "n1",
  "grid": ["#####", "#...#", "#####"],
  "start": {"x": 1, "y": 1},
  "exit": {"x": 3, "y": 1},
  "sphinx": true
}
```

`#` = mur, `.` = sol. Les coordonnées partent du coin haut-gauche (`x` vers l'est,
`y` vers le sud). `"sphinx"` est facultatif. Une carte invalide lève `LevelError`.
