# J6 — Livrer un système vérifiable

Conception pédagogique : Mathieu Weill.

Repères D1 à D12 communs au notebook, à la projection et au guide.

## Vocabulaire de départ

ML signifie machine learning, ou apprentissage automatique : apprendre une règle à partir d’exemples pour produire des réponses sur d’autres observations.

QUID signifie question, univers, indicateurs, décision. Nous précisons ce que nous cherchons, à quels cas cela s’applique, ce que nous mesurons et l’action envisagée.

L’apprentissage, aussi appelé entraînement, ajuste les paramètres du modèle à partir des exemples autorisés.

Le mot score peut désigner la valeur produite pour une observation, ou le résultat d’une métrique sur un ensemble. Nous préciserons lequel nous lisons.

Un environnement regroupe Python et les versions de bibliothèques nécessaires. Une bibliothèque est du code réutilisable. Sa version identifie l’édition utilisée.

Un contrat précise ce qu’un programme accepte en entrée et promet en sortie. Un invariant est une propriété que le résultat doit toujours respecter dans ce contrat.

Python est le langage de programmation utilisé pour écrire les calculs de nos notebooks.

Un modèle est une règle de calcul dont l’apprentissage ajuste les réglages internes à partir d’exemples.

Un paramètre est un réglage interne appris sur les exemples. Un coefficient est ici un nombre appris qui pondère la contribution d’une variable.

Une observation est un cas du jeu de données, généralement une ligne : ici, un paiement décrit par ses propriétés.

Une métrique est une règle de calcul qui résume une propriété. Il faut nommer ce qu’elle mesure et dans quel sens un résultat est préférable.

Une variable décrit une propriété d’une observation, par exemple le montant d’un paiement. Dans un tableau de données, elle occupe généralement une colonne.

Un jeu de données, ou dataset, est un ensemble organisé d’observations que nous utilisons pour un travail précis.

Un notebook Jupyter réunit du texte et du code par cellules. Son noyau est le programme Python qui exécute les cellules et conserve les variables en mémoire.

## 2. Les huit étapes de J6

7 heures pédagogiques ; pauses à ajouter selon l’emploi du temps.

Nous suivons huit étapes et six missions, avec une décision personnelle avant la discussion. Nous gardons une trace du choix, de sa preuve et de sa limite.

Question à expliquer : Peut-on ignorer un contrôle raté pour finir la démonstration ?

## 3. De Python au système ML

Les outils changent, la chaîne de vérifications s’allonge

Suivez les cinq étapes de gauche à droite. Python sert à lire et préparer les tableaux. La validation sépare les rôles des données. La comparaison choisit un candidat selon un indicateur. La livraison prépare son utilisation. La surveillance vérifie ensuite ce qui arrive au système. Les jours de cours ajoutent des contrôles à cette même chaîne, au lieu de recommencer un projet sans lien avec le précédent.

### Vocabulaire

Une validation évalue un candidat sur des lignes tenues à l’écart de son apprentissage. Si nous utilisons ces résultats pour choisir, ils font partie du développement.

Un identifiant sert à reconnaître une observation. Il permet de rattacher un score à la bonne ligne même quand les tableaux ne sont pas dans le même ordre.

Un chemin indique où se trouve un fichier. La racine du laboratoire est son dossier de départ, à partir duquel nous retrouvons notamment notebooks et mllab.

Un candidat est une solution que nous évaluons. Sa configuration fixe sa famille de modèle et ses hyperparamètres pour cet essai.

Une jointure relie des tableaux à partir d’une clé commune. Ici, nous utilisons l’identifiant pour donner chaque score à son observation.

La surveillance suit des indicateurs définis dans le temps. Mesurer la qualité prédictive exige de relier les scores aux vrais résultats disponibles.

Un hyperparamètre est un réglage choisi avant l’apprentissage, puis conservé pendant cet apprentissage.

Une clé nomme un champ, comme montant. Le schéma décrit les champs attendus et les contraintes que leurs valeurs doivent respecter.

Question à expliquer : Quelle notion de Python évitera aujourd’hui une erreur silencieuse ?

## 4. Le bon colis chez la mauvaise personne — F1

Scène fictive. Les objets sont corrects, les destinataires sont inversés.

Le livreur a transporté les bons objets, mais deux personnes reçoivent le colis de l’autre. Personne ne peut conclure que tout va bien parce que le nombre de colis est correct. Une prédiction possède aussi un destinataire. Si nous collons la colonne des scores au mauvais ordre d’identifiants, nous livrons le score d’un paiement à un autre. Le modèle peut être resté identique. Le système est pourtant faux. Nous allons voir l’erreur sur trois lignes, puis contrôler le vrai CSV.

### Vocabulaire

CSV est un format de texte qui représente un tableau, avec des séparateurs entre les valeurs et des lignes pour les observations.

Le refit réentraîne le candidat déjà choisi, avec ses réglages figés, sur les données de développement prévues pour la livraison.

Question à expliquer : Le nombre de colis suffit-il à prouver la livraison ?

## 5. D1 · Lire le choix avant de réentraîner — D1

runs/J5/decision.json doit exister ; mêmes données et même liste d’IDs.

