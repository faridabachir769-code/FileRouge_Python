# Fil rouge Python - Gestion des inscriptions et des résultats de l'UIN

Projet du cours **Programmation Python** (Bachelor 3, semestre 5, année universitaire 2026-2027),
Départements d'Informatique et de Télécommunications, Université Islamique du Niger.

Une même application en ligne de commande, `scolarite`, grandit de chapitre en chapitre : elle gère
les étudiants, les modules, les inscriptions et les notes, à partir du schéma `scolarite` vu en SGBD
et en MERISE/UML.

Auteure : Farida - Enseignant : Mohamed Moubarak Samsoudine Boureima

## Avancement

Chaque étape correspond à un commit et à un **tag** du dépôt. La branche `main` contient la dernière
étape réalisée.

| Étape | Tag | Contenu |
| --- | --- | --- |
| 1 | `etape-01` | Création du projet avec `uv` et message d'accueil |
| 2 | `etape-02` | Saisie des notes d'un étudiant et moyenne pondérée d'un module |
| 3 | `etape-03` | Menu en boucle, contrôle des notes (0 à 20), mention et décision |
| 4 | `etape-04` | Découpage de l'application en fonctions documentées et annotées |
| 5 | `etape-05` | Résultats d'une promotion : classement et statistiques (listes et tuples) |
| 6 | `etape-06` | Notes par module avec coefficients, filières et contrôle des inscriptions (dictionnaires et ensembles) |

Les étapes suivantes seront ajoutées au fur et à mesure du cours.

## Règles de gestion

- Moyenne d'un module : contrôle continu 20 %, projet 20 %, examen 60 %.
- Une note doit être comprise entre 0 et 20.
- Décision : **Validé** si la moyenne atteint 10, **Rattrapage** entre 7 et 10, **Ajourné** en
  dessous de 7.
- Mentions : Excellent (18 et plus), Très bien (16), Bien (14), Assez bien (12), Passable (10),
  Insuffisant (moins de 10).

## Organisation du dépôt

```
scolarite/
    main.py          programme de l'étape courante
    README.md        description de l'étape courante
    pyproject.toml   description du projet (nom, version de Python)
    uv.lock          versions exactes des dépendances, gérées par uv
    .python-version  version de Python du projet (3.14)
```

## Lancer le programme

Avec **uv** (outil du cours), depuis le dossier `scolarite` :

```bash
cd scolarite
uv run main.py
```

Sans `uv`, avec Python 3.12 ou plus récent :

```bash
python3 scolarite/main.py
```

Le menu se quitte avec le choix `0`.

## Consulter une étape précédente

Pour voir le code tel qu'il était à la fin d'une étape, par exemple l'étape 3 :

```bash
git switch --detach etape-03
```

Pour revenir à la dernière version :

```bash
git switch main
```

Sur GitHub, le même résultat s'obtient avec le menu des branches, onglet « Tags ».

## Environnement

- Python 3.14 (compatible 3.15)
- Gestionnaire d'environnements et de dépendances : [uv](https://docs.astral.sh/uv/)
- Analyse et mise en forme du code : [Ruff](https://docs.astral.sh/ruff/)
