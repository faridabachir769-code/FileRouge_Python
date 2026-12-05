# Scolarité - gestion des inscriptions et des résultats de l'UIN

Fil rouge du cours Programmation Python (Bachelor 3, semestre 5) - Université Islamique du Niger.

## Avancement

- Étape 1 : création du projet et message d'accueil.
- Étape 2 : saisie des notes d'un étudiant et moyenne d'un module.
- Étape 3 : menu, contrôle des notes, mention et décision.
- Étape 4 : découpage de l'application en fonctions.
- **Étape 5 : les résultats d'une promotion.**

## Étape 5 - Les résultats d'une promotion

Chaque résultat est un tuple `(matricule, nom, moyenne)`, de type `Resultat`. La promotion est une
liste de résultats : `creer_promotion_exemple` fournit six résultats d'exemple (notes inventées)
pour essayer l'application sans tout ressaisir.

Fonctions de calcul ajoutées :

- `classer` : renvoie une **nouvelle** liste triée par moyenne décroissante (`sorted`, pas `sort`) ;
- `calculer_moyenne_classe` : moyenne générale de la promotion ;
- `compter_decisions` : nombre d'étudiants validés, en rattrapage et ajournés.

Menu : ajouter un étudiant, afficher le classement, afficher les statistiques (effectif, moyenne de
la classe, meilleure et plus basse moyennes, décisions, taux de réussite).

```bash
uv run main.py
```

La promotion est créée dans `main` et transmise en argument aux fonctions : il n'y a pas de variable
globale. Limite connue : le tuple ne garde que la moyenne (les trois notes sont perdues) ; le
dictionnaire de l'étape 6 y remédie.
