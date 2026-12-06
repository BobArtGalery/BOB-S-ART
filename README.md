# Bob’Art – galerie d’art éphémère (Genève)

Site vitrine responsive (HTML / CSS / JavaScript, sans framework) réalisé dans le cadre du projet de publication Web – Université Côte d’Azur, par JUGLARIS Emilien; SELLE Nathan; DULARY Aydan; Anass BEN KHALFA; Delauné Tristan

Site en ligne : https://bobartgalery.github.io/BOB-S-ART/

## Pages
- `index.html` : accueil, carrousel, présentation, localisation (Google Maps), pop-up publicitaire
- `oeuvres.html` : œuvres exposées
- `artistes.html` : présentation des artistes
- `boutique.html` : boutique fictive (choix d’un print, formulaire de commande sans enregistrement)
- `contact.html` : coordonnées et réseaux sociaux
- `inscription.html` : formulaire d’inscription (contrôle de saisie, aucune donnée enregistrée)

## Organisation des fichiers
- `css/style.css` : feuille de style unique, découpée en sections commentées
- `js/script.js` : script unique, découpé en sections commentées
- `images/` : visuels, miniatures et logo
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` : icônes
- `robots.txt`, `sitemap.xml` : référencement

## Règles de codage appliquées
- HTML5 valide (validateur W3C : 0 erreur, 0 avertissement), code indenté ; CSS et JavaScript commentés
- Aucun style ni script écrit dans le corps des pages : tout le CSS est dans `css/` et tout le JavaScript dans `js/`
- Le script est chargé à la toute fin de chaque page, juste avant `</body>`
- Un seul `h1` par page, balises sémantiques (`header`, `nav`, `main`, `section`, `figure`, `footer`)
- Noms de fichiers en minuscules, sans espace ni accent
- Texte alternatif sur toutes les images, langue déclarée (`lang="fr"`)

## Points d’attention
- Polices : Kameron (Google Fonts)
- Accessibilité : lien d’évitement, navigation clavier, `prefers-reduced-motion`
- SEO : titre et description uniques par page, données structurées, `robots.txt`, `sitemap.xml`
