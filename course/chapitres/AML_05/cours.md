# J5 — Vous attendez combien ?

Conception pédagogique : Mathieu Weill.

Repères D1 à D12 communs au notebook, à la projection et au guide.

## Vocabulaire de départ

ML signifie machine learning, ou apprentissage automatique : apprendre une règle à partir d’exemples pour produire des réponses sur d’autres observations.

QUID signifie question, univers, indicateurs, décision. Nous précisons ce que nous cherchons, à quels cas cela s’applique, ce que nous mesurons et l’action envisagée.

L’apprentissage, aussi appelé entraînement, ajuste les paramètres du modèle à partir des exemples autorisés.

La référence, ou baseline, est la solution de départ dont nous mesurons le résultat pour juger les autres propositions.

Un modèle est une règle de calcul dont l’apprentissage ajuste les réglages internes à partir d’exemples.

Un paramètre est un réglage interne appris sur les exemples. Un coefficient est ici un nombre appris qui pondère la contribution d’une variable.

Une observation est un cas du jeu de données, généralement une ligne : ici, un paiement décrit par ses propriétés.

Une variable décrit une propriété d’une observation, par exemple le montant d’un paiement. Dans un tableau de données, elle occupe généralement une colonne.

Un jeu de données, ou dataset, est un ensemble organisé d’observations que nous utilisons pour un travail précis.

## 2. Trois actes, un choix à défendre

Un récit, des preuves et six missions accompagnées

D’abord, nous choisissons pour un usage réel dans notre scénario. Ensuite, nous construisons une comparaison que nous pouvons défendre. Enfin, nous regardons ce que le choix coûte quand il est utilisé. Les trois actes gardent les étapes du notebook et les six missions.

### Vocabulaire

Un notebook Jupyter réunit du texte et du code par cellules. Son noyau est le programme Python qui exécute les cellules et conserve les variables en mémoire.

Python est le langage de programmation utilisé pour écrire les calculs de nos notebooks.

Question à expliquer : Quelle trace annonce notre intention avant le calcul ?

## 3. Cinquante millisecondes pour décider

Le délai fictif de notre application de films

Cinquante millisecondes. C’est le délai que nous avons choisi pour notre cas fictif. Il ne décrit pas une norme de toutes les applications. Il fixe simplement la règle de notre expérience. La question devient concrète : parmi les solutions qui terminent à temps, laquelle sert le mieux notre objectif ? Nous allons faire ce choix avant de lancer le notebook. Ensuite seulement, nous vérifierons nos raisons.

### Vocabulaire

Un hyperparamètre est un réglage choisi avant l’apprentissage, puis conservé pendant cet apprentissage.

Le mot score peut désigner la valeur produite pour une observation, ou le résultat d’une métrique sur un ensemble. Nous préciserons lequel nous lisons.

Kaggle est une plateforme qui héberge notamment des jeux de données, des notebooks et des compétitions où les participants comparent leurs prédictions.

La latence est le délai d’une opération dont nous précisons les limites. Une milliseconde vaut un millième de seconde.

Une métrique est une règle de calcul qui résume une propriété. Il faut nommer ce qu’elle mesure et dans quel sens un résultat est préférable.

Question à expliquer : Que jugez-vous quand vous dites que la recommandation est bonne ?

## 4. Ce que vous choisissez, ce que le modèle apprend

C est fixé avant le calcul. Les coefficients sont appris pendant le fit.

Regardez les deux zones. À gauche, nous choisissons C avant de lancer le calcul. À droite, les coefficients portent un point d’interrogation parce que le modèle doit les apprendre. La flèche représente cet apprentissage. Nous ne recopions pas des coefficients arbitraires pour tester une nouvelle valeur de C : chaque essai les réapprend.

### Vocabulaire

Un fit est un appel d’apprentissage. Il ajuste un modèle sur les données transmises à cet appel.

Un fold est un paquet de lignes utilisé dans un partage de validation croisée. Il sert à la validation à un passage, puis peut servir à l’apprentissage à un autre.

Une probabilité est une valeur entre zéro et un. Un modèle est bien calibré si les fréquences réelles correspondent aux probabilités annoncées dans le contexte évalué. Cette correspondance demande une vérification.

La régularisation pénalise certaines solutions pendant l’apprentissage. Dans notre régression logistique, un C plus petit impose une pénalisation plus forte des grands coefficients.

La régression logistique combine des variables avec des coefficients et transforme le résultat en score entre zéro et un. Nous l’utilisons ici pour classer deux catégories.

Un candidat est une solution que nous évaluons. Sa configuration fixe sa famille de modèle et ses hyperparamètres pour cet essai.

Une validation évalue un candidat sur des lignes tenues à l’écart de son apprentissage. Si nous utilisons ces résultats pour choisir, ils font partie du développement.

CV signifie validation croisée : nous répétons l’apprentissage et la validation selon plusieurs partages annoncés.