Ouvrez le notebook AML zéro six et le repère D1. Le code refuse de poursuivre si la décision de J5 manque. C’est volontaire : nous ne remplaçons pas un résultat absent par un gagnant imaginé. Le fichier indique la limite de données, les membres et le nombre de fits de refit. Si un autre étudiant fournit une décision, elle doit correspondre aux mêmes données et au même protocole. Nous vérifions ces conditions avant d’apprendre.

### Vocabulaire

La référence, ou baseline, est la solution de départ dont nous mesurons le résultat pour juger les autres propositions.

Un fit est un appel d’apprentissage. Il ajuste un modèle sur les données transmises à cet appel.

Une classe est une catégorie à prédire. Le label est la réponse connue pour un exemple, par exemple fraude ou absence de fraude. La vérité terrain désigne cette réponse de référence.

Une empreinte SHA-256 est un résumé calculé à partir du contenu d’un fichier ou d’une liste. Elle permet de comparer ce contenu à une valeur attendue.

JSON est un format de texte qui conserve des clés et des valeurs, par exemple le nom du candidat choisi et ses réglages.

Une moyenne pondérée combine des valeurs selon leur poids. Avec deux poids de 0,5, nous additionnons les deux scores puis divisons par deux.

Une catégorie est une modalité comme action ou comédie. Son nom ne définit pas un ordre numérique. Une catégorie inconnue n’existait pas dans les exemples d’apprentissage.

https://github.com/MathieuDWeill/ai-course-student/blob/main/course/seances/AML_06.md

Question à expliquer : Que faire si decision.json manque ?

## 6. Un score doit garder son destinataire — D2

Exemple fictif : mêmes trois lignes, deux attributions incorrectes

Les trois personnes de gauche sont Lina dix-huit, Sam douze et Noé vingt-sept. À droite, les scores arrivent dans l’ordre Sam, Lina, Noé. Si nous les collons par position, Lina reçoit 0,9 et Sam reçoit 0,1. Les deux étiquettes orange signalent l’inversion. Nous devons regarder les identifiants pour reconstruire Lina 0,1, Sam 0,9 et Noé 0,3. La longueur de trois lignes ne pouvait pas détecter cette erreur.

Question à expliquer : Le contrat attend Lina 18, Sam 12, Noé 27. Les scores arrivent dans l’ordre ci-dessous. Reconstituez la bonne sortie.

## 7. D2 · La jointure corrige le destinataire — D2

left join sur id ; validate="one_to_one" ; ordre du sample conservé.

Une jointure relie les lignes par leur identifiant. Le paramètre one to one exige ici une ligne de chaque côté pour chaque clé ; il aide à repérer les doublons. Nous vérifions aussi que l’ensemble des identifiants est complet. Sinon, une jointure pourrait laisser des valeurs manquantes. Le résultat final doit conserver l’ordre du sample. Il ne suffit pas que merge termine sans erreur : les contrôles après la jointure sont indispensables.

### Vocabulaire

Assert demande à Python de vérifier une condition. Si elle est fausse, le programme s’arrête avec une erreur pour signaler le contrôle non respecté.

Un flottant représente un nombre avec une précision limitée. Une tolérance autorise un petit écart défini pour comparer des résultats numériques. Allclose applique la règle annoncée aux valeurs comparées.

```text
aligned = align_submission(sample_demo, pred_demo)
assert np.allclose(aligned.is_fraud, [0.1, 0.9, 0.3])
display(aligned)
```

Question à expliquer : Une jointure suffit-elle à détecter tout identifiant manquant ?

## 8. Le CSV respecte plusieurs contrôles — D7

Un fichier existant peut encore attribuer les mauvais scores

Le papier représente la sortie du modèle. Chaque coche textuelle correspond à une propriété différente : les colonnes attendues, les identifiants dans le bon ordre et les scores finis dans l’intervalle autorisé. Nous vérifions les trois. Aucune coche ne mesure directement la qualité sur le test officiel sans labels. Nous savons ici que le fichier respecte le contrat contrôlé.

### Vocabulaire

NaN représente une valeur numérique absente ou indéfinie. Un nombre fini exclut NaN et les infinis. Ce contrôle évite de transmettre une sortie numérique inutilisable.

Une soumission transmet un fichier de prédictions à la compétition. Le leaderboard est son classement, calculé selon les règles de la plateforme.

Local signifie que le calcul se déroule sur notre machine ou dans notre environnement de travail. Distant signifie qu’il se déroule sur une autre machine, comme un service Kaggle.

Kaggle est une plateforme qui héberge notamment des jeux de données, des notebooks et des compétitions où les participants comparent leurs prédictions.

Question à expliquer : Pourquoi ne pas exporter seulement 0 ou 1 ?

## 9. Réapprendre le candidat déjà choisi — D3

Les hyperparamètres restent figés pendant cette préparation

Les trois petits modèles de gauche rappellent la validation : chacun a appris sur dix mille lignes pour évaluer son fold. Au centre, la décision choisit une configuration. À droite, un modèle de livraison réapprend cette configuration sur les quinze mille lignes de développement prévues. Ses coefficients peuvent changer. Le refit ne recommence pas la recherche de C et ne fournit pas un nouveau test indépendant sur ces quinze mille lignes.

