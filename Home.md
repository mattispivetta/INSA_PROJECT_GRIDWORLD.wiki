# Gridworld — wiki du groupe

Un petit jeu en Python, construit pendant le cours *Outils numériques* de l'INSA :
le joueur traverse une carte, évite les murs et atteint la sortie. Le **même moteur**
se joue dans un terminal, dans une fenêtre Pygame ou dans un navigateur, où un
**sphinx** peut garder la sortie avec une énigme générée par un LLM.

> ## ⚠️ Avant de modifier le code : [[Git et branches]]
>
> - On ne commite **jamais** directement sur `master` ni sur `contribution`.
> - Chacun travaille sur **sa propre branche** `prénom/issue-sujet`, créée depuis
>   `contribution` à jour.
> - Le travail rejoint `contribution` **uniquement par Pull Request**, avec une CI verte
>   et l'approbation d'un camarade.

## Par où commencer

| Je veux… | Page |
| --- | --- |
| **Savoir comment travailler sur ma branche et faire une PR** | **[[Git et branches]]** |
| Comprendre une issue précise (S0 à S4, S5 à venir) | [[Issues]] |
| Installer le projet sur mon PC | [[Installation]] |
| Jouer (terminal, Pygame, navigateur) | [[Jouer]] |
| **Comprendre comment le jeu fonctionne, du lancement à l'écran** | **[[Fonctionnement du projet]]** |
| Savoir à quoi sert chaque fichier du dépôt | [[Fichiers du projet]] |
| Comprendre comment le code est organisé | [[Architecture]] |
| Comprendre le sphinx et le LLM | [[Sphinx]] |
| Lancer les tests et comprendre la CI | [[Tests et CI]] |
| Récupérer une version livrée | [[Livraison]] |
| Travailler sur S4 (ennemis, étoile) | [[S4]] |
| Une commande ne marche pas | [[Dépannage]] |
| **Réviser le projet avec un QCM interactif** (506 questions techniques corrigées, dont une centaine sur GitHub ; mode examen blanc ; liens vers le code) | **[QCM Gridworld](https://github.com/mattispivetta/INSA_PROJECT_GRIDWORLD/blob/contribution/docs/qcm/qcm-gridworld.html)** |

> Le QCM est un fichier HTML du dépôt (`docs/qcm/`) : clique sur « Download raw file », puis double-clique sur le fichier pour l'ouvrir dans ton navigateur. Tant que la PR n'est pas fusionnée, il est sur la branche `marius/qcm-revision`.

## État du projet

| Séance | Contenu | État |
| --- | --- | --- |
| S0 | Jeu MVC jouable en terminal et Pygame | ✅ |
| S1 | Tests automatisés (pytest) | ✅ |
| S2 | API HTTP, rendu navigateur, sphinx | ✅ |
| S3 | CI GitHub, cartes vérifiées, Ruff, livraison | ✅ sauf la protection des branches (S3-05, à activer par l'admin) |
| S4 | Ennemis, étoile, invincibilité | ✅ S4-01 à S4-05 dans `contribution` (relectures à faire) |
| S5 | Stratégie : faire varier le comportement de robots | 📅 prévue ([[S5]]) |

## Liens utiles

- Guide du cours : <https://davidbert.github.io/OutilsNumeriques/>
- Énoncés : onglet **Issues** du dépôt
- Exécutions de la CI : onglet **Actions**

## Contributeurs

Marie Portal · Eve · Justin Tropis · Chloé Mañas · Oscar Schuler Ruiz · Mattis Pivetta · Marius Rorive
