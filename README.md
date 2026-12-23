# Cours-Antiquités-Numériques-S1-M2-L.-Boucard

Dépôt créé le 8 décembre 2026 dans le cadre de la validation du cours « Antiquités numériques » (M2, L. Boucard).

Ce fichier README a été rédigé par Louis Boucard. Il présente le jeu de données, les choix méthodologiques, les sources et les opérations effectuées pour constituer un corpus numérique comparatif consacré aux représentations de Néron et de Vespasien chez Suétone et Tacite.

# INFORMATIONS GENERALES

## Titre du jeu de données :

**Figures du mauvais et du bon prince ? Néron et Vespasien dans les œuvres de Suétone et Tacite : constitution d'un corpus numérique comparatif.**

Le jeu de données rassemble un corpus de seize extraits latins tirés de deux auteurs antiques, Suétone et Tacite. Il porte sur deux figures impériales, Néron et Vespasien, et vise à permettre une comparaison des représentations du pouvoir impérial dans les *Vies des douze Césars*, les *Histoires* et les *Annales*.

Le corpus comprend huit extraits par auteur : quatre consacrés à Néron et quatre à Vespasien. Il s'agit d'un corpus de travail qualitatif et comparatif, constitué à partir d'une sélection raisonnée de passages. Il ne prétend pas à l'exhaustivité ni à la représentativité statistique de l'ensemble des œuvres étudiées.

# INFORMATIONS METHODOLOGIQUES

## Conditions environnementales / experimentales :

Le corpus a été constitué et encodé dans le cadre d'un travail universitaire individuel, à partir des éditions imprimées des textes antiques mentionnées dans la présente documentation.

Le dépôt est hébergé sur la plateforme GitHub. Les fichiers sont organisés selon une arborescence distinguant les données, les prompts et la documentation du projet.

Les principaux outils mobilisés sont :

- **GitHub** : hébergement du dépôt, organisation des fichiers et suivi des modifications ;
- **Mistral** : assistance à l'élaboration de l'encodage XML-TEI, notamment pour la structuration du document et la rédaction du balisage ;
- **XML-TEI (Text Encoding Initiative)** : standard d'encodage retenu pour structurer les extraits et leurs métadonnées ;
- **CSV** : format tabulaire utilisé pour l'indexation et la mise en relation des données du corpus ;
- **Markdown** : format utilisé pour la documentation méthodologique, les prompts et le journal de suivi.

L'environnement de travail repose sur des fichiers textuels éditables et des formats ouverts. Les versions précises des logiciels et des modèles utilisés n'ayant pas été systématiquement consignées, aucune version particulière n'est ici avancée.

## Description des sources et méthodes utilisées pour collecter et générer les données :

Les données proviennent exclusivement d'œuvres antiques de Suétone et de Tacite. Les extraits ont été sélectionnés dans les éditions critiques et traductions françaises de la Collection des universités de France, publiée aux Belles Lettres.

Les sources sont les suivantes :

**Suétone**

- SUÉTONE, *Vies des douze Césars*, tome II : *Tibère, Caligula, Claude, Néron*, texte établi et traduit par Henri Ailloud, Paris, Les Belles Lettres, 1931.
- SUÉTONE, *Vies des douze Césars*, tome III : *Galba, Othon, Vitellius, Vespasien, Titus, Domitien*, texte établi et traduit par Henri Ailloud, Paris, Les Belles Lettres, 1964.

**Tacite**

- TACITE, *Histoires*, texte établi et traduit par Henri Goelzer, Paris, Les Belles Lettres, 1921.
- TACITE, *Annales*, texte établi et traduit par Henri Goelzer, Paris, Les Belles Lettres, 1923.
- TACITE, *Annales*, livre XV, texte établi et traduit par Henri Goelzer, Paris, Les Belles Lettres, 1925.

La sélection des passages repose sur quatre axes d'observation :

1. **Caractérisation morale** : vertus, vices et appréciations portées sur les personnages ;
2. **Exercice du pouvoir** : autorité impériale, gouvernement, décisions et arbitraire ;
3. **Relations politiques et sociales** : rapports avec le Sénat, le peuple, l'entourage et l'armée ;
4. **Légitimité impériale** : accession au pouvoir, succession, signes de légitimation et justification de l'autorité.