### Vocabulaire

Un fold est un paquet de lignes utilisé dans un partage de validation croisée. Il sert à la validation à un passage, puis peut servir à l’apprentissage à un autre.

CV signifie validation croisée : nous répétons l’apprentissage et la validation selon plusieurs partages annoncés.

Dans le vocabulaire ML, train désigne les lignes autorisées pour apprendre. Le train d’un fold change selon le paquet gardé pour validation.

La ROC-AUC mesure le classement des deux classes à partir des scores. En binaire, elle correspond aux paires positif-négatif correctement ordonnées, avec une demi-contribution des égalités. Elle ne donne pas un pourcentage de décisions correctes.

La régularisation pénalise certaines solutions pendant l’apprentissage. Dans notre régression logistique, un C plus petit impose une pénalisation plus forte des grands coefficients.

Un pipeline enchaîne les transformations des entrées puis le modèle dans un même objet, avec les règles apprises à conserver pour les futures prédictions.

L’inférence applique un modèle déjà entraîné pour produire des sorties. Predict_proba renvoie ici les scores estimés des classes.

Le bundle rassemble les éléments de cette version. Sérialiser sauvegarde un objet dans un fichier. Joblib est l’outil utilisé ici pour conserver le pipeline. Nous rechargeons seulement des fichiers de provenance approuvée.

Un manifeste est une fiche lisible qui décrit une livraison, par exemple son modèle, ses données, ses versions et son empreinte.

Binaire signifie que nous distinguons deux classes, ici les labels zéro et un.

La régression logistique combine des variables avec des coefficients et transforme le résultat en score entre zéro et un. Nous l’utilisons ici pour classer deux catégories.

Question à expliquer : Refit signifie-t-il relancer tous les candidats ?

## 10. Sauvegarder les transformations et le modèle — D3

Le pipeline conserve le même chemin entre entraînement et inférence

Partez des colonnes à gauche. Le premier bloc remplace les valeurs manquantes selon la règle apprise. Le suivant encode les catégories et applique la mise à l’échelle prévue. Le dernier utilise le modèle entraîné. Le cadre commun indique ce que nous conservons ensemble. À l’inférence, nous appliquons ces règles déjà apprises. Nous ne réapprenons pas les transformations sur la requête du client.

### Vocabulaire

L’imputation remplace une valeur manquante selon une règle. Dans ce pipeline, la règle est apprise sur les données d’apprentissage puis conservée pour prédire.

L’encodage transforme une catégorie en représentation numérique exploitable par le modèle, selon une règle conservée après l’apprentissage.

La mise à l’échelle transforme les valeurs numériques selon des grandeurs apprises sur le train, pour rendre leur échelle adaptée au calcul.

Dans un échange informatique, le client envoie une demande et le serveur la traite puis répond. Le client peut être une application utilisée par une personne.

Une requête est la demande transmise au service, avec une opération et éventuellement des données. La réponse contient son résultat ou l’explication d’un refus.

NLP désigne le traitement automatique du langage. Une représentation transforme une entrée, comme une phrase, en valeurs exploitables par un modèle. Un embedding est une représentation par un vecteur appris.

Un vecteur est une liste ordonnée de nombres. Sa dimension est ici le nombre de valeurs de cette liste.

Question à expliquer : Que manquerait-il à des coefficients seuls ?

## 11. Le manifeste est une fiche technique — D3

Il décrit la version livrée ; il ne contient pas les données officielles complètes.

Un manifeste est un inventaire de ce qu’il faut savoir pour utiliser cette version. Le modèle choisi, le nombre de lignes apprises et les versions de bibliothèques permettent de comprendre le contexte. L’empreinte aide à détecter une modification du fichier par rapport à cette fiche. Si quelqu’un modifie à la fois le fichier et la fiche, ce contrôle ne prouve pas son honnêteté : la provenance et les droits restent importants.

Question à expliquer : Une empreinte prouve-t-elle à elle seule qu’un modèle inconnu est fiable ?

## 12. Le contrat vérifie avant la prédiction — D4

Schéma simplifié : les vrais champs complets sont dans le notebook

Le dessin du haut représente une entrée conforme au schéma complet du notebook. Elle passe le contrôle et atteint le modèle. Le dessin du bas représente une clé obligatoire absente. Le contrôle arrête cette entrée avant toute prédiction. Un champ présent avec null est une autre situation, que notre politique d’imputation peut accepter. Les deux champs dessinés sont une illustration simplifiée, pas un JSON complet à copier dans l’API.

### Vocabulaire

Le type décrit la nature d’une valeur, par exemple un nombre, du texte ou un booléen. Il ne précise pas à lui seul l’unité ni le sens de cette valeur.

Null dans JSON et None dans Python représentent ici une valeur non renseignée. Une clé présente avec null et une clé complètement absente sont deux situations différentes.

Un booléen vaut vrai ou faux. Dans notre contrôle des montants, vrai n’est pas accepté comme un montant égal à un.

Une API est une interface qui définit comment un programme peut demander une opération ou une information à un autre programme.

