# Le sphinx

Sur une carte marquée `"sphinx": true`, un sphinx se tient **sur la sortie**. Pour
gagner, il faut résoudre son énigme.

## Déroulement

```text
Le joueur tente d'entrer sur la sortie → POST /api/actions
  → Engine ouvre le dialogue (le joueur ne bouge pas, 1 tour consommé)
Le navigateur affiche la question
Le joueur répond → POST /api/answer (202, statut "pending")
  → Sphinx.answer() demande un verdict au LLM
  → Engine.apply_sphinx_verdict()
     faux : statut "rejected" + indice, nouvelle tentative possible
     vrai : joueur sur la sortie, "Victory!"
```

Les réponses ne consomment aucun tour. Pendant le dialogue, les déplacements sont
ignorés ; `quit` reste possible.

## Qui fait quoi

| Composant | Rôle |
| --- | --- |
| `Sphinx` (`gridworld/sphinx.py`) | génère **une** énigme (gardée en mémoire), juge les réponses, garde l'historique des erreurs pour varier les indices |
| `llm_support.py` | prompts, appel HTTP à Ollama, validation du JSON renvoyé |
| `Engine` | rencontre, application du verdict, victoire |
| `web_support.py` (fourni) | routes HTTP, attente, annulation, erreurs techniques |

La **réponse attendue ne quitte jamais Python** : le navigateur ne reçoit que la
question et les messages.

## Sans LLM

- En jeu : `--fake-sphinx accepted` ou `--fake-sphinx rejected` (voir [[Jouer]]).
- En test : `Sphinx(ask=fake_llm_json)`, qui renvoie toujours l'énigme de l'écho.

## Avec le vrai modèle

```sh
ollama pull qwen2.5:1.5b-instruct-q4_K_M
uv run python -m gridworld.api_render --level levels/sphinx.json
```

Le serveur prépare l'énigme avant de démarrer. Si Ollama est absent, il s'arrête avec
« Cannot prepare the riddle ». Un JSON valide peut quand même contenir une énigme
ambiguë ou un indice médiocre : c'est une limite du modèle, pas un bug.
