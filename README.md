# Willkommen in Deutschland

**Willkommen in Deutschland** est un site personnel consacré à l'Allemagne, à sa langue, à sa culture et au voyage.

Le site rassemble des pages de découverte, des fiches de vocabulaire allemand et, à terme, des ressources et activités pour apprendre à son rythme.

## Sommaire

- [Objectifs du site](#objectifs-du-site)
- [Organisation du projet](#organisation-du-projet)
- [Rubrique allemand](#rubrique-allemand)
- [Technologies utilisées](#technologies-utilisées)
- [Lancer le site](#lancer-le-site)
- [Personnaliser le contenu](#personnaliser-le-contenu)

## Objectifs du site

Le site est organisé autour de plusieurs grandes rubriques :

- **Découvrir** : géographie, régions, villes et histoire de l'Allemagne.
- **Allemand** : vocabulaire, grammaire, conjugaison, prononciation et exercices.
- **Culture** : traditions, gastronomie, musique, littérature et fêtes.
- **Voyager** : destinations, transports, hébergement et conseils pratiques.
- **Jeux & quiz** : activités pour réviser et tester ses connaissances.
- **Ressources** : dictionnaires, applications, sites et médias utiles.

Le contenu est amené à évoluer au fil de la construction du site.

## Organisation du projet

Les fichiers sont classés par rubrique afin de faciliter la navigation et les modifications.

```text
willkommen-in-deutschland/
│
├── index.html
│
├── pages/
│   ├── decouvrir/
│   │   └── index.html
│   │
│   ├── allemand/
│   │   ├── index.html
│   │   └── vocabulaire/
│   │       ├── index.html
│   │       └── salutations.html
│   │
│   ├── culture/
│   │   └── index.html
│   │
│   ├── voyager/
│   │   └── index.html
│   │
│   ├── jeux/
│   │   └── index.html
│   │
│   └── ressources/
│       └── index.html
│
├── css/
│   ├── style.css
│   └── pages/
│       └── vocabulaire.css
│
├── js/
│   └── main.js
│
├── images/
│
└── README.md
```

Cette arborescence présente l'organisation générale du projet. Les sous-pages peuvent être ajoutées progressivement dans le dossier de leur rubrique.

## Rubrique allemand

La rubrique **Allemand** regroupe les ressources consacrées à l'apprentissage de la langue.

### Vocabulaire

Les fiches de vocabulaire sont classées par thème. Chaque thème possède sa propre page.

Exemple :

- `pages/allemand/vocabulaire/index.html` : liste des thèmes de vocabulaire.
- `pages/allemand/vocabulaire/salutations.html` : fiche consacrée aux salutations.

Les mots, traductions et exemples sont ajoutés personnellement. Le site fournit une structure de présentation, sans imposer de liste de vocabulaire.

### Autres thèmes d'apprentissage

Les rubriques suivantes peuvent accueillir leurs propres pages :

- Grammaire
- Conjugaison
- Prononciation
- Exercices

## Technologies utilisées

- **HTML** : structure et contenu des pages.
- **CSS** : mise en forme et adaptation aux différentes tailles d'écran.
- **JavaScript** : interactions du site, notamment le menu de navigation et l'année du pied de page.

Le projet fonctionne côté navigateur et ne nécessite pas de serveur applicatif pour afficher les pages statiques.

## Lancer le site

1. Récupérer ou décompresser le projet.
2. Ouvrir le dossier du projet dans un éditeur de code.
3. Ouvrir le fichier `index.html` dans un navigateur.
4. Utiliser le menu pour accéder aux différentes rubriques.

Pour tester les modifications, enregistrer les fichiers puis actualiser la page dans le navigateur.

## Personnaliser le contenu

- Modifier les textes directement dans les fichiers HTML.
- Ajouter les nouveaux thèmes dans le dossier de la rubrique correspondante.
- Modifier les styles généraux dans `css/style.css`.
- Modifier les styles propres aux fiches de vocabulaire dans `css/pages/vocabulaire.css`.
- Ajouter les images du projet dans le dossier `images/`.
- Ajouter les interactions JavaScript dans `js/main.js` ou dans un fichier dédié si le projet grandit.

## Accessibilité et affichage

Le site utilise une mise en page responsive pour rester lisible sur ordinateur, tablette et mobile. Les pages prévoient également des éléments de navigation accessibles, comme un lien permettant de passer directement au contenu principal.

---

Projet personnel — **Willkommen in Deutschland**.
