# Scolarité - gestion des inscriptions et des résultats de l'UIN

Fil rouge du cours Programmation Python (Bachelor 3, semestre 5) - Université Islamique du Niger.

## Avancement

- Étape 1 : création du projet et message d'accueil.
- Étape 2 : saisie des notes d'un étudiant et moyenne d'un module.
- **Étape 3 : menu, contrôle des notes, mention et décision.**

## Étape 3 - Menu, contrôle des notes, mention et décision

- Menu qui revient après chaque opération : saisir les notes d'un étudiant, afficher le barème
  des mentions, quitter.
- Une note qui n'est pas comprise entre 0 et 20 est refusée et redemandée.
- Mention selon la moyenne : Excellent (18 et plus), Très bien (16), Bien (14), Assez bien (12),
  Passable (10), Insuffisant (moins de 10).
- Décision : **Validé** si la moyenne atteint 10, **Rattrapage** entre 7 et 10, **Ajourné** en
  dessous de 7.

```bash
uv run main.py
```

Limite connue : un texte à la place d'un nombre arrête encore le programme (exceptions au
chapitre 8). Le script est long et comporte plusieurs boucles de saisie identiques : il sera
découpé en fonctions à l'étape 4.