Question à expliquer : Une clé absente et une valeur null sont-elles la même chose ?

## 13. Le nombre a besoin de son unité — F2

Exemple fictif : 20 € et 2 000 centimes désignent le même achat

Les deux étiquettes de gauche décrivent le même achat dans deux unités. La règle du milieu attend des euros. La ligne du haut conserve vingt euros et calcule deux euros vingt de frais. La ligne du bas lit à tort deux mille euros et calcule vingt-deux euros de frais. Le texte rouge signale la confusion d’unité. Une valeur numérique conforme à son type peut donc porter le mauvais sens.

Question à expliquer : La règle attend des euros : 2 € fixes plus 1 % du montant. Calculez les frais pour 20 €, puis ceux obtenus si 2 000 centimes sont lus à tort comme 2 000 €.

## 14. D4 · Une entrée valide donne trois scores — D4

Trois lignes JSON → trois scores de la classe 1 ; calibration non démontrée.

Le fichier exemple contient trois observations déjà disponibles dans le laboratoire. JSON transporte des clés et des valeurs ; il ne transporte pas l’objet Python du modèle. Le serveur reconstruira un tableau dans l’ordre attendu par le pipeline. Nous regardons trois scores pour vérifier le contrat. Un score proche de zéro ou de un ne suffit pas à prouver une calibration correcte. Aujourd’hui, nous garantissons le chemin et la signification annoncée de la sortie, pas une certitude sur un cas individuel.

### Vocabulaire

Une probabilité est une valeur entre zéro et un. Un modèle est bien calibré si les fréquences réelles correspondent aux probabilités annoncées dans le contexte évalué. Cette correspondance demande une vérification.

Question à expliquer : Trois observations doivent-elles donner trois scores ?

## 15. Refuser une entrée incohérente — D5

Le contrat arrête le texte « beaucoup » dans un montant numérique

Le champ de gauche contient beaucoup. Le poste de contrôle attend un nombre fini selon le contrat du notebook. Il refuse donc l’entrée et ne la transmet pas au modèle. Ce refus est le résultat prévu de ce test. Nous revenons ensuite à une copie de l’entrée correcte pour vérifier que le chemin valide fonctionne toujours. Nous ne remplaçons pas silencieusement le texte par zéro.

### Vocabulaire

Dans notre API, le code 200 annonce une réponse réussie. Le code 422 annonce ici que l’entrée ne respecte pas le contrat. Un refus prévu peut faire réussir un test.

Question à expliquer : Une réponse 422 attendue fait-elle rater la démonstration ?

## 16. Les catégories nouvelles ne sont pas magiques — D5

Le pipeline prévoit leur traitement ; la qualité reste une question d’évaluation.

Un système peut rencontrer une chaîne de catégorie absente du train. Le pipeline garde la politique d’encodage apprise et la manière de traiter l’inconnu. C’est préférable à réapprendre un encodage sur les requêtes. Mais cela ne prouve pas que le risque est bien estimé pour cette nouvelle catégorie. Nous devons surveiller leur fréquence et analyser la qualité lorsque les labels arrivent. La robustesse de format et la généralisation ne sont pas interchangeables.

### Vocabulaire

La généralisation est la capacité à traiter correctement de nouveaux cas, qui n’ont pas servi à apprendre.

Question à expliquer : Faut-il réentraîner l’encodeur à chaque nouvelle requête ?

## 17. Un nouveau Python n’a pas votre mémoire — D6

Le programme séparé doit relire les fichiers de livraison

L’ordinateur de gauche représente le noyau du notebook et les variables qu’il garde. Le cadre séparé de droite représente un nouveau processus Python. Il ne reçoit pas les variables déjà en mémoire. Il reçoit des chemins, lit le bundle et l’entrée, puis écrit ses résultats. Nous vérifions ainsi l’indépendance vis-à-vis du noyau, dans le même environnement logiciel utilisé pour le cours.

### Vocabulaire

Un processus est un programme en cours d’exécution. Un nouveau processus Python ne possède pas les variables déjà calculées dans le noyau du notebook.

Question à expliquer : Indiquez vrai ou faux pour les trois affirmations sur un nouveau processus Python.

## 18. D6 · Un programme séparé utilise la livraison — D6

python -m mllab.delivery_j56 avec bundle, entrée et sortie.

L’option tiret m demande à Python d’exécuter un module du laboratoire. Les options bundle, input et output donnent les chemins nécessaires. Le même exécutable Python conserve notre environnement pour cette vérification. Ce n’est pas encore un test sur tous les PC et Mac possibles, mais il détecte la dépendance aux variables du notebook. La commande est affichée pour qu’une autre personne puisse comprendre ce qui est relancé. Aucun réseau n’est utilisé ici.

### Vocabulaire

Un réseau de neurones combine des unités de calcul dont l’entraînement ajuste les paramètres. Une époque est un passage sur les données d’apprentissage dans cette organisation du calcul. Le mot réseau peut aussi désigner une liaison entre ordinateurs, selon le contexte.

Un module est un ensemble de code Python réutilisable. Une instruction import le charge pour accéder à ses fonctions.