Une catégorie est une modalité comme action ou comédie. Son nom ne définit pas un ordre numérique. Une catégorie inconnue n’existait pas dans les exemples d’apprentissage.

Question à expliquer : C est-il appris automatiquement pendant ce fit ?

## 5. Trois candidats pour un seul délai — F1

Exemple fictif. La réponse doit arriver en 50 ms au maximum.

Voici trois candidats fictifs pour la démonstration. Rapide répond en quinze millisecondes avec une AUC de zéro virgule quatre-vingt-onze. Précis atteint zéro virgule quatre-vingt-quatorze, mais prend cent quatre-vingts millisecondes. Équilibré atteint zéro virgule quatre-vingt-treize en quarante-cinq millisecondes. Je vous laisse choisir avant de connaître mon avis. Le contrat impose cinquante millisecondes. Écrivez un nom et une raison. Aucun de ces chiffres ne vient de notre tournoi Kaggle. Nous construisons un cas assez petit pour contrôler le choix.

### Vocabulaire

Une classe est une catégorie à prédire. Le label est la réponse connue pour un exemple, par exemple fraude ou absence de fraude. La vérité terrain désigne cette réponse de référence.

Binaire signifie que nous distinguons deux classes, ici les labels zéro et un.

La ROC-AUC mesure le classement des deux classes à partir des scores. En binaire, elle correspond aux paires positif-négatif correctement ordonnées, avec une demi-contribution des égalités. Elle ne donne pas un pourcentage de décisions correctes.

Question à expliquer : Quel candidat choisissez-vous sous une limite de 50 ms ? Écrivez un nom et deux nombres qui le justifient.

## 6. La nuit change la règle — F1

Les mêmes scores peuvent conduire à un autre choix

Nous gardons les mêmes trois modèles et les mêmes scores. Je change une seule chose : le résultat peut être préparé pendant la nuit. Le modèle qui dépassait notre délai immédiat redevient possible dans ce scénario. La qualité des modèles n’a pas changé entre ces deux diapositives. Notre usage a changé. C’est la première idée à garder : annoncer l’usage avant de choisir l’indicateur et le candidat.

### Vocabulaire

Une moyenne pondérée combine des valeurs selon leur poids. Avec deux poids de 0,5, nous additionnons les deux scores puis divisons par deux.

Question à expliquer : Pourquoi le choix peut-il passer d’Équilibré à Précis ?

## 7. Quel paiement regarder en premier ? — D1

Exemple fictif : des propriétés en entrée, un score par paiement

Suivez le trajet de gauche à droite. Les propriétés du paiement entrent dans le modèle déjà entraîné. Le modèle donne ensuite un score de suspicion pour chaque identifiant. Les scores du dessin sont fictifs. Pour évaluer le classement, nous comparons ensuite ces scores aux vrais labels sur les lignes de validation. Ces labels ne font pas partie des entrées au moment de prédire.

### Vocabulaire

Le CPU est le processeur général de l’ordinateur. Un GPU réalise efficacement certains calculs en parallèle. Notre atelier de référence utilise le CPU.

Une empreinte SHA-256 est un résumé calculé à partir du contenu d’un fichier ou d’une liste. Elle permet de comparer ce contenu à une valeur attendue.

Un identifiant sert à reconnaître une observation. Il permet de rattacher un score à la bonne ligne même quand les tableaux ne sont pas dans le même ordre.

Un chemin indique où se trouve un fichier. La racine du laboratoire est son dossier de départ, à partir duquel nous retrouvons notamment notebooks et mllab.

Local signifie que le calcul se déroule sur notre machine ou dans notre environnement de travail. Distant signifie qu’il se déroule sur une autre machine, comme un service Kaggle.

Un environnement regroupe Python et les versions de bibliothèques nécessaires. Une bibliothèque est du code réutilisable. Sa version identifie l’édition utilisée.

Question à expliquer : Peut-on appeler le contrôle déjà consulté un test final indépendant ?

## 8. Votre expérience commence ici — D1

GitHub étudiant → AML_05 → kit J5 → notebooks/AML_05_atelier.ipynb

Téléchargez le kit J5 et ouvrez le notebook nommé AML zéro cinq atelier. Il contient les repères D1 à D12. Ces mêmes repères figurent ici et dans le PDF. Le kit conserve le laboratoire, ajoute les fonctions nécessaires et ne contient pas les données officielles. Si vous partez du ZIP, aucun git pull n’est nécessaire. Extrayez le kit dans un nouveau dossier et suivez le guide pour retrouver les trois CSV. Nous exécutons D1 ensemble avant de continuer.

### Vocabulaire

CSV est un format de texte qui représente un tableau, avec des séparateurs entre les valeurs et des lignes pour les observations.

Un module est un ensemble de code Python réutilisable. Une instruction import le charge pour accéder à ses fonctions.

Un contrat précise ce qu’un programme accepte en entrée et promet en sortie. Un invariant est une propriété que le résultat doit toujours respecter dans ce contrat.

