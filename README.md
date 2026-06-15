# StrikeWorx Systems

Static landing page for StrikeWorx Systems — defense technology integration and European cooperation.

## Structure

```
Strikeworx/
├── index.html              # Main page
├── assets/
│   ├── css/
│   │   └── main.css        # Styles
│   ├── js/
│   │   └── main.js         # Navigation, scroll effects
│   ├── images/             # Optimized assets used on the site
│   │   ├── brand-emblem.png
│   │   ├── brand-wordmark.png
│   │   ├── hero-drones.jpg
│   │   └── favicon.png
│   └── source/             # Original master files (backup)
│       ├── emblem-original.png
│       ├── wordmark-original.png
│       └── hero-drones-original.jpg
```

## Local preview

```bash
python -m http.server 3456
```

Open [http://localhost:3456](http://localhost:3456)

## Updating media

Replace files in `assets/source/`, then re-export to `assets/images/`:

- `emblem-original.png` → `brand-emblem.png` + `favicon.png`
- `wordmark-original.png` → `brand-wordmark.png`
- `hero-drones-original.jpg` → `hero-drones.jpg`

## Deploy

Upload the project folder to any static host (Netlify, Vercel, GitHub Pages, S3, etc.). No build step required.