```text
python -m mllab.delivery_j56 \
  --bundle runs/J6/release \
  --input runs/J6/release/exemple_entree.json \
  --output runs/J6/release/resultat_recharge.json
```

Question à expliquer : La commande entraîne-t-elle à nouveau le modèle ?

## 19. Comparer avec une tolérance numérique — D6

Même forme, même ordre, valeurs proches selon rtol et atol.

Les nombres flottants sont des approximations informatiques. Nous vérifions que les scores avant et après sont proches dans une tolérance annoncée, avec NumPy allclose. Une petite tolérance ne permet pas d’accepter une inversion de lignes ou une différence importante. Les contrôles de forme et d’ordre restent nécessaires. Un environnement logiciel différent peut aussi rendre un artefact incompatible ; c’est pour cela que les versions sont consignées et que le modèle peut devoir être reconstruit.

### Vocabulaire

Un octet contient huit bits. La RAM est la mémoire de travail du programme. NumPy est une bibliothèque de calcul sur des tableaux. Leur attribut nbytes compte la mémoire des valeurs du tableau, pas toute la RAM du programme.

Un bit est une unité d’information qui peut prendre la valeur zéro ou un. Un octet regroupe huit bits.

```text
assert np.allclose(expected, reloaded["scores"],
                   rtol=1e-6, atol=1e-8)
# Ce contrôle ne remplace pas le contrat de données.
```

Question à expliquer : Pourquoi ne pas simplement dire « les deux listes existent » ?

## 20. Le pipeline voyage avec ses règles — D6

Le paquet doit permettre de retrouver les mêmes prédictions

La valise contient les transformations apprises et le modèle. Le papier à côté est le manifeste qui décrit leur version et leur provenance. L’exemple d’entrée donne au destinataire un point de départ. Le dessin aide à mémoriser les pièces, mais la preuve reste l’exécution dans un nouveau processus. Recevoir une valise ne garantit pas son contenu : nous utilisons les contrôles du paquet et une provenance approuvée.

Question à expliquer : Quelle pièce manquante pourrait changer les scores ?

## 21. D7 · Produire les scores du test officiel — D7

Le refit prédit ; le sample détermine IDs, ordre et colonnes.

Nous utilisons maintenant le test sans labels de la compétition. Son rôle est de recevoir les scores, pas de nous apprendre directement quel candidat est meilleur localement. Le pipeline figé traite les données et la jointure aligne les valeurs. Nous vérifions chaque invariant avant d’écrire le fichier. Le notebook ne clique pas sur une soumission et ne contacte pas Kaggle. Son résultat est un CSV local vérifié, que l’on peut ensuite examiner selon les règles et la disponibilité du concours.

Question à expliquer : Peut-on calculer ici l’AUC du test Kaggle ?

## 22. Contrôler la bonne chose au bon moment — D7

Fichier créé ≠ fichier correct ≠ soumission acceptée ≠ résultat de production.

Ces quatre étapes sont souvent confondues. Un fichier peut exister avec le mauvais ordre. Une plateforme peut accepter un format sans que le modèle soit bon. Un leaderboard peut mesurer une compétition sans représenter une entreprise future. Nous ne retirons rien à la valeur de Kaggle en précisant cela : nous comprenons exactement quelle preuve chaque étape donne. Une explication rigoureuse permet de défendre le travail sans lui prêter une portée qu’il n’a pas.

Question à expliquer : Une soumission acceptée prouve-t-elle l’efficacité en entreprise ?

## 23. Le client demande, le serveur répond — D8

Le modèle est entraîné avant l’arrivée de la requête

L’ordinateur de gauche est le client. Il envoie une requête contenant les lignes complètes attendues. À droite, le serveur contrôle le contrat et utilise le pipeline chargé. La flèche du bas ramène la réponse avec les scores. L’entraînement s’est produit auparavant. Il ne recommence pas à chaque requête. Dans le cours, TestClient permet d’essayer ce trajet sans ouvrir de port réseau.

### Vocabulaire

HTTP est le protocole d’échange utilisé ici. Une requête précise notamment une méthode et un chemin. La réponse contient notamment un code de statut.

REST est un style d’architecture pour les échanges entre systèmes. Il comporte plusieurs contraintes. Le seul fait de créer deux routes HTTP ne démontre pas qu’elles sont toutes respectées.

FastAPI est un framework Python, c’est-à-dire un outil qui fournit une structure et des fonctions pour construire une API.

Une route associe une méthode et un chemin à une opération. GET demande ici l’état du service. POST envoie ici des lignes à prédire.

TestClient envoie des requêtes à notre application depuis le test, sans démarrer un serveur qui écoute sur un port réseau.

Le terminal permet de lancer une commande. Un port désigne un point d’accès à un service sur une machine. L’adresse 127.0.0.1 désigne la machine du client. Uvicorn est le serveur qui exécute ici l’application web.

Question à expliquer : Que déclenche chaque requête dans notre service ?

## 24. HTTP, REST et FastAPI ont des rôles différents — D8

Un protocole, un style d’architecture et un outil Python

