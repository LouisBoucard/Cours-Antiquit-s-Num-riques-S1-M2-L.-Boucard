
# Journal de bord — Projet Antiquités numériques

**Projet :** Figures du prince chez Suétone et Tacite : Néron et Vespasien.

## Présentation du projet

Ce journal de bord documente les différentes étapes de constitution d'un corpus numérique comparatif consacré aux représentations de Néron et de Vespasien chez Suétone et Tacite.

Le projet est d'analyser un ensemble de passages issus des œuvres des deux auteurs, en s'appuyan sur les méthodes de structuration documentaire, le balisage TEI et les outils d'IAG.

## Historique des opérations

### 14 décembre 2026 — Définition du projet

**Objectif :** définir le périmètre et les orientations méthodologiques du corpus.

**Opérations effectuées :**

- Délimitation du corpus autour de Néron et Vespasien.
- Sélection des deux auteurs : Suétone et Tacite.
- Définition des premiers axes thématiques de comparaison.

**Observations et justifications :**

La délimitation s'appuie sur les travaux liminaires mis en place pour mon projet de mémoire.

**Perspectives :**

délimitation précise des références bibliographiques.

## 21-22 décembre 2026 — Encodage du corpus de Suétone

### Travail réalisé

Création et structuration du fichier `data/corpus_suetone.xml` selon les principes de l'encodage TEI.

Le fichier rassemble les huit unités de sélection consacrées à Néron et à Vespasien, réparties équitablement entre les deux empereurs.

Les extraits ont été organisés en deux ensembles distincts (`Néron` et `Vespasien`). Chaque unité dispose d'un identifiant XML propre (`xml:id`), permettant de la référencer individuellement et de faciliter son rapprochement ultérieur avec les données du fichier CSV.

### Choix d'encodage

- Utilisation de la structure générale TEI P5 (`teiHeader`, `text`, `body`).
- Identification des deux ensembles par des éléments `<div type="emperor">`.
- Identification des extraits par des éléments `<div type="extract">`.
- Conservation des textes latins dans des éléments `<quote xml:lang="la">`.
- Association de chaque extrait à sa référence bibliographique au moyen de `<bibl>`.
- Intégration des deux références bibliographiques des éditions d'Henri Ailloud dans l'en-tête du document.

Les textes latins ont été conservés dans la forme d'origine.

### Observations et points à vérifier

Cette première structuration permet de disposer d'un corpus XML organisé. Elle constitue une étape préalable à l'exploitation comparative des extraits de Tacite.

### État d'avancement

Fichier `data/corpus_suetone.xml` créé et enregistré sur GitHub. Vérification philologique et bibliographique encore à effectuer.