Une archive ZIP rassemble plusieurs fichiers dans un seul paquet. Sa liste de contenu doit correspondre aux opérations que nous voulons transmettre.

https://github.com/MathieuDWeill/ai-course-student/blob/main/course/seances/AML_05.md

Question à expliquer : Quel repère ouvrez-vous maintenant ?

## 9. Les mêmes lignes font-elles la même épreuve ? — D1

Une même taille de tableau ne garantit pas les mêmes observations

Les deux papiers montrent chacun une liste d’identifiants. Dans le premier, nous avons dix-huit, douze et vingt-sept. Dans le second, le dernier identifiant est trente et un. Les deux listes ont trois lignes, mais elles ne sont pas identiques. Une empreinte permet de comparer leur contenu attendu. Le dessin ne présente pas une empreinte réelle : les libellés différents indiquent seulement que ces listes différentes doivent être vérifiées.

### Vocabulaire

Un réseau de neurones combine des unités de calcul dont l’entraînement ajuste les paramètres. Une époque est un passage sur les données d’apprentissage dans cette organisation du calcul. Le mot réseau peut aussi désigner une liaison entre ordinateurs, selon le contexte.

Un octet contient huit bits. La RAM est la mémoire de travail du programme. NumPy est une bibliothèque de calcul sur des tableaux. Leur attribut nbytes compte la mémoire des valeurs du tableau, pas toute la RAM du programme.

Un bit est une unité d’information qui peut prendre la valeur zéro ou un. Un octet regroupe huit bits.

Question à expliquer : La limite de lignes est-elle une métrique de qualité ?

## 10. Apprendre vient avant prédire — D2

Le fit ajuste le modèle. La prédiction utilise ce modèle appris.

Le trajet du haut montre les exemples accompagnés de leurs labels. Ils servent au fit et donnent un modèle appris. Le trajet du bas part d’un nouveau paiement et utilise ce modèle pour produire un score. Nous n’utilisons pas le label du nouveau paiement dans cette seconde opération. Une époque, quand l’algorithme utilise ce vocabulaire, se déroule à l’intérieur de l’apprentissage.

### Vocabulaire

Dans le vocabulaire ML, train désigne les lignes autorisées pour apprendre. Le train d’un fold change selon le paquet gardé pour validation.

Le boosting construit un ensemble par étapes successives. Chaque étape cherche à améliorer l’objectif d’apprentissage de l’ensemble courant.

L’inférence applique un modèle déjà entraîné pour produire des sorties. Predict_proba renvoie ici les scores estimés des classes.

Question à expliquer : Quatre candidats sur trois folds représentent combien de fits ?

## 11. 72 entraînements avant le départ — D2

Exemple fictif. Votre recherche complète demande 4 h 48 de fits séquentiels.

Maintenant, imaginons que le train vous ramène chez vous dans quatre heures. Le calcul a son propre rythme. Il ne sait pas que vous devez partir. Le plan proposé accumule soixante-douze entraînements. À quatre minutes chacun, vous avez déjà dépassé le temps disponible, avant les autres tâches. Votre travail d’ingénieur commence avant le bouton exécuter. Nous allons garder un protocole utile et rendre le plan réalisable.

### Vocabulaire

Une seed est une graine numérique qui initialise les tirages pseudo-aléatoires. La conserver aide à reproduire le partage dans un environnement donné.

Question à expliquer : Vous avez 240 minutes, dont 30 réservées à la préparation. Gardez 3 folds et 2 seeds. Quel nombre maximal de configurations pouvez-vous tester ?

## 12. Quatorze fits, un plan annoncé — D2

2 fits techniques + 12 fits CV = 14 fits en J5.

Nous limitons volontairement la recherche. Deux petits entraînements vérifient d’abord que le chemin technique fonctionne. Ensuite, quatre candidats passent sur trois folds identiques. Nous n’ajoutons pas de recherche de poids pour la moyenne. J6 entraînera uniquement le candidat retenu sur le train de développement : un fit pour un modèle seul, deux pour la combinaison prévue. Écrire ces coûts maintenant permet de comparer le programme au travail réellement effectué.

### Vocabulaire

Le refit réentraîne le candidat déjà choisi, avec ses réglages figés, sur les données de développement prévues pour la livraison.

Question à expliquer : Les deux petits fits techniques remplacent-ils la CV ?

## 13. Avant le résultat, écrire la question — D2

Nous annonçons les candidats, la comparaison et la limite de calcul

Le papier de gauche représente le plan enregistré avant de lancer. Le calcul se déroule au milieu. Le papier de droite représente les résultats que nous lirons ensuite. Cette chronologie empêche de raconter après coup que nous avions prévu seulement le candidat gagnant. Le JSON conserve la trace du plan. Nous pouvons ensuite comparer ce plan à ce qui a réellement tourné.

### Vocabulaire

JSON est un format de texte qui conserve des clés et des valeurs, par exemple le nom du candidat choisi et ses réglages.