Ces axes constituent une grille de lecture destinée à organiser la comparaison. Ils ne préjugent pas des conclusions de l'analyse. En particulier, le corpus ne pose pas comme principe que Néron serait nécessairement un mauvais prince et Vespasien un bon prince : cette opposition constitue une question de recherche, non une donnée préalable.

Les références des extraits suivent la division interne des œuvres antiques, selon les livres, chapitres et paragraphes. La délimitation et les références des passages ont été vérifiées à partir des éditions utilisées.

## Méthodes de traitement des données :

Le traitement des données a été réalisé en plusieurs étapes.

**1. Constitution du corpus**

Les passages ont été sélectionnés dans les œuvres de Suétone et de Tacite selon les quatre axes thématiques définis pour le projet. Le corpus final comprend seize unités de sélection : huit extraits pour chaque auteur, répartis également entre Néron et Vespasien.

**2. Structuration des données**

Les extraits ont été répartis dans trois fichiers :

- `corpus_suetone.xml` : extraits de Suétone ;
- `corpus_tacite.xml` : extraits de Tacite ;
- `corpus_comparatif.csv` : index tabulaire destiné à faciliter la consultation et la comparaison des données.

**3. Encodage XML-TEI**

Les deux fichiers XML ont été structurés selon les principes de la TEI P5. L'encodage distingue les métadonnées documentaires, les informations relatives aux sources, les divisions consacrées aux empereurs et les unités correspondant aux extraits.

L'élaboration du balisage XML-TEI a été réalisée avec l'assistance de **Mistral**. L'outil a été mobilisé pour aider à concevoir et à formuler la structure d'encodage. Les propositions produites ont été reprises dans les fichiers du dépôt, puis soumises à une vérification et à des corrections humaines. Mistral intervient donc comme outil d'assistance à l'encodage, et non comme autorité philologique ou comme source des textes antiques.

**4. Indexation et comparaison**

Le fichier CSV rassemble les informations permettant d'identifier les extraits, leurs auteurs, leurs œuvres, leurs références et leurs caractéristiques thématiques. Il constitue un outil de repérage transversal entre les deux corpus XML.

**5. Documentation du traitement**

Les prompts employés pour les opérations d'assistance automatisée sont conservés dans le dossier `prompts/`. Les étapes de constitution, les décisions méthodologiques et les éventuelles corrections sont consignées dans `journal/suivi.md`.

## Procédures d’assurance-qualité appliquées sur les données :

Plusieurs vérifications ont été effectuées afin de garantir la cohérence du corpus :

- vérification des références antiques dans les éditions utilisées ;
- vérification de la délimitation des extraits et de leur attribution à l'auteur et à l'empereur concernés ;
- relecture des textes latins encodés et correction des erreurs de transcription identifiées ;
- vérification de la cohérence des métadonnées bibliographiques inscrites dans les en-têtes TEI ;
- contrôle de la correspondance entre les identifiants des extraits et leur organisation dans les fichiers ;
- relecture des propositions d'encodage produites avec l'assistance de Mistral et correction humaine des éléments retenus ;
- L'ensemble des vérifications philologiques et bibliographiques a été effectué pour les deux corpus. Les références, les délimitations des extraits et les textes latins ont été contrôlés à partir des éditions utilisées. La cohérence des métadonnées, des identifiants et des données entre les fichiers XML-TEI et le fichier CSV a également été vérifiée.
- vérification de la cohérence entre les fichiers XML, le fichier CSV et la documentation du dépôt.

Les textes latins sont conservés dans leur forme telle qu'elle figure dans les éditions utilisées. Aucune normalisation systématique de l'orthographe n'a été entreprise.

Les catégories thématiques relèvent d'une interprétation analytique. Elles doivent être comprises comme des instruments de classement et de comparaison, et non comme des propriétés objectives ou incontestables des textes.

## Autres informations contextuelles :