Lisez les trois étages. HTTP décrit l’échange de requêtes et de réponses utilisé ici. REST décrit un style d’architecture et ses contraintes. FastAPI est l’outil Python avec lequel nous écrivons les routes et leurs contrôles. Les étages représentent des rôles conceptuels, pas un ordre chronologique de calcul. Nous pouvons combiner ces notions sans les prendre pour des synonymes.

Question à expliquer : POST est-il le nom d’une bibliothèque Python ?

## 25. Deux routes, deux résultats attendus — D8

GET /health : prêt ; POST /predictions : scores ou refus.

La route health permet de vérifier qu’une version est chargée et d’identifier son empreinte. Elle ne prouve pas une bonne qualité de prédiction. La route predictions reçoit des lignes, applique le contrat et renvoie un score par ligne. Si le contrat est invalide, nous attendons un refus. Le code de réponse est un indicateur simple : deux cents pour une réussite prévue, quatre cent vingt-deux pour les entrées invalides de notre exemple.

Question à expliquer : Un /health qui répond prouve-t-il une bonne AUC ?

## 26. D8 · Tester sans ouvrir un port réseau — D8

TestClient appelle l’application localement dans le processus.

Nous commençons par le client de test. Il permet de vérifier les routes et les réponses sans dépendre d’un port déjà utilisé ni d’un navigateur. Cela évite une difficulté de démonstration sans cacher le contrat. Ce test ne mesure pas une latence réseau et ne représente pas une charge de production. Il vérifie une application locale avec des requêtes déterminées. Nous lançons d’abord l’entrée correcte, puis l’entrée dont une clé a été retirée.

### Vocabulaire

La latence est le délai d’une opération dont nous précisons les limites. Une milliseconde vaut un millième de seconde.

```text
client = TestClient(create_app(RELEASE))
client.get('/health')
client.post('/predictions', json={'rows': rows})
```

Question à expliquer : Pourquoi tester d’abord sans serveur réseau ?

## 27. Une bonne entrée passe, une mauvaise est refusée — D8

Les trois résultats attendus de D8 sont 200, 200 et 422

Le trajet du haut rappelle que health doit répondre deux cents quand notre version est chargée. Le trajet du milieu envoie une entrée correcte et attend deux cents avec les scores. Le trajet du bas envoie une entrée invalide et attend quatre cent vingt-deux. Nous testons ces trois comportements, car un programme qui refuse toutes les demandes n’est pas correct non plus. Les schémas sont simplifiés, les entrées complètes restent celles de D8.

Question à expliquer : Le contrat complet exige toutes les clés et accepte null dans une colonne numérique imputée. Pour chaque entrée, prévoyez 200 ou 422.

## 28. Afficher la documentation dans le navigateur — D8

Terminal du laboratoire → uvicorn sur 127.0.0.1:8006 → /docs

Le kit contient api_j6.py. Dans un terminal ouvert à la racine du laboratoire, la commande démarre le service local. L’adresse cent vingt-sept point zéro point zéro point un signifie cette machine. Dans le navigateur, la page docs permet d’essayer les routes. Copiez le contenu d’exemple_entree.json dans le corps de la requête, pas un extrait de trois colonnes seulement. Pour arrêter le serveur, utilisez contrôle C dans son terminal. Ne lancez pas cette commande dans une cellule bloquante du notebook.

```text
python -m uvicorn api_j6:app --host 127.0.0.1 --port 8006

Navigateur : http://127.0.0.1:8006/docs
```

Question à expliquer : Où doit être exécutée cette commande ?

## 29. « Ça marche sur mon ordinateur » — D8

Le collègue doit pouvoir retrouver le résultat avec les fichiers et le guide.

Cette phrase est un début de diagnostic, pas la fin de la livraison. Le collègue peut utiliser un mauvais chemin, une autre version de bibliothèque ou un exemple d’entrée incomplet. Nous lui donnons le guide et nous le laissons expliquer les étapes. Chaque difficulté devient une amélioration précise : commande, version ou contrat. L’API locale reste une démonstration. Un usage partagé exigerait aussi des choix d’accès et d’exploitation. Aujourd’hui, la preuve attendue est volontairement limitée et vérifiable.

Question à expliquer : Quelle information manque souvent après cette phrase ?

## 30. Les vacances changent le public du cinéma — F3

Exemple fictif. Deux lots de 100 demandes, sans avis utilisateur reçus.

Avant les vacances, nous voyons surtout des demandes de films d’action. Pendant les vacances, davantage de familles demandent des comédies. Le public a changé, mais nous n’avons pas encore leurs avis. Nous pouvons mesurer cette distribution et observer les recommandations. Nous ne pouvons pas encore affirmer que la qualité a baissé. Le vote demande une conclusion précise : un changement d’entrée à vérifier, pas une nouvelle AUC calculée sans labels. F3 rend ces effectifs visibles. Ensuite, D9 illustre un autre décalage, fabriqué sur une variable de notre jeu de fraude.

### Vocabulaire

Une distribution décrit la répartition des valeurs. Un histogramme montre les effectifs de valeurs numériques regroupées par intervalles.

Une dérive ou un décalage signifie ici qu’une propriété des données ou du système change. Un changement d’entrée ne démontre pas à lui seul une baisse de qualité prédictive.