Une clé nomme un champ, comme montant. Le schéma décrit les champs attendus et les contraintes que leurs valeurs doivent respecter.

Question à expliquer : Pourquoi l’enregistrer avant le tournoi ?

## 14. Le premier essai vérifie le chemin — D3

Le petit test vérifie le fonctionnement du calcul

La cuillère représente un petit échantillon de vérification. La grande casserole représente le calcul plus coûteux que nous voulons préparer. Le petit test répond à une question technique : le pipeline accepte-t-il les données et produit-il des scores au bon format ? Il ne répond pas à la question de qualité sur de nouveaux cas. Pour cela, nous utiliserons le protocole de validation annoncé.

### Vocabulaire

Le prétraitement prépare les entrées avant le modèle, par exemple en remplaçant les valeurs manquantes ou en représentant les catégories par des nombres.

L’encodage transforme une catégorie en représentation numérique exploitable par le modèle, selon une règle conservée après l’apprentissage.

Un pipeline enchaîne les transformations des entrées puis le modèle dans un même objet, avec les règles apprises à conserver pour les futures prédictions.

NLP désigne le traitement automatique du langage. Une représentation transforme une entrée, comme une phrase, en valeurs exploitables par un modèle. Un embedding est une représentation par un vecteur appris.

Un vecteur est une liste ordonnée de nombres. Sa dimension est ici le nombre de valeurs de cette liste.

Question à expliquer : Cent scores corrects dans leur format suffisent-ils à choisir le modèle ?

## 15. Le calcul termine. Et ensuite ? — D3

Deux fits terminés, deux sorties de 100 valeurs ; la généralisation reste à mesurer.

Un programme peut terminer sans fournir un modèle utile. Le succès technique signifie que les entrées et les calculs sont cohérents pour cet essai. Il ne mesure pas la capacité à traiter de nouveaux cas. Nous gardons donc deux formulations distinctes : le calcul fonctionne et le modèle améliore l’AUC. La première peut être vraie alors que la seconde est fausse. Aujourd’hui, vous devez pouvoir dire laquelle vous avez vérifiée.

### Vocabulaire

La généralisation est la capacité à traiter correctement de nouveaux cas, qui n’ont pas servi à apprendre.

NaN représente une valeur numérique absente ou indéfinie. Un nombre fini exclut NaN et les infinis. Ce contrôle évite de transmettre une sortie numérique inutilisable.

Question à expliquer : Quel mot manque à « mon modèle marche » ?

## 16. Le pronostic connaît déjà le résultat — F2

Le pronostic doit partir avant le match

Voici un pronostic qui impressionne tout le monde. Il connaît la forme des équipes. Il connaît le terrain. Et il connaît les buts du match qu’il doit prédire. Le chiffre peut être excellent. Pourtant, nous n’avons pas résolu la question posée avant le coup d’envoi. Nous avons laissé entrer une information du futur. Regardez la ligne du temps : la première vérification porte sur le moment où chaque information devient disponible.

Question à expliquer : Quelle variable faut-il retirer du pronostic avant match ?

## 17. Prédire sans avoir appris cette ligne — D4

Trois paquets. À chaque passage, le paquet orange reste à prédire.

Lisez les trois bandes de haut en bas. Au premier passage, A est orange : nous apprenons seulement sur B et C. Au deuxième passage, nous apprenons sur A et C pour prédire B. Au troisième passage, nous apprenons sur A et B pour prédire C. Les blocs verts sont les lignes autorisées pour apprendre les transformations et le modèle. Chaque paquet reçoit ainsi une seule validation dans ce partage.

### Vocabulaire

L’imputation remplace une valeur manquante selon une règle. Dans ce pipeline, la règle est apprise sur les données d’apprentissage puis conservée pour prédire.

OOF signifie hors fold : chaque score est produit par un modèle et ses transformations qui n’ont pas appris la ligne prédite dans le passage correspondant.

Question à expliquer : Pour chaque dossier, indiquez si le score peut être conservé comme prédiction OOF dans ce partage.

## 18. Trois paquets de validation — D4

Le compteur vaut 1 partout ; les trois validations contiennent les deux classes.

Nous lançons D4 et lisons les tailles. À quinze mille lignes, les trois validations ont cinq mille observations chacune et les trains de fold dix mille. La stratification essaie de conserver la proportion des classes ; elle ne crée pas de nouvelles fraudes et ne remplace pas une séparation chronologique si l’usage l’exige. Nous travaillons ici dans le protocole pédagogique annoncé. Lire les effectifs évite de comparer des AUC calculées sur des parties incompatibles.

### Vocabulaire

Un split est une séparation des observations en parties ayant des rôles différents, par exemple apprendre et évaluer.

La stratification cherche à conserver des proportions de classes proches dans les parties du partage. Elle ne remplace pas un partage par date ou par source quand l’usage l’exige.

