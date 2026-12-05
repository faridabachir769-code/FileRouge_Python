# Scolarité - gestion des inscriptions et des résultats de l'UIN

Fil rouge du cours Programmation Python (Bachelor 3, semestre 5) - Université Islamique du Niger.

## Avancement

- Étape 1 : création du projet et message d'accueil.
- Étape 2 : saisie des notes d'un étudiant et moyenne d'un module.
- Étape 3 : menu, contrôle des notes, mention et décision.
- Étape 4 : découpage de l'application en fonctions.
- Étape 5 : les résultats d'une promotion.
- **Étape 6 : notes par module et contrôle des inscriptions.**

## Étape 6 - Notes par module et contrôle des inscriptions

L'application gère plusieurs modules avec leurs coefficients. Les données sont réparties en quatre
collections, qui rappellent les tables du schéma `scolarite` ; le matricule joue le rôle de clé
primaire.

| Collection | Type | Contenu |
| --- | --- | --- |
| `COEFFICIENTS` | `dict[str, int]` | pour chaque module, son coefficient |
| `etudiants` | `dict[str, dict[str, str]]` | pour chaque matricule, une fiche (nom, filière) |
| `notes` | `dict[str, dict[str, float]]` | pour chaque matricule, la note de chaque module noté |
| `inscriptions` | `list[tuple[str, str]]` | les couples (matricule, module), tels que saisis |

Menu : relevé de notes d'un étudiant, classement général (moyenne générale pondérée par les
coefficients), étudiants par filière, contrôle des inscriptions.

- Les **dictionnaires** permettent de chercher un étudiant par son matricule sans boucle.
- Les **ensembles** servent au contrôle : `len(set(inscriptions))` compte les inscriptions distinctes,
  et la différence `set(inscriptions) - notees` donne celles qui n'ont pas de note.
- Les **compréhensions** remplacent le schéma « collection vide, boucle, ajout ».
- Les noms de type `Inscription`, `Fiches` et `Notes` rendent les signatures lisibles.

```bash
uv run main.py
```

Avec les données d'exemple, le contrôle signale une inscription saisie deux fois (Kader Seyni -
SGBDR Oracle) et une inscription sans note (Yacouba Tanko - Recherche opérationnelle).

Limites connues, qui annoncent la suite du cours : `main.py` dépasse deux cents lignes et mêle
calculs, données et affichages (modules au chapitre 7) ; les données sont écrites dans le programme
(fichiers au chapitre 9) ; une saisie maladroite arrête encore le programme (exceptions au
chapitre 8).