Question à expliquer : Les deux lots contiennent cent demandes chacun. Sans avis utilisateurs, quelles affirmations pouvez-vous soutenir ?

## 31. Voir un changement dans les entrées — D9

Illustration simulée. La qualité reste à mesurer avec les vrais résultats.

Les deux séries de colonnes représentent des distributions numériques fictives, avant et après un déplacement fabriqué. Elles illustrent le principe des deux histogrammes de D9. Les valeurs sont choisies pour le dessin, sans représenter la variable réelle ni son unité. Dans le notebook, nous lisons le nom de la variable effectivement modifiée. Les nouveaux labels manquent, donc nous ne calculons aucune nouvelle AUC sur cette seule modification des entrées.

Question à expliquer : Pourquoi ne pas calculer une accuracy sur les scores seuls ?

## 32. Surveiller les entrées et les sorties — D9

Une alerte de distribution demande une enquête, pas un remplacement automatique.

La moyenne d’une variable est un signal parmi d’autres. Elle peut bouger sans perte de classement, ou rester stable alors que certains groupes se dégradent. Nous regardons aussi les valeurs manquantes, les catégories nouvelles et les scores. Pour mesurer la qualité, nous attendons les résultats réels et vérifions leur délai et leur couverture. Une métrique d’exploitation doit préciser son périmètre, comme nos temps d’inférence en J5.

Question à expliquer : Une moyenne stable garantit-elle une qualité stable ?

## 33. Une alerte déclenche une enquête — D10

Vérifier les entrées et la version avant de décider une action

Le voyant de gauche représente le signalement. Au centre, nous examinons les unités, le schéma et la version du pipeline. À droite, nous cherchons les labels disponibles pour mesurer la qualité. Les cases du dessin sont des vérifications à mener, pas une preuve que leur résultat est déjà connu. Cette enquête permet ensuite de choisir une correction adaptée plutôt que de réentraîner par réflexe.

### Vocabulaire

Le prétraitement prépare les entrées avant le modèle, par exemple en remplaçant les valeurs manquantes ou en représentant les catégories par des nombres.

Un retour arrière réactive une version déjà approuvée selon une procédure prévue. Il faut aussi vérifier que les entrées restent compatibles avec cette version.

Question à expliquer : Quelle vérification faites-vous en premier, et pourquoi ?

## 34. Le refit ne répare pas une unité fausse — D10

Corriger la source ou la conversion avant une nouvelle expérience

Le tuyau de gauche transmet deux mille centimes dans un champ qui attend des euros. Au milieu, la mauvaise unité reste présente. Le modèle de droite peut être réentraîné, mais ce geste ne corrige pas automatiquement l’erreur de représentation. Nous devons d’abord rétablir la conversion attendue et vérifier les données. Le dessin met le défaut dans le flux d’entrée pour éviter d’attribuer toute panne à l’algorithme.

Question à expliquer : Quel correctif traite vraiment cet incident d’unité ?

## 35. La fiche modèle explique les limites d’usage — D11

Question, données, choix, sortie, conditions et limites dans un document court.

La fiche modèle s’adresse à quelqu’un qui n’a pas suivi nos journées. Elle doit expliquer la question, les lignes utilisées, la règle de sélection et ce que signifie le score. Elle doit aussi annoncer les limites : données de compétition, contrôle déjà consulté, calibration non démontrée et absence de preuve d’efficacité en entreprise. Ces phrases ne dévalorisent pas le modèle. Elles permettent de décider de son usage avec une information correcte.

### Vocabulaire

Une archive ZIP rassemble plusieurs fichiers dans un seul paquet. Sa liste de contenu doit correspondre aux opérations que nous voulons transmettre.

Question à expliquer : À qui la fiche doit-elle être compréhensible ?

## 36. Un paquet utilisable contient aussi des preuves — D11

Modèle, manifeste, code, exemple, versions et limites

Le grand cadre représente l’archive de D11. Les six étiquettes montrent les fichiers ou familles de fichiers nécessaires à ce chemin. Le destinataire doit aussi recevoir les instructions adaptées à ce qu’il doit reproduire. Le petit ZIP D11 contient le code mllab. Le guide de cours et la commande du serveur restent dans le kit complet. Pour une passation par API, nous transmettons aussi ces instructions.

### Vocabulaire

Un token d’accès est un secret qui autorise une connexion à un service. Il reste hors du notebook et des archives partagées. En NLP, le mot token désignera une unité de texte : le contexte distingue ces deux sens.

Question à expliquer : Pourquoi ne pas glisser tout le dossier de travail dans le ZIP ?

## 37. La commande de reproduction appartient à la livraison — D11

Un autre doit savoir quoi installer, quoi ouvrir et quoi vérifier.

Dire lance le code ne suffit pas. Le destinataire doit connaître la racine de travail, les dépendances et les chemins d’entrée et de sortie. Le guide fournit la commande de rechargement et la commande du serveur local, qui ont des rôles différents. Une personne vérifie le résultat, une autre explique les options. Nous testons cela en revue croisée pour repérer les connaissances restées seulement dans la tête de l’auteur.