Question à expliquer : La stratification prouve-t-elle que le split est adapté au futur ?

## 19. Quatre candidats, quatre questions — D5

Trois niveaux de régularisation et le boosting déjà connu.

Nous n’essayons pas simultanément une nouvelle architecture, un nouveau split et une nouvelle métrique. Les trois régressions logistiques ne diffèrent que par C. Le boosting répond à une autre comparaison, déjà introduite en J3, avec ses paramètres fixés. Ce tableau ne permet pas d’attribuer tout écart entre boosting et logistique à un seul hyperparamètre : ce sont deux familles différentes. Il permet en revanche une comparaison contrôlée entre les trois valeurs de C.

Question à expliquer : Quelle comparaison isole ici le changement de C ?

## 20. C règle la force du frein — D5

Dans notre logistique, petit C impose une pénalisation plus forte

Les trois règles représentent les trois réglages de C. Le point proche du mot fort correspond à C égal à 0,01. C égal à 0,1 reste notre référence. Le point proche de faible correspond à C égal à 1. Les positions illustrent seulement l’ordre de force de régularisation, sans prétendre mesurer une distance physique. Nous devons toujours regarder la validation pour savoir quel réglage aide.

### Vocabulaire

La pénalisation L2 ajoute au coût d’apprentissage un terme fondé sur la somme des carrés des coefficients. Par exemple, deux coefficients de 2 et 3 donnent une somme de carrés de 4 plus 9, soit 13, avant le facteur de pénalisation. Elle décourage les grands coefficients.

Question à expliquer : C=0,01 impose-t-il plus ou moins de régularisation que C=0,1 ?

## 21. Lancer le tournoi prévu — D5

12 fits CV ; pipeline appris séparément dans chaque fold.

Nous avons maintenant assez de contrôles pour lancer. Ne modifiez pas les candidats pendant le calcul. Le code crée une nouvelle copie du pipeline pour chaque fold, apprend seulement sur son train puis écrit les scores de validation à leur place. Une copie indépendante évite de conserver des paramètres appris sur une autre partie. Si le calcul échoue, notez le candidat et le message. Relancer sans lire l’erreur n’est pas une stratégie d’optimisation.

### Vocabulaire

Assert demande à Python de vérifier une condition. Si elle est fausse, le programme s’arrête avec une erreur pour signaler le contrôle non respecté.

Cloner le pipeline crée ici une copie non entraînée avec les mêmes réglages, pour apprendre indépendamment dans chaque fold.

```text
oof, scores, fold_models = tournament(ctx, RUN)
assert len(scores) == 12
display(summary(scores))
```

Question à expliquer : Pourquoi recréer le modèle pour chaque fold ?

## 22. La référence reste devant — D5

Valeurs de la vérification CPU, profil 15 000 lignes ; vos durées peuvent varier.

Nous avons annoncé le plan. Nous avons conservé les lignes et les folds. Nous avons laissé les modèles apprendre. Voici le résultat de notre exécution locale de référence : la solution de départ reste devant.  Ce résultat peut paraître moins spectaculaire qu’un nouveau vainqueur. Il permet pourtant une décision utile : nous pouvons éviter de livrer une variante qui n’a pas gagné la comparaison prévue.

### Vocabulaire

Un seuil est une limite qui transforme un score en décision. Avec un seuil de 0,5, nous annonçons ici positif quand le score atteint ou dépasse 0,5.

Question à expliquer : Quel candidat apporte ici le meilleur classement moyen ?

## 23. Une moyenne cache trois histoires — D6

Trois folds → trois comparaisons, pas une promesse.

Une moyenne résume plusieurs résultats. Elle peut cacher un gain présent seulement dans un fold ou une perte régulière. Nous regardons donc les trois scores, avec les mêmes lignes pour chaque candidat. Un écart positif signifie meilleur que la référence dans ce fold ; un écart négatif signifie moins bon. Nous ne prenons pas la dispersion de trois nombres pour un intervalle de confiance. C’est un outil de lecture, pas une preuve statistique complète.

### Vocabulaire

La dispersion décrit l’étalement des valeurs. Un intervalle de confiance demande une méthode statistique et ses hypothèses. L’étalement de trois folds ne constitue pas automatiquement un tel intervalle.

Question à expliquer : Que signifie un écart de −0,01 à la référence ?

## 24. Regarder chaque écart — D6

Les écarts comptent autant que la moyenne

Prenez un candidat et suivez sa ligne dans les trois folds. N’additionnez pas directement des pourcentages d’erreurs et des points d’AUC : ce ne sont pas les mêmes quantités. Demandez-vous si le changement va dans le même sens et s’il vaut la complexité ajoutée. La décision peut aussi dépendre d’une contrainte de temps, mais nous devons la mesurer et annoncer la règle. Nous ne changeons pas la règle après lecture pour favoriser un candidat.

Question à expliquer : Un écart moyen minuscule suffit-il à justifier une livraison plus complexe ?

