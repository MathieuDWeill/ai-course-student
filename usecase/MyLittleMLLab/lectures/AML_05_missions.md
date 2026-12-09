# J5 - Six missions pour décider et vérifier

Mathieu Weill. Votre trace personnelle : une décision avant la discussion, une preuve après la vérification, ce que vous avez changé ou conservé.

Numérotez les membres du trinôme de 1 à 3. Les rôles de proposant, vérificateur et rapporteur tournent à chaque mission. Chacun écrit avant la discussion.

## 1. L’appli ouvre dans une minute - Slide 5 - F1

Quel candidat choisissez-vous sous une limite de 50 ms ? Écrivez un nom et deux nombres qui le justifient.

Candidat fictif / AUC / Temps
Rapide / 0,91 / 15 ms
Précis / 0,94 / 180 ms
Équilibré / 0,93 / 45 ms

Avant discussion :

Après vérification, ma preuve :

Ce que je change ou conserve et pourquoi :

## 2. Le dernier train ne vous attend pas - Slide 11 - D2

Vous avez 240 minutes, dont 30 réservées à la préparation. Gardez 3 folds et 2 seeds. Quel nombre maximal de configurations pouvez-vous tester ?

Hypothèse fictive / Valeur
Durée séquentielle par fit / 4 min
Folds par configuration / 3
Seeds à conserver / 2
Durée totale / préparation / 240 min / 30 min

Avant discussion :

Après vérification, ma preuve :

Ce que je change ou conserve et pourquoi :

## 3. La police des folds - Slide 17 - D4

Pour chaque dossier, indiquez si le score peut être conservé comme prédiction OOF dans ce partage.

Ligne prédite / Modèle appris sur / Conserver ?
A3 / B + C / À décider
B2 / A + B / À décider
C4 / A + B / À décider
A1 / A + C / À décider

Avant discussion :

Après vérification, ma preuve :

Ce que je change ou conserve et pourquoi :

## 4. Le sponsor veut le gros modèle - Slide 25 - D6

Le sponsor veut le boosting parce qu’il paraît plus avancé. Répondez en deux phrases : une décision et une preuve avec une limite.

Résultats locaux de référence / AUC moyenne CV
Logistique C = 0,1 / 0,926346
Boosting 80 / 0,895829
Périmètre / 15 000 lignes, 3 folds fixes

Avant discussion :

Après vérification, ma preuve :

Ce que je change ou conserve et pourquoi :

## 5. La file qui déborde - Slide 36 - F3

Douze demandes arrivent par minute. Un seul agent travaille six secondes par demande. Combien restent en attente après dix minutes ?

Scénario fictif régulier / Valeur
Arrivées / 12 demandes/min
Traitement séquentiel / 6 secondes/demande
File initiale / Vide
Durée / 10 min

Avant discussion :

Après vérification, ma preuve :

Ce que je change ou conserve et pourquoi :

## 6. Le comité autorise-t-il la livraison ? - Slide 42 - D12

Chaque trinôme reçoit une demande. Préparez une décision, sa preuve et une limite. Les trois membres parlent lors de la restitution.

Trinôme / Demande du comité
1 / Livrer le boosting parce qu’il est plus complexe
2 / Tester cent moyennes sur les mêmes OOF et annoncer un score indépendant
3 / Présenter nbytes comme la RAM totale
4 / Annoncer une victoire Kaggle avec la seule CV locale

Avant discussion :

Après vérification, ma preuve :

Ce que je change ou conserve et pourquoi :
