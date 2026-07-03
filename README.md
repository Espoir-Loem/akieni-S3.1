# Page de Profil Personnel — S3.1

Projet de stylisation CSS d'une page de profil personnel. Design Vercel-like, thème clair avec accent vert émeraude.

## Structure

```
index.html          → Page de profil (HTML)
style.css           → Styles CSS (variables, box model, Google Fonts)
assets/profile.jpeg → Photo de profil
```

## Design

- **Palette** : `#f0f0f3` (fond), `#0d0d0d` (texte), `#059669` (accent)
- **Polices** : Inter (corps) + Space Grotesk (titres) via Google Fonts
- **Header** : Bannière image Unsplash + photo de profil superposée + effet glassmorphisme
- **Sections** : Cartes blanches avec `corner-shape`, bordures simples, ombre légère
- **Espacements** : Multiples de 8px cohérents
- **CSS** : Externe, 30+ sélecteurs, variables réutilisables, box model appliqué partout

## Installation

```bash
git clone <repo>
cd S3.1
```

## Utilisation

Ouvre `index.html` dans un navigateur :

```bash
start index.html
```

## Validation

✅ HTML sémantique — CSS externe — Box model — Google Fonts — Contraste WCAG AA
