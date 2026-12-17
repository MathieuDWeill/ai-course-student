# Démarrer J6 - Une compétition Kaggle avec QUID

Conception pédagogique : Mathieu Weill.

## À ouvrir

1. `notebooks/AML_06_atelier.ipynb` : parcours C0 à C4.
2. `MISSIONS_J6.pdf` : les quatre points de contrôle.
3. `lectures/AML_06_cours.pdf` : explications rédigées.
4. `lectures/AML_Revision_10_Questions.pdf` : les réponses à apprendre pour l’écrit.

Télécharger le kit J6, puis extraire dans un nouveau dossier. Aucun git pull requis. Le nouveau parcours ne dépend pas de runs/J5. Conserver vos anciens dossiers séparément.

## PC Windows (PowerShell)

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-j56.txt
.\.venv\Scripts\python.exe -m jupyter lab
```

## macOS ou Linux

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install -r requirements-j56.txt
./.venv/bin/python -m jupyter lab
```

Ouvrir Jupyter depuis le dossier MyLittleMLLab extrait. Choisir le noyau Python de cet environnement.

## Le contrat de la journée

Choisir une compétition accessible, faire valider QUID et le protocole, mesurer une référence, tester des améliorations, réaliser une soumission puis défendre la décision. Les règles et la disponibilité de la soumission se vérifient dans la compétition choisie. Aucun classement entre scores de compétitions différentes.

Le notebook démarre en **DEMO fictive** pour vérifier le parcours. Le CSV DEMO ne doit jamais être soumis. Pour votre compétition, passer DEMO=False et compléter cible, chemins, métrique, split et justification. PROTOCOL_APPROVED=True uniquement après le point C1.

Gabarit fourni : CSV tabulaires, une cible, un identifiant unique, sample_submission avec exactement l’identifiant puis la cible, et mêmes identifiants dans le même ordre que le test. Accuracy, F1 macro, ROC AUC binaire, MAE, RMSE ou RMSLE selon la compétition. Autre format, probabilité multiclasse, texte ou image : adapter avec le professeur avant les entraînements. Une colonne à plus de 500 catégories impose une adaptation du prétraitement.

Placer vos données autorisées dans `data/ma_competition/` ou adapter les chemins. La compétition peut demander d’autres noms ou formats. Les données réelles ne sont pas redistribuées dans le kit.

## Les quatre contrôles

- **C1 :** QUID, accès, métrique, format et split validés.
- **C2 :** référence, premier modèle, CSV contrôlé et première soumission ou blocage documenté.
- **C3 :** journal d’essais comparables, hypothèses et décision provisoire.
- **C4 :** version figée, soumission finale, dossier et soutenance QUID.

Les sorties locales se trouvent dans `runs/J6_competition`. Aucun accès distant automatique. Déposer le CSV réel dans l’interface de la compétition et conserver le statut et le score effectivement reçus. Un blocage externe reste documenté, sans score inventé.

## À remettre

Notebook, README de reproduction, journal_QUID.json, experiences.csv, CSV final et preuve du statut Kaggle, support de soutenance QUID, bilan individuel. Retirer les secrets et respecter les règles de redistribution des données. Chacun explique une décision. Les rôles pilote et vérificateur qui tient le journal tournent.

## Option après le projet

L’ancien atelier de livraison et API reste dans `notebooks/AML_06_livraison_option.ipynb`, avec `DEMARRER_J6_LIVRAISON_OPTION.md`. Il dépend des artefacts J5 et de ses données officielles. Il ne fait pas partie du parcours obligatoire de la compétition libre.

## Limites de vérification

Le notebook générique est vérifié localement avec des données fictives de contrôle. Cela ne valide pas les données, la métrique ou la soumission de toute compétition choisie. La compétition réelle passe donc par le point C1. Aucun score Kaggle distant n’est produit ou certifié par ces tests locaux.