Question à expliquer : Quelle différence entre la commande du module et celle d’uvicorn ?

## 38. L’équipe est partie : ouvrez leur paquet — D12

Le voisin n’a droit qu’aux fichiers et au guide pour démarrer.

Le groupe auteur garde le silence pendant la première minute. Le voisin ouvre le guide et nomme l’entrée, la commande et la preuve attendue. S’il bloque, nous notons l’information manquante avant d’aider. Ensuite, nous échangeons les rôles. Cette situation ressemble à une passation de projet : la personne qui reçoit doit pouvoir agir sans dépendre de la mémoire de l’auteur. La mission réussit avec trois scores reproduits et un refus expliqué, pas avec une capture d’un ancien résultat.

Question à expliquer : Quel détail faut-il ajouter au guide pour le prochain destinataire ?

## 39. Une grille de preuves concrètes — D12

Le bilan distingue chaque réussite technique de la qualité du modèle.

Le notebook rassemble des indicateurs booléens : présence de la décision, fichier du modèle, rechargement, CSV aligné, API valide et refus correct. Chaque vrai correspond à une preuve déterminée. Si tout est vrai, le système pédagogique est cohérent dans l’environnement testé. Cela ne prouve pas qu’il bloque des fraudes réelles sans conséquence. La conclusion doit rester au niveau de la preuve, avec les limites de la fiche modèle.

Question à expliquer : Tous les voyants vrais prouvent-ils une généralisation universelle ?

## 40. Conseil de crise : gardez-vous l’appli ? — D12

Jeu de rôle fictif. Défendre une action avec les preuves disponibles.

Chaque trinôme présente un incident et une décision : un CSV inversé, une mauvaise unité, un refus d’entrée ou un changement de public sans labels. Un membre joue le client, un autre l’ingénieur et le troisième la personne qui vérifie les preuves. Le client décrit une conséquence concrète. L’ingénieur propose une action. Le vérificateur dit ce que nous savons et ce qui manque. Nous ne récompensons pas la réponse la plus spectaculaire. Nous cherchons une action compatible avec la cause et avec les preuves.

Question à expliquer : Chaque trinôme propose la première action pour son incident. Un membre décrit le problème, un autre décide, le troisième nomme la preuve manquante.

## 41. Le bilan individuel du parcours ML

Question → protocole → modèle → expérience → livraison → surveillance

Écrivez un exemple de fuite à éviter, une raison de conserver une référence et un contrôle de livraison que vous avez réellement effectué. Ajoutez une chose que vous ne savez pas encore conclure. Le but n’est pas de prétendre tout maîtriser. Il est de pouvoir prendre une prochaine décision sans masquer les preuves manquantes. Nous corrigeons ensemble les confusions les plus fréquentes avant de passer aux données texte et image.

Question à expliquer : Quel contrôle pouvez-vous maintenant expliquer sans ouvrir le code ?

## 42. Texte et image prolongent la même méthode

Les représentations changent. Les contrôles restent nécessaires.

À gauche, la phrase devient une représentation numérique. En dessous, l’image composée de pixels devient une autre représentation. Les deux chemins rejoignent la même méthode : définir la question, séparer correctement, comparer et vérifier les entrées. Nous apprendrons les représentations adaptées en NLP et vision. Le dessin ne prétend pas qu’un seul modèle ou un seul prétraitement convient aux deux domaines.

### Vocabulaire

Un pixel est une unité d’image. Un canal porte une composante, comme rouge, vert ou bleu dans RGB. Un canal alpha représente la transparence.

Un modèle préentraîné possède déjà des paramètres appris sur d’autres données. Il faut encore vérifier son adéquation à notre question et à nos entrées.

Question à expliquer : Un modèle préentraîné dispense-t-il d’une validation adaptée ?

## 43. Les prochains contrats : texte et image

Une phrase, des tokens ; une image, des pixels et des canaux.

Une entrée texte demande de préciser langue, longueur et traitement des valeurs absentes. Une entrée image demande notamment un format, une taille et des canaux. Ces décisions changent le prétraitement et le contrat, comme l’ordre de nos colonnes aujourd’hui. Nous conserverons la séparation entre apprentissage des transformations et inférence. Nous ne pouvons pas remplacer une image manquante ou un texte vide sans annoncer une règle. Le nouveau domaine apporte des notions, mais il prolonge notre chaîne de contrôles.

Question à expliquer : Une image de taille différente peut-elle être ignorée silencieusement ?

## 44. Votre preuve finale — D12

Un paquet vérifiable ; une explication individuelle ; une limite reconnue.

Nous terminons les six journées de ML avec une chaîne complète, depuis la question jusqu’aux contrôles d’inférence. Le paquet n’est pas une fin en soi : il matérialise un choix et des preuves. Gardez les fichiers utiles, la fiche et la commande de reproduction. La prochaine expérience peut améliorer le système, mais elle devra conserver la même honnêteté de méthode. Un résultat négatif, un refus prévu et une limite clairement formulée sont aussi des signes de travail d’ingénieur.

Question à expliquer : Que faudrait-il vérifier avant un usage réel ?
