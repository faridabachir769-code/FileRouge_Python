# Scolarité - gestion des inscriptions et des résultats de l'UIN

Fil rouge du cours Programmation Python (Bachelor 3, semestre 5) - Université Islamique du Niger.

## Avancement

- Étape 1 : création du projet et message d'accueil.
- Étape 2 : saisie des notes d'un étudiant et moyenne d'un module.
- Étape 3 : menu, contrôle des notes, mention et décision.
- **Étape 4 : découpage de l'application en fonctions.**

## Étape 4 - Découpage en fonctions

Le script de l'étape 3 est réécrit en fonctions, sans rien changer à ce que voit l'utilisateur.

| Famille | Fonctions |
| --- | --- |
| Calcul (ni saisie ni affichage) | `calculer_moyenne`, `determiner_mention`, `determiner_decision` |
| Saisie | `saisir_note` (remplace les trois boucles identiques) |
| Affichage | `afficher_entete`, `afficher_releve`, `afficher_bareme` |
| Coordination | `traiter_etudiant` (un étudiant), `main` (le menu) |

Toutes les fonctions ont une docstring et des annotations de type. Les seuils, les poids et les
bornes des notes sont des constantes en tête de fichier. Le fichier se termine par
`if __name__ == "__main__": main()`.

```bash
uv run main.py
```

Les fonctions de calcul se testent dans le mode interactif, depuis le dossier du projet :

```
$ uv run python
>>> from main import calculer_moyenne, determiner_mention
>>> determiner_mention(calculer_moyenne(19, 18, 18.5))
'Excellent'
>>> determiner_mention(9.99)
'Insuffisant'
```

Limite connue : l'application ne traite qu'un étudiant à la fois et oublie ses notes après
l'affichage du relevé (listes et tuples à l'étape 5).