Le corpus est volontairement limité à seize extraits. Cette dimension restreinte permet une analyse qualitative attentive des passages, mais ne permet pas de tirer des conclusions statistiques généralisables à l'ensemble des œuvres de Suétone et de Tacite.

La comparaison ne repose pas sur une mise en parallèle artificielle de passages nécessairement équivalents. Les extraits ont été retenus en fonction de leur pertinence pour les axes de recherche et de leur capacité à éclairer les représentations respectives de Néron et de Vespasien.

Il convient également de distinguer les éléments explicitement formulés par les auteurs antiques des interprétations proposées lors du classement thématique. Cette distinction est essentielle pour éviter de transformer une hypothèse de lecture en donnée présentée comme certaine.

Les fichiers XML sont destinés à être lus comme des documents encodés selon la TEI P5. Le fichier CSV peut être consulté avec un tableur ou un éditeur de texte prenant en charge les fichiers délimités.

Les prompts et le journal de suivi permettent de documenter les opérations assistées par intelligence artificielle et les décisions prises au cours de la constitution du corpus.

# APERCU DES DONNEES ET FICHIERS

## Convention de nommage des fichiers :

Les noms des fichiers sont construits à partir de leur fonction dans le projet et, lorsque cela est nécessaire, de l'auteur antique concerné.

- `corpus_suetone.xml` : corpus XML-TEI consacré aux extraits de Suétone ;
- `corpus_tacite.xml` : corpus XML-TEI consacré aux extraits de Tacite ;
- `corpus_comparatif.csv` : index tabulaire du corpus comparatif ;
- `prompt_classification.md` : documentation du prompt relatif à la classification thématique ;
- `prompt_balisage.md` : documentation du prompt relatif à l'encodage ;
- `suivi.md` : journal chronologique des opérations et décisions méthodologiques.

Les identifiants internes des extraits suivent une convention permettant de reconnaître l'auteur, l'empereur concerné et le numéro de l'extrait.

Pour Suétone, les identifiants commencent par `suet_` ; pour Tacite, par `tac_`. Ils sont suivis du nom de l'empereur (`neron` ou `vespasien`) et d'un numéro d'ordre à deux chiffres.

## Arborescence/plan de classement des fichiers :

```text
antiquites-numeriques/
├── README.md
├── visualiseur.html
├── data/
│   ├── corpus_comparatif.csv
│   ├── corpus_suetone.xml
│   └── corpus_tacite.xml
├── prompts/
│   ├── prompt_analyse.md
│   ├── prompt_balisage.md
│   ├── prompt_classification.md
│   └── prompt_traduction.md
└── journal/
    └── suivi.md
```

Le fichier `visualiseur.html` est une page web autonome qui présente le corpus sous forme de cartes filtrables. Le survol de souris d'une carte affiche les références intertextuelles (extraits liés par le même empereur et des thèmes communs chez l'autre auteur). Il s'ouvre directement dans un navigateur, sans serveur.

Le dossier `data/` contient les données du corpus dans leurs formats XML-TEI et CSV.

Le dossier `prompts/` rassemble les instructions utilisées pour les opérations d'assistance par intelligence artificielle :

- `prompt_balisage.md` : encodage XML-TEI des extraits ;
- `prompt_classification.md` : classification thématique des extraits ;
- `prompt_traduction.md` : proposition de traductions françaises des textes latins (assistant Mistral, relecture philologique requise) ;
- `prompt_analyse.md` : aide à la rédaction d'analyses des passages selon les axes thématiques du projet.

Le dossier `journal/` conserve le suivi chronologique du travail.

Le fichier `README.md` présente le projet, ses sources, ses méthodes et l'organisation des données.

# INFORMATIONS SPECIFIQUES AUX DONNEES POUR : corpus_suetone.xml

## Liste des variables/entêtes de colonne :

Ce fichier n'est pas un fichier tabulaire. Il s'agit d'un document XML encodé selon la TEI P5. Les informations sont organisées en éléments et attributs XML.

Les principaux éléments structurants sont :

