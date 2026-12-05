# Scolarité - gestion des inscriptions et des résultats de l'UIN

Fil rouge du cours Programmation Python (Bachelor 3, semestre 5) - Université Islamique du Niger.

## Avancement

- Étape 1 : création du projet et message d'accueil.
- **Étape 2 : saisie des notes d'un étudiant et moyenne d'un module.**

## Étape 2 - Saisie des notes et moyenne

L'application demande l'identité de l'étudiant (nom, matricule), le module et trois notes, puis
affiche la moyenne pondérée : contrôle continu 20 %, projet 20 %, examen 60 %. Les saisies de
texte sont nettoyées dès la lecture (`strip`, `title`, `upper`) et les affichages utilisent des
f-strings.

```bash
uv run main.py
```

Limites connues à ce stade : une note comme 25 ou -3 est acceptée, et un texte à la place d'un
nombre arrête le programme. Le contrôle des notes est ajouté à l'étape 3 ; la gestion des erreurs
de saisie viendra avec les exceptions (chapitre 8).
