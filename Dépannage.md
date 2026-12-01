# Dépannage

| Symptôme | Cause | Solution |
| --- | --- | --- |
| `npm` ou `node` « n'est pas reconnu » | Node.js absent, ou terminal ouvert avant son installation | installer Node.js 22+, puis rouvrir le terminal (voir la commande ci-dessous) |
| `npm` : « Impossible de charger le fichier … npm.ps1 … l'exécution de scripts est désactivée » | PowerShell lance `npm.ps1`, bloqué par Windows | taper **`npm.cmd`** à la place : `npm.cmd start -- --api http://127.0.0.1:8000` |
| `{"error": … "Not Found"}` dans le navigateur | vous avez ouvert l'API (port 8000) | ouvrir **<http://127.0.0.1:8080/>** |
| La page reste sur « Connecting » | l'API Python n'est pas lancée | lancer `uv run python -m gridworld.api_render …` dans un autre terminal |
| Pas de sphinx | la carte n'a pas `"sphinx": true`, ou vous jouez en terminal ou Pygame | `--level levels/sphinx.json`, en mode navigateur |
| « Cannot prepare the riddle » | Ollama arrêté ou modèle absent | `ollama pull qwen2.5:1.5b-instruct-q4_K_M`, ou `--fake-sphinx accepted` |
| `uv sync --locked` échoue | `pyproject.toml` et `uv.lock` ne correspondent plus | `uv lock`, puis commiter les deux fichiers |
| Le terminal semble ignorer une touche | l'entrée attend **Entrée** | taper la touche puis Entrée |
| `fatal: 'origin/…' does not appear to be a git repository` | erreur de syntaxe Git | `git push origin nom-de-branche` |
| « l'exécution de scripts est désactivée sur ce système » | Windows bloque les scripts `.ps1` | utiliser `.\test` (fichier `test.cmd`), qui n'est pas concerné |
| `.\test` ou `./test.sh` : « n'est pas reconnu » / « not found » | branche créée avant l'ajout des scripts, ou terminal hors du dépôt | `git switch contribution`, `git pull`, puis `git merge contribution` dans votre branche ; ou `uv run python -m pytest -q` |
| `./test.sh` : « Permission denied » | le fichier a perdu son droit d'exécution | `chmod +x test.sh`, ou `sh test.sh` |
| `LevelError` au lancement | carte invalide (largeur, symbole, départ ou sortie) | lire le message et corriger le JSON |

Pour recharger le PATH dans un terminal PowerShell déjà ouvert, après avoir installé Node.js :

```powershell
$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User')
```
