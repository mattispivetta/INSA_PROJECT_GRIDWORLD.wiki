# Git et branches

| Branche | Rôle |
| --- | --- |
| `master` | version finale, livrée par la CI |
| `contribution` | branche d'intégration : on part d'elle et on y fusionne les travaux |

Les anciennes branches (`dev`, `correction`, `marie`, `devOs`, `s2`…) ont été supprimées.

## Travailler sur une issue

```sh
git switch contribution
git pull
git switch -c s4-01-ennemis        # une branche par issue
# ... modifications ...
uv run ruff check gridworld tests
uv run python -m pytest -q
git add fichiers-modifiés
git commit -m "S4-01 : classe BaseEnemy et trois ennemis"
git push -u origin s4-01-ennemis
```

Puis sur GitHub : **Pull request** de votre branche vers `contribution`, attendre la
CI verte et l'approbation d'un camarade (**Review changes → Approve**), puis fusionner.
Quand `contribution` est stable, une PR `contribution → master` produit la livraison.

## Pièges fréquents

- `git push origin/contribution` est faux : écrivez **`git push origin contribution`**
  (le dépôt, un espace, la branche).
- Un commentaire « OK » n'est pas une approbation, et l'auteur ne peut pas approuver sa propre PR.
- Avant de commencer, mettez votre branche à jour (`git pull`) pour éviter les conflits.
- Ne commitez pas `.venv/`, `dist/` ni les caches (déjà dans `.gitignore`).