## 25. Le sponsor veut le gros modèle — D6

Mission 4 : répondez au sponsor avec une preuve

Je vais maintenant jouer le sponsor. J’ai payé une belle machine, j’aimerais voir un modèle impressionnant. Votre rôle consiste à me répondre avec les résultats que nous venons de lire. Vous avez le droit de conserver la référence. Vous devez aussi me dire jusqu’où votre preuve s’applique. La mission commence par une réponse personnelle, puis vous préparerez votre justification à trois.

Question à expliquer : Le sponsor veut le boosting parce qu’il paraît plus avancé. Répondez en deux phrases : une décision et une preuve avec une limite.

## 26. Deux avis peuvent corriger des erreurs différentes — D7

Le jouet D7 combine deux avis sur les mêmes quatre cas.

Deux amis peuvent avoir des goûts différents. Leur avis commun peut parfois être utile, mais additionner deux avis ne crée aucune vérité. Nous allons rendre cette idée calculable sur les quatre paiements fictifs de D7. A et B se trompent chacun sur une ligne normale différente. Nous pouvons examiner une moyenne de leurs scores. La preuve attendue porte sur ces quatre lignes. Puis nous reviendrons aux vraies OOF pour vérifier si le mécanisme aide réellement. Gardez cette séparation entre une illustration construite et un résultat évalué.

### Vocabulaire

Un faux positif est un cas normal annoncé positif au seuil choisi. Il peut déclencher une fausse alerte.

Question à expliquer : Pourquoi regarder les lignes des erreurs plutôt que leur seul nombre ?

## 27. Quatre lignes pour comprendre la moyenne — D7

Même poids pour A et B ; le seuil reste une décision distincte.

Pour la première ligne, zéro virgule un plus zéro virgule sept, divisé par deux, donne zéro virgule quatre. Pour la deuxième, nous obtenons zéro virgule quarante-cinq. Les deux scores sont sous le seuil de moitié, donc les fausses alertes disparaissent dans ce jouet. Ce n’est pas une loi générale. La moyenne peut aussi déplacer un score correct du mauvais côté du seuil. Nous testons un mécanisme visible avant de revenir aux données officielles.

Question à expliquer : La moyenne du deuxième exemple vaut-elle 0,9 ?

## 28. Le jouet a zéro erreur — D7

Au seuil 0,5 : A fait 1 erreur, B fait 1 erreur, la moyenne 0 dans ce jouet.

Sur quatre lignes fabriquées, la moyenne corrige les erreurs des deux modèles. Le mécanisme est clair et le résultat est séduisant. C’est le moment où nous pourrions nous raconter une histoire trop vite. Nous avons construit ce petit exemple pour comprendre une possibilité. Il nous reste à vérifier si cette possibilité aide sur les vraies observations du tournoi. Gardez cette attente avant la diapositive suivante.

Question à expliquer : Pourquoi ne pas annoncer déjà que l’ensemble est meilleur ?

## 29. Le jury finit par devenir familier — D8

Une validation réutilisée apprend aussi à guider nos choix

À gauche, nous proposons successivement beaucoup de variantes. Au milieu, les mêmes personnes représentent les mêmes observations de validation. À force de regarder leur réaction, nous adaptons notre choix à ce jury. Le groupe de droite représente de nouveaux cas, encore non observés. Le dessin explique pourquoi une sélection répétée peut être trop favorable sur le développement. Il ne chiffre pas la taille de cet effet.

### Vocabulaire

Le surapprentissage est une adaptation aux particularités des exemples utilisés qui réduit la qualité sur d’autres cas. Il peut aussi toucher le choix parmi beaucoup de variantes sur la même validation.

Question à expliquer : Un essai presque gratuit en calcul est-il gratuit en risque de suradaptation ?

## 30. Le gain du jouet disparaît sur les vraies données — D8

La moyenne 50/50 est un cinquième candidat ; elle n’ajoute aucun fit.

Nous revenons aux données de la compétition et au protocole annoncé. La moyenne fixe ne dépasse pas la référence dans cette exécution. Le contraste avec le jouet est utile. Une explication plausible nous donne une hypothèse. La validation nous aide à décider pour ce candidat précis. Nous pouvons garder l’idée générale des ensembles et abandonner cette combinaison particulière.

Question à expliquer : L’absence de gain signifie-t-elle que le code est faux ?

## 31. Deux calculs, deux résumés — D8

La règle de sélection reste la moyenne des AUC par fold

La première ligne calcule une AUC séparément dans chaque paquet, puis fait la moyenne de ces trois nombres. La seconde ligne rassemble les scores OOF et calcule une seule AUC. Ce calcul compare aussi des paires venues de folds différents. Les opérations diffèrent. Nous gardons pour la sélection celle annoncée dans notre plan, même si une autre donne un résultat plus flatteur.

Question à expliquer : Quel nombre doit décider dans cet atelier ?

## 32. Bien classer ne fixe pas le seuil — D8

