# Portfolio — Static Asset Structure

Drop your images and videos into these exact paths.
The site automatically shows them when present, and shows
a placeholder with the path label when they're missing.

```
portfolio/
├── index.html                        ← The site
└── assets/
    ├── cv/
    │   └── John_Owusu_CV.pdf         ← Your CV (downloaded from the "Download CV" button)
    │
    ├── og-image.png                  ← 1200×630 image shown when sharing link on WhatsApp/LinkedIn
    │
    └── projects/
        ├── raved/
        │   ├── preview.jpg           ← Main screenshot or thumbnail (16:9, min 800px wide)
        │   └── demo.mp4              ← Optional: short screen recording (auto-plays muted)
        │
        ├── ebams/
        │   └── preview.jpg
        │
        ├── trendlio/
        │   └── preview.jpg
        │
        ├── mhis/
        │   └── preview.jpg
        │
        ├── quizmaster/
        │   └── preview.jpg
        │
        ├── letstalk/
        │   └── preview.jpg
        │
        ├── storystack/
        │   └── preview.jpg
        │
        └── matrixquiz/
            └── preview.jpg
```

## Image tips
- Use JPG for screenshots (smaller file, loads faster)
- Use MP4 for screen recordings (preferred over GIF — 10× smaller)
- Recommended screenshot size: 1280×720 or 1920×1080
- Compress images at tinypng.com before adding them

## How to take good screenshots
1. Open the app / simulator at full screen
2. Capture the most visually interesting screen (dashboard, not login page)
3. For mobile apps (Raved, Trendlio): use Android emulator or Expo Go
4. For web apps: browser fullscreen, zoom out to 80% to show more content

## Deploying
### Option 1 — Vercel (recommended, free)
1. Push this folder to a GitHub repo
2. Go to vercel.com → Import project → select repo
3. Deploy (no config needed — it's a static site)
4. Set custom domain if you have one (e.g. johnowusu.dev)

### Option 2 — Netlify
1. Drag-and-drop the whole `portfolio/` folder onto netlify.com/drop
2. Done — you get a live URL instantly

### Option 3 — GitHub Pages
1. Push to a repo named `yourusername.github.io`
2. Enable Pages in repo settings → Source: main branch
