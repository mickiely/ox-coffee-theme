# Ox Coffee — Minimal Shopify Theme (OS 2.0)

A clean, fast starter theme wired for visual building *and* Git version control.

## Quick Start

### 1) Create GitHub repo
```bash
git init
git add .
git commit -m "Ox Coffee theme: initial"
git branch -M main
git remote add origin https://github.com/<you>/ox-coffee-theme.git
git push -u origin main
```

### 2) Connect Shopify ⇄ GitHub
Shopify Admin → Online Store → Themes → Add theme → **Connect from GitHub** → pick `ox-coffee-theme` repo & branch.

### 3) Local Dev (optional, recommended)
Install Shopify CLI, then:
```bash
shopify login --store yourstore.myshopify.com
shopify theme serve
```
Edit files; preview updates live.

### 4) Customize
- Home page sections are defined in `templates/index.json`.
- Add/arrange sections (Hero Card, Featured Collection, Rich Text) in the **Theme Editor**.
- Colors / CSS: `assets/theme.css`.
- Header/Footer: `sections/header.liquid` / `sections/footer.liquid`.

### 5) Branch Workflow
```bash
git checkout -b feature/hero-copy
# edit files
git add . && git commit -m "Tighten hero copy"
git push origin feature/hero-copy
# open Pull Request → merge to main
```

---

**Folders**
- `layout/theme.liquid` — base HTML shell
- `sections/*` — reusable blocks with schema (drag/drop in editor)
- `templates/*.json` — page templates
- `assets/*` — CSS/JS/images
- `config/settings_schema.json` — theme-level settings

Enjoy the roast,
— Ox Coffee
