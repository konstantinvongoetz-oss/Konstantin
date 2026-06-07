# Konstantin - Persönliche Portfolio Website

Eine moderne Portfolio-Website gebaut mit **Next.js**, **React** und **Tailwind CSS**.

## 🚀 Features

- 📸 **Fotogalerie** - Mit Lightbox zum Vergrößern von Bildern
- 🎬 **Video-Showcase** - YouTube Videos eingebunden
- 👤 **Über-mich Sektion** - Persönliche Vorstellung
- 📱 **Responsive Design** - Funktioniert auf allen Geräten
- ⚡ **Schnelle Performance** - Optimiert mit Next.js

## 📋 Installation

### Anforderungen
- Node.js 18+ 
- npm oder yarn

### Setup

1. **Repository klonen:**
```bash
git clone https://github.com/konstantinvongoetz-oss/Konstantin.git
cd Konstantin
```

2. **Dependencies installieren:**
```bash
npm install
```

3. **Development Server starten:**
```bash
npm run dev
```

4. **Browser öffnen:**
```
http://localhost:3000
```

## 🎨 Anpassungen

### Bilder hinzufügen

Bearbeite `components/Gallery.jsx` und ersetze die `images` Array URLs:

```javascript
const images = [
  {
    id: 1,
    url: 'YOUR_IMAGE_URL_HERE',
    alt: 'Beschreibung',
  },
  // ... mehr Bilder
]
```

### Videos hinzufügen

Bearbeite `components/Videos.jsx` und ersetze die YouTube URLs:

```javascript
const videos = [
  {
    id: 1,
    title: 'Mein Video',
    url: 'https://www.youtube.com/embed/VIDEO_ID',
  },
  // ... mehr Videos
]
```

### Über-mich Text anpassen

Bearbeite `components/About.jsx` und aktualisiere den Text und dein Foto.

### Navigation anpassen

Bearbeite `components/Header.jsx` um Links hinzuzufügen.

## 🌐 Deploy auf GitHub Pages

### 1. GitHub Pages aktivieren

Gehe zu Repository Settings → Pages → Source → GitHub Actions

### 2. Deploy Workflow erstellen

Erstelle `.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm run build
      - uses: actions/upload-pages-artifact@v2
        with:
          path: ./out
      - uses: actions/deploy-pages@v2
```

### 3. Next.js für GitHub Pages konfigurieren

Bearbeite `next.config.js`:

```javascript
const nextConfig = {
  output: 'export',
  images: {
    unoptimized: true,
  },
}
module.exports = nextConfig
```

### 4. Custom Domain verbinden

Nach Domain-Registrierung:
1. Repository Settings → Pages → Custom domain
2. DNS auf GitHub Pages zeigen (siehe GitHub Anleitung)
3. SSL-Zertifikat aktivieren

## 📁 Projektstruktur

```
Konstantin/
├── app/
│   ├── layout.jsx
│   ├── page.jsx
│   ├── globals.css
├── components/
│   ├── Header.jsx
│   ├── Hero.jsx
│   ├── About.jsx
│   ├── Gallery.jsx
│   ├── Videos.jsx
│   ├── Footer.jsx
├── public/
│   └── (Deine Bilder/Videos)
├── package.json
├── next.config.js
├── tailwind.config.js
└── README.md
```

## 🛠️ Technologien

- **Next.js 14** - React Framework
- **Tailwind CSS** - Styling
- **React** - UI Components

## 💡 Tipps

- Nutze kostenlose Placeholder-Dienste: `https://via.placeholder.com`
- Für echte Bilder: Hochladen in `public/` Ordner und Paths anpassen
- YouTube Videos: Embed URL Format = `https://www.youtube.com/embed/VIDEO_ID`

## 📞 Support

Bei Fragen oder Problemen, erstelle ein Issue im Repository.

## 📄 Lizenz

MIT - Frei verwendbar

---

**Viel Spaß mit deiner neuen Website! 🎉**