Exemple fictif : une fraude à 0,4 et un paiement normal à 0,3

Les deux pastilles sont placées selon leur score. La fraude est à droite du paiement normal, donc cette paire est bien ordonnée. Le seuil orange à 0,5 reste à droite des deux cas. Avec cette règle, les deux sont annoncés négatifs et la fraude est manquée. Ce dessin explique pourquoi un classement et une décision à un seuil répondent à deux questions différentes. Il ne représente que deux cas fictifs.

### Vocabulaire

Un faux négatif est un cas réellement positif que la décision au seuil annonce négatif, par exemple une fraude manquée.

Question à expliquer : Peut-on remplacer l’AUC par ce tableau sans l’annoncer ?

## 33. Deux modèles travaillent à chaque appel — D9

La moyenne de scores déjà calculés ne refait aucun fit

Le même paiement est envoyé au pipeline A et au pipeline B. Chaque modèle produit son score. La moyenne fixe les rassemble ensuite en une seule valeur. Pour les OOF déjà calculées, la dernière opération est peu coûteuse. Pour un nouveau paiement, nous devons d’abord exécuter les deux chemins. C’est cette procédure complète que nous chronométrons dans le périmètre annoncé.

### Vocabulaire

La médiane est la valeur du milieu après avoir trié les mesures. Avec cinq durées, nous prenons la troisième.

Question à expliquer : Pourquoi une seule ligne de moyenne peut-elle ralentir le service ?

## 34. Le coût revient à chaque appel — D9

1 000 lignes, un passage de préparation, cinq répétitions ; médiane locale.

Un résultat de notebook peut donner l’impression qu’une moyenne ne coûte presque rien : les deux colonnes sont déjà là. Pour un nouvel appel, il faut pourtant produire les deux scores avant de les combiner. Ce travail revient à chaque demande. Nous allons mesurer un périmètre précis sur cette machine, et éviter de transformer ce temps local en promesse sur tout un service.

### Vocabulaire

Null dans JSON et None dans Python représentent ici une valeur non renseignée. Une clé présente avec null et une clé complètement absente sont deux situations différentes.

Une API est une interface qui définit comment un programme peut demander une opération ou une information à un autre programme.

Question à expliquer : Peut-on comparer cette durée à celle d’un autre PC sans contexte ?

## 35. Ces octets n’occupent qu’une colonne — D9

15 000 valeurs × 8 octets = 120 000 octets pour cette colonne

Le grand cadre représente la mémoire du programme. La colonne colorée représente seulement les valeurs du tableau de scores. Les autres zones représentent les données, les objets, les bibliothèques et les modèles. Nous connaissons le calcul de la colonne : quinze mille valeurs de huit octets, soit cent vingt mille octets. La taille des autres zones est illustrative et ne constitue pas une mesure de RAM totale.

### Vocabulaire

Un processus est un programme en cours d’exécution. Un nouveau processus Python ne possède pas les variables déjà calculées dans le noyau du notebook.

Dans un échange informatique, le client envoie une demande et le serveur la traite puis répond. Le client peut être une application utilisée par une personne.

Question à expliquer : 120 000 octets représentent-ils toute la mémoire du laboratoire ?

## 36. La file grandit pendant que le modèle calcule — F3

Exemple fictif : 12 arrivées/minute, capacité de 10/minute

Les pastilles de gauche représentent les demandes qui arrivent. Au centre, un agent traite une demande en six secondes. Sa capacité régulière est dix demandes par minute. Deux demandes par minute restent donc en attente dans les hypothèses du scénario. Après dix minutes, la file contient vingt demandes. Nous utilisons un dessin de file pour comprendre le phénomène, sans confondre ce temps de service avec la durée de predict mesurée dans D9.

### Vocabulaire

Le débit est le nombre de demandes terminées par unité de temps. Une file d’attente rassemble celles qui sont arrivées et ne sont pas encore traitées.

Question à expliquer : Douze demandes arrivent par minute. Un seul agent travaille six secondes par demande. Combien restent en attente après dix minutes ?

## 37. Arrêter les choix pour cette version — D10

Le nom, les membres, les poids, le protocole et les limites vont dans decision.json.

Figer ne veut pas dire que le modèle sera bon pour toujours. Cela signifie que nous arrêtons les choix pour cette version et que nous enregistrons ce qui a été décidé. La prochaine étape ne relancera pas une recherche cachée. Le fichier indique aussi si J6 doit entraîner un ou deux modèles. Nous allons garder la règle de départage pour qu’un autre puisse retrouver le choix à partir des mêmes scores.

Question à expliquer : Le fichier decision.json contient-il déjà le modèle entraîné de livraison ?

## 38. Choisir influence la mesure — D10

Son résultat garde le statut d’un résultat de développement

