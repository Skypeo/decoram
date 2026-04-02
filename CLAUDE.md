# Decoceram 67 — Maquette one-page

## Description
Redesign premium du site decoceram-67.fr — magasin de carrelage et entreprise de pose à Monswiller (Bas-Rhin). Entreprise familiale depuis 1993, showroom de 300 m².

## Stack technique
- HTML / CSS / JS vanilla (fichier unique index.html)
- Google Fonts (Cinzel + Josefin Sans)
- Aucune dépendance externe

## Style appliqué
- **UI Style** : Nature Distilled (skill ui-ux-pro-max)
- **Typographie** : Cinzel (titres) + Josefin Sans (body) — pairing "Real Estate Luxury"
- **Palette** : Couleurs originales du site (or #B1954D, brun #282121, doré #89813C, crème #F5F0E1)

## Fichiers principaux
- `index.html` — Maquette complète (CSS + JS inline)

## Éléments Awwwards
1. Curseur personnalisé (dot + ring avec magnétisme)
2. Animations clip-path (hero reveal, gallery reveal)
3. Typographie expressive (Cinzel, tailles variées)
4. Layout asymétrique (bento grid gallery, split-screen hero)
5. Marquee décoratif (partenaires/spécialités)
6. Parallaxe subtile sur la section histoire
7. Texture grain SVG en overlay
8. Counter animations sur les statistiques

## Décisions
- Split-screen hero au lieu de fullscreen overlay (anti-pattern banni)
- Header shrinking au scroll (pas de blur navbar classique)
- Bento grid asymétrique pour la galerie (pas de grille 2 colonnes)
- Clip-path reveals au lieu de translateY + opacity
- Fond clair (warm white) au lieu de dark mode