- `teiHeader` : informations documentaires et métadonnées ;
- `fileDesc` : description du fichier et des sources bibliographiques ;
- `encodingDesc` : description des principes d'encodage ;
- `profileDesc` : informations relatives aux langues utilisées ;
- `text` : ensemble du contenu textuel ;
- `body` : partie contenant les données ;
- `div` : divisions consacrées aux empereurs et aux extraits ;
- `quote` : passage textuel cité ;
- `bibl` : référence bibliographique associée à un extrait.

Les attributs `xml:id` permettent d'identifier de manière unique les divisions et les extraits. L'attribut `corresp` permet de relier un extrait à sa référence bibliographique. L'attribut `xml:lang` indique la langue du passage.

Le fichier comprend huit extraits : quatre consacrés à Néron et quatre à Vespasien.

## Code des valeurs manquantes :

Sans objet : le fichier XML ne repose pas sur un système de valeurs manquantes tabulaires. Les informations non applicables ne sont pas remplacées par un code arbitraire.

## Informations additionnelles :

Le fichier contient les extraits de Suétone tirés des tomes II et III des *Vies des douze Césars*, dans les éditions établies et traduites par Henri Ailloud.

Les références bibliographiques, les textes latins et la délimitation des passages ont été vérifiés dans les éditions utilisées. Les extraits sont conservés conformément aux choix de transcription et d'encodage retenus pour le projet.
Les identifiants des extraits suivent la forme `suet_neron_01` à `suet_neron_04` et `suet_vespasien_01` à `suet_vespasien_04`.

# INFORMATIONS SPECIFIQUES AUX DONNEES POUR : corpus_tacite.xml

## Liste des variables/entêtes de colonne :

Ce fichier n'est pas un fichier tabulaire. Il s'agit d'un document XML encodé selon la TEI P5. Il reprend une structure comparable à celle du fichier consacré à Suétone.

Les principaux éléments structurants sont :

- `teiHeader` : informations documentaires et métadonnées ;
- `fileDesc` : description du fichier et des sources bibliographiques ;
- `encodingDesc` : description des principes d'encodage ;
- `profileDesc` : informations relatives aux langues utilisées ;
- `text` : ensemble du contenu textuel ;
- `body` : partie contenant les données ;
- `div` : divisions consacrées aux empereurs et aux extraits ;
- `quote` : passage textuel cité ;
- `bibl` : référence bibliographique associée à un extrait.

Les attributs `xml:id` identifient les divisions et les extraits. L'attribut `corresp` relie les extraits à leurs références bibliographiques. L'attribut `xml:lang` indique la langue du passage.

Le fichier comprend huit extraits : quatre consacrés à Néron et quatre à Vespasien.

## Code des valeurs manquantes :

Sans objet : le fichier XML ne repose pas sur un système de valeurs manquantes tabulaires. Les informations non applicables ne sont pas remplacées par un code arbitraire.

## Informations additionnelles :

Le fichier rassemble des extraits des *Histoires* et des *Annales* de Tacite, dans les éditions établies et traduites par Henri Goelzer.

Les identifiants des extraits suivent la forme `tac_neron_01` à `tac_neron_04` et `tac_vespasien_01` à `tac_vespasien_04`.

# INFORMATIONS SPECIFIQUES AUX DONNEES POUR : corpus_comparatif.csv

## Liste des variables/entêtes de colonne :

Le fichier CSV constitue l'index tabulaire du corpus. Il permet de retrouver les extraits et de croiser les informations relatives à leur auteur, leur œuvre, leur référence, leur empereur et leur classement thématique.

Les champs prévus pour cette indexation sont les suivants :

- `id` : identifiant unique de l'extrait, correspondant à son identifiant dans le fichier XML ;
- `auteur` : auteur antique auquel appartient l'extrait ;
- `oeuvre` : titre de l'œuvre antique concernée ;
- `reference` : référence précise de l'extrait dans l'œuvre ;
- `empereur` : personnage impérial auquel se rapporte l'extrait ;
- `theme` : axe général d'analyse auquel le passage se rattache ;
- `categorie` : catégorie thématique retenue pour le classement ;
- `sous_categorie` : précision éventuelle de la catégorie ;
- `texte_latin` : texte latin de l'extrait ;
- `traduction` : traduction française de l'extrait, lorsqu'elle est renseignée ;
- `commentaire` : observation ou justification relative au classement ;
- `certitude` : degré de certitude attribué à la proposition de classement.