Nous avons regardé les résultats pour choisir. Cette phrase paraît évidente, mais elle change le sens de la preuve. La solution retenue a bénéficié du fait que nous avons comparé plusieurs candidats sur ce développement. Nous pouvons annoncer ce résultat de sélection. Une estimation indépendante demanderait une évaluation préparée pour cet objectif. Changer le titre du fichier ne rend pas les observations neuves.

Question à expliquer : La validation croisée devient-elle indépendante parce qu’elle a trois folds ?

## 39. Changer de machine, garder le protocole — D11

Même code, mêmes entrées, mêmes folds, mêmes réglages ; calcul CPU déclaré.

Le template Kaggle de J5 embarque les fonctions du laboratoire et adapte les chemins. Il attend les données officielles ajoutées par le titulaire du compte. Nous ne copions pas de token dans le notebook. Avant de comparer un score, nous comparons les empreintes, la limite de données, les versions et les paramètres. Un changement de temps peut venir du matériel ; un changement de qualité demande un examen plus complet. Le template n’effectue aucune soumission automatique.

### Vocabulaire

Une soumission transmet un fichier de prédictions à la compétition. Le leaderboard est son classement, calculé selon les règles de la plateforme.

Un template est un fichier de départ à adapter. Notre template Kaggle prépare le notebook pour son environnement distant.

Un token d’accès est un secret qui autorise une connexion à un service. Il reste hors du notebook et des archives partagées. En NLP, le mot token désignera une unité de texte : le contexte distingue ces deux sens.

Question à expliquer : Le matériel distant garantit-il un meilleur score ?

## 40. Le calcul distant doit laisser des traces — D11

Importer templates/KAGGLE_AML_05.ipynb, ajouter les données, exécuter puis récupérer les sorties.

Nous procédons avec le même chemin guidé qu’au début de J4. Créez un notebook Kaggle, importez le fichier de la séance puis ajoutez la compétition dans les entrées autorisées. Vérifiez CPU et accès privé. Exécutez et attendez un état terminé avant de chercher les fichiers. Si la compétition est fermée à la date où vous redonnez ce cours, nous restons sur le calcul autorisé et le bilan ; nous ne promettons pas une soumission classée.

https://github.com/MathieuDWeill/ai-course-student/blob/main/usecase/MyLittleMLLab/templates/KAGGLE_AML_05.ipynb

Question à expliquer : Qu’est-ce qui prouve qu’un run distant a terminé ?

## 41. Ce qui permet de défendre le résultat — D12

Le dossier runs/J5 rassemble les sorties ; les données officielles ne vont pas sur GitHub public.

Nous distinguons les fichiers utiles au raisonnement. Les scores par fold expliquent la comparaison. Les OOF permettent les diagnostics et la moyenne. Le protocole identifie les conditions. La décision indique ce qui sera livré. Tout n’a pas vocation à être publié : les fichiers de lignes de compétition peuvent être soumis à des conditions de redistribution. Pour le cours public, nous gardons le code, les supports et des résumés de résultats sans les données brutes.

Question à expliquer : Quel fichier J6 utilisera-t-il en premier ?

## 42. Convaincre avec une preuve — D12

Mission 6 : le comité examine quatre demandes

Vous avez trois rôles : l’équipe qui propose le modèle, la personne qui paie le calcul et celle qui doit l’utiliser. Chacun prépare une phrase. Le premier cite un résultat par fold. Le deuxième demande le coût et son périmètre. Le troisième demande ce que la prédiction permet de faire. Puis les rôles tournent. Le professeur joue le client qui pose une question concrète. On peut gagner cet échange en conservant la référence si la preuve le justifie. Nous évaluons la qualité de l’explication, pas une préférence pour le plus gros modèle.

Question à expliquer : Chaque trinôme reçoit une demande. Préparez une décision, sa preuve et une limite. Les trois membres parlent lors de la restitution.

## 43. Votre choix tient-il en trois phrases ?

Une trace individuelle avant la prochaine étape

Écrivez cinq phrases courtes, avec les mots de votre résultat. Ne racontez pas tous les détails du code. Dites ce que vous avez voulu tester, combien de fits ont été réalisés, ce que le tableau montre, ce qu’il ne montre pas et ce que vous conservez pour J6. Nous relisons deux réponses et chacun corrige la sienne. Cela vérifie la compréhension individuelle, pas seulement la présence d’un notebook exécuté.

Question à expliquer : Peut-on écrire un score Kaggle public dans ce billet ?

## 44. Quelle preuve défend votre choix ? — D12

J6 : transmettre le choix et vérifier son utilisation

Revenons à notre personne qui attend son film. Au début, nous aurions pu choisir le plus grand score du tableau. Maintenant, nous demandons à quel usage il répond, sur quelles lignes il a été comparé et ce qu’il coûte. Nous savons aussi conserver une référence quand les essais ne justifient pas de la remplacer. Gardez votre choix, sa preuve et sa limite. Dans J6, nous allons vérifier si quelqu’un d’autre peut réellement utiliser ce que nous avons choisi.

Question à expliquer : Quelle est la première action de J6 ?
