# La Panthère – version de départ (avant optimisation)

Site vitrine statique de l'agence de web design « La Panthère » : une page d'accueil (`index.html`) et une page de contact (`page2.html`).

Ce dépôt contient le site dans son état initial, avant le travail d'optimisation du référencement, des performances et de l'accessibilité. La version optimisée se trouve dans le dépôt [`P4_referencementSEO`](https://github.com/Oualid-coder/P4_referencementSEO), qui reprend la même structure et les mêmes bibliothèques.

## État du site dans cette version

Ces points, constatés dans le code, sont ceux que la version optimisée corrige :

- `lang="Default"`, `<title>` réduit à « . » (accueil) ou « page2 » (contact), `<meta name="description">` vide.
- Blocs de mots-clés cachés dans la page (texte en 1 px ou de la couleur du fond) et mots-clés répétés dans les attributs `alt`.
- Titres de section et citation insérés sous forme d'images (`title.png`, `title2.png`, `citation.png`) plutôt qu'en texte.
- Images lourdes, dont plusieurs au format BMP (dossier `img/` : environ 7,7 Mo).
- Structure en `<div>` sans balises sémantiques ; champs de formulaire sans `<label for>`.
- Aucune configuration de cache serveur.

## Stack

- HTML5, CSS3
- Bootstrap (CSS et JavaScript), jQuery 2.1.0, et les scripts tiers `blocs.js`, `jquery.touchSwipe.js`, `gmaps.js`, `jqBootstrapValidation.js`, `formHandler.js`
- Polices d'icônes Font Awesome et ET-Line, incluses dans le dépôt
- Un script PHP de traitement du formulaire (`includes/form_1.php`, fonction `mail()`)

## Architecture

```
.
├── index.html        # Page d'accueil
├── page2.html        # Page de contact (formulaire)
├── style.css         # Styles du site
├── css/              # Bootstrap, Font Awesome, ET-Line
├── js/               # jQuery, Bootstrap et scripts tiers
├── fonts/            # Polices d'icônes
├── img/              # Images (JPEG, PNG, BMP, SVG)
└── includes/
    └── form_1.php    # Envoi du formulaire par e-mail
```

## Installation

Aucune dépendance à installer, aucune étape de compilation.

```bash
git clone https://github.com/Oualid-coder/test-la-panther.git
cd test-la-panther
```

## Lancement

Ouvrir `index.html` dans un navigateur.

Le formulaire de contact envoie ses données en AJAX à `includes/form_1.php` : son fonctionnement nécessite un serveur PHP capable d'envoyer des e-mails, et l'adresse du destinataire y est encore une valeur d'exemple.

## Tests

Le dépôt ne contient aucun test automatisé.

## Points à confirmer

- Le cadre du projet (formation, cahier des charges) n'apparaît pas dans le code.
- L'origine du site (gabarit fourni ou non) n'est pas documentée dans le dépôt ; le rôle de « version de départ » est déduit de la comparaison avec `P4_referencementSEO`.
- `style.css` référence `img/pageload-spinner.gif`, absent du dépôt.
- Dans le formulaire, le champ « Comment nous avez-vous connu ? » est de type `email`, ce qui bloque vraisemblablement la validation d'une réponse en texte libre.
