# ML avancé - Dix questions pour réviser

Conception pédagogique : Mathieu Weill. Écrit de 30 minutes, cinq de ces dix questions, total sur 5.

## 1. QUID

Que signifient les quatre lettres de QUID et à quoi servent-elles ?

Question : préciser ce que nous cherchons à prédire et pour quel usage. Univers : décrire les observations, les données disponibles au moment de prédire et les cas futurs visés. Indicateurs : définir la métrique, son sens et la référence de comparaison. Décision : choisir une action ou un modèle à partir des résultats, en précisant les limites.

## 2. Train, validation et test

Quel est le rôle du train, de la validation et du test final ?

Le train sert à apprendre les paramètres du modèle et les transformations. La validation sert à comparer les configurations et à choisir. Le test final sert à évaluer une version choisie sans guider de nouveaux réglages. Dans une compétition, test.csv contient généralement les observations sans cible à prédire. Le score public est un retour de la plateforme qui peut lui-même influencer les choix. Il ne garantit pas une évaluation finale indépendante.

## 3. Fuite de données

Qu’est-ce qu’une fuite de données ? Donnez un exemple et une correction.

Une fuite utilise, pour construire ou évaluer le modèle, une information qui ne devrait pas être disponible au moment ou dans les cas de prédiction visés. Exemple : imputer avec une moyenne calculée sur le train et la validation avant le split. Correction : séparer d’abord puis apprendre l’imputation uniquement sur le train. Autre exemple accepté : la même personne apparaît en train et validation alors que nous visons de nouvelles personnes. Correction : séparer par personne.

## 4. Référence simple

Pourquoi comparer son modèle à une référence simple ?

La référence simple donne un point de départ mesuré. Par exemple, prédire la classe majoritaire pour une accuracy, ou la médiane de la cible pour une MAE. Le modèle doit prouver son apport par rapport à cette référence sur les mêmes observations et avec la même métrique. Une complexité supérieure ne garantit pas un meilleur résultat.

## 5. Surapprentissage

Comment reconnaître et limiter le surapprentissage ?

Le modèle apprend trop les particularités des exemples d’entraînement. Un résultat très bon sur le train et sensiblement moins bon sur une validation représentative est un signal possible, sans être à lui seul un diagnostic certain. On peut réduire la complexité, régulariser, ajouter des données pertinentes ou mieux contrôler les essais avec une validation adaptée. On vérifie aussi une éventuelle différence de distribution.

## 6. Validation croisée

Quel est le principe de la validation croisée et son intérêt ?

On répartit les données de développement en plusieurs plis, appelés folds. Chaque pli sert à son tour de validation et le modèle apprend sur les autres. On obtient plusieurs scores, puis on examine leur moyenne et leur dispersion. Cela réduit la dépendance à une seule séparation et montre une partie de la variabilité. Les folds doivent respecter les groupes ou le temps si le problème l’exige. La validation croisée ne corrige pas une fuite déjà présente.

## 7. Prétraitement

Pourquoi apprendre l’imputation et la normalisation sur le train uniquement ?

Ces opérations apprennent des valeurs, comme une médiane ou une moyenne. Si la validation intervient dans leur apprentissage, elle influence la préparation du modèle et la mesure peut devenir trop optimiste. On sépare d’abord. On ajuste le prétraitement sur le train, puis on applique la même transformation à la validation et au test. Un pipeline aide à respecter cet ordre, y compris dans chaque fold.

## 8. Bagging et boosting

Expliquez simplement la différence entre bagging et boosting.

Le bagging apprend plusieurs modèles sur des échantillons tirés avec remise, puis combine leurs prédictions. Il vise notamment à réduire la variance. La forêt aléatoire en est un exemple avec, en plus, de l’aléa sur les variables. Le boosting construit une suite de modèles : chaque nouveau modèle cherche à améliorer les erreurs ou le critère de perte de l’ensemble courant. Les modèles se complètent progressivement. Exemple : le gradient boosting. Aucun des deux ne garantit un gain sur tout problème.

## 9. Score public Kaggle

Pourquoi le score public Kaggle ne suffit-il pas pour choisir un modèle ?

Le score public mesure les prédictions sur les cas utilisés pour ce retour. Ces cas peuvent différer de la validation locale ou de l’évaluation finale. À force de choisir les réglages selon ce score, on peut s’adapter à ces exemples et surapprendre le classement. On choisit avec une validation locale représentative, on garde la trace des expériences et on interprète le score public comme un retour complémentaire.

## 10. Expérience reproductible

Comment comparer deux essais de façon fiable et reproductible ?

Garder les mêmes observations, le même split et la même métrique. Apprendre les prétraitements dans le train. Documenter les données, les variables, les configurations et les versions logicielles. Fixer la graine lorsque cela a un sens, sans la choisir pour embellir le score. Noter le temps, le score, les erreurs et la décision dans le journal. Une différence minime sur un seul split reste incertaine.