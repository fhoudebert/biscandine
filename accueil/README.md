# biscandine

Page d'accueil de [biscandine.fr](https://biscandine.fr/), en français et en anglais.

Site statique : HTML et CSS seulement, sans JavaScript, sans police web ni ressource
externe, sans cookie. Il convient à n'importe quel hébergement mutualisé.

## Contenu

```
index.html              page d'accueil en français (https://biscandine.fr/)
en/index.html           page d'accueil en anglais  (https://biscandine.fr/en/)
assets/css/style.css    feuille de style commune (thème clair et sombre)
assets/img/              logo (caméléon), favicon, icône Apple
assets/img/alternatives/faucon/  même jeu de fichiers avec le faucon
assets/img/sections/     icônes des sections : griffon (jeux), moulinette (outils web),
                         lettrine (culture), traduction (langues), ophrys abeille (nature),
                         communauté
assets/img/apps/         icônes des applications, une par carte (160 × 160, WebP)
```

## Mise en ligne

Copier par FTP `index.html`, `en/` et `assets/` à la racine publique du site (`www/`,
`public_html/`…). Les dossiers déjà présents sur le serveur (`variantes/`, `formulaire/`,
`questionnaires/`, `verger/`, `genetique-canards/`…) ne sont pas touchés.

## Modifier le contenu

Chaque projet est une `<article class="carte">` dans sa section. Toute modification
est à faire dans les deux langues : `index.html` et `en/index.html`.

**Ajouter un livre** : dans la carte Prescel, copier un élément `<li class="livre">…</li>`
(liste « Livres numérisés », ou « En cours ou à venir » avec son badge « en cours » ou « à venir ») et changer le
titre, l'auteur, la note éventuelle, les lettres du dos, la couleur (`--couleur`), le lien
Gutenberg (`https://www.gutenberg.org/ebooks/<numéro>`, à retirer s'il n'existe pas encore)
et le lien EPUB (`https://github.com/fhoudebert/prescel/blob/main/epub/<fichier>.epub`).

**Ajouter une carte** : copier une carte de la même section. Une section qui n'a qu'une
carte porte la classe `section--compacte` (titre à gauche, carte à droite) ; la retirer
quand une deuxième carte arrive.

**Icônes** : chaque carte affiche `assets/img/apps/<nom>.webp`, une tuile carrée de
160 × 160 px aux coins arrondis, sur fond jaune pastel quand l'icône d'origine est
transparente. Pour une nouvelle application, préparer une image de ce format et l'indiquer
dans la balise `<img class="appli">` de la carte.

**Blog, forum** : ils figurent dans le menu comme « bientôt » (`<span class="bientot">`) et
dans la section Communauté. Le moment venu, remplacer le `<span>` du menu par un lien
`<a href="blog/">Blog</a>` et la carte `carte--bientot` par une carte normale. Les futures
pages peuvent reprendre `assets/css/style.css` : en-tête (`.entete`), sections
(`.section`), cartes (`.carte`), boutons (`.bouton`) et pied de page (`.pied`).

## Couleurs

| | |
|---|---|
| rouge brique clair | `#c15b45` (193, 91, 69) |
| brique foncé (texte blanc lisible) | `#9e4431` |
| jaune pastel | `#fff68f` (255, 246, 143) |

Elles sont définies une seule fois en tête de `assets/css/style.css`. Le logo est le caméléon,
en jaune pastel sur brique pour rester lisible en favicon (16 px).

**Revenir au faucon** : copier les cinq fichiers de `assets/img/alternatives/faucon/`
dans `assets/img/` (ils portent les mêmes noms), sans toucher aux pages.