Les catégories et sous-catégories sont utilisées comme outils d'analyse. Elles ne constituent pas des jugements définitifs sur les personnages ou sur les intentions des auteurs.

## Code des valeurs manquantes :

Une cellule vide indique qu'une information n'est pas renseignée ou qu'elle n'est pas applicable à l'entrée considérée. Aucun code numérique ou symbole particulier n'est utilisé pour remplacer les valeurs manquantes.

## Informations additionnelles :

Le fichier CSV doit permettre de retrouver les extraits correspondants dans les deux fichiers XML grâce à la variable `id`.

Les champs de classification et de commentaire ont une fonction analytique. Ils doivent être lus en distinguant les éléments directement observables dans le texte des interprétations proposées pour les besoins de la comparaison.

# INFORMATIONS SPECIFIQUES AUX DONNEES POUR : prompts/

Le dossier `prompts/` contient les instructions utilisées pour encadrer les opérations réalisées avec l'assistance de Mistral.

- `prompt_classification.md` documente les consignes relatives à la classification des extraits selon les axes thématiques du projet.
- `prompt_balisage.md` documente les consignes relatives à la structuration et à l'encodage des données.

Ces fichiers contribuent à la reproductibilité du travail en rendant explicites les instructions données à l'outil d'assistance. Les résultats produits par l'intelligence artificielle ne sont pas considérés comme des données validées sans vérification humaine.

# INFORMATIONS SPECIFIQUES AUX DONNEES POUR : journal/suivi.md

Le fichier `suivi.md` constitue le journal chronologique du projet. Il consigne les différentes étapes de constitution du corpus, les choix de sélection, les opérations d'encodage, les vérifications effectuées et les décisions méthodologiques.

Il permet de retracer la progression du travail et de rendre compte des interventions humaines et des opérations assistées par intelligence artificielle.

# INFORMATIONS SPECIFIQUES POUR : visualiseur.html

Le fichier `visualiseur.html` est une page web autonome (HTML/CSS/JavaScript, sans dépendance externe) destinée à la consultation du corpus.

## Fonctionnalités

- **Affichage en cartes** : les seize extraits sont présentés sous forme de cartes, avec des codes couleur distincts pour Néron (rouge) et Vespasien (bleu), et des badges pour l'auteur (Suétone ou Tacite).
- **Traduction française en regard du latin** : chaque carte présente le texte latin et, à côté, une traduction française. Ces traductions sont des **propositions réalisées avec l'assistance de Mistral** (mention « trad. Mistral » sur les cartes et dans la fenêtre d'analyse) ; elles sont destinées à être relues et validées philologiquement. Le prompt correspondant est documenté dans `prompts/prompt_traduction.md`.
- **Références intertextuelles au survol de la référence** : lorsque la souris survole la **référence complète** d'un extrait (par exemple « Vie de Néron, 15, 3-4 »), une infobulle affiche les extraits liés par le même empereur et le partage de thèmes communs chez l'autre auteur. Cette fonction permet d'explorer les rapprochements intertextuels entre Suétone et Tacite.
- **Fenêtre d'analyse au clic** : un clic sur le bloc texte latin / traduction ouvre une fenêtre présentant le texte latin, la traduction française et un **espace d'analyse à compléter**. Les analyses saisies sont enregistrées localement dans le navigateur de l'utilisateur (localStorage).
- **Filtres** : des listes déroulantes permettent de filtrer les cartes par auteur, par empereur et par thème.

## Choix techniques

Les données du corpus sont embarquées en JSON dans le fichier HTML afin que la page soit entièrement autonome et s'ouvre directement dans un navigateur, sans serveur web. Les données proviennent du fichier `corpus_comparatif.csv` et des fichiers XML-TEI. La page peut être publiée statiquement avec GitHub Pages (Settings → Pages → Deploy from a branch, branche `main`, dossier `/ (root)`).
