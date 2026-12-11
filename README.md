# Peaky Blinders – Projet Série TV

Projet réalisé par **Mathis Patin** – BTS CIEL, 1re année (2026-2027).

Site web de présentation de la série *Peaky Blinders* (BBC, 2013-2022).

## Site en ligne
https://ciel-costebelle.fr/patin/

## Pages
- `index.html` : accueil, affiche, synopsis, fiche technique et carrousel Bootstrap
- `personnages.html` : 6 personnages principaux en cards Bootstrap (grille responsive)
- `saisons.html` : chronologie en accordéon et tableau récapitulatif des 6 saisons

## Arborescence
```
peaky-blinders/
├── index.html
├── personnages.html
├── saisons.html
├── README.md
├── css/
│   └── style.css      # styles et variables du thème clair / sombre
├── js/
│   └── dark-mode.js   # bascule du thème + mémorisation
└── img/               # affiche, carrousel et photos des personnages
```

## Mode sombre / clair
- Le thème est porté par l'attribut `data-theme` sur la balise `<html>`.
- Le choix de l'utilisateur est mémorisé dans le `localStorage`.
- À la première visite, le thème du système est détecté avec `window.matchMedia`.
- L'attribut `data-bs-theme` est synchronisé pour que les composants Bootstrap suivent le thème.

## Technologies
HTML5, CSS3, Bootstrap 5.3, JavaScript

## Déploiement
Code versionné sur GitHub, puis mis en ligne par SFTP (FileZilla) dans le dossier `/public/` du serveur du lycée.

## Sources
- Images : BBC / Netflix (usage pédagogique)
- Scores critiques : Rotten Tomatoes