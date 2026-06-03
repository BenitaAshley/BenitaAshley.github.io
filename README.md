# Benita Ashley — Portfolio Website

A professional portfolio website for Data & Analytics roles, built as a static site and hosted via GitHub Pages.

## 🌐 Live Site
Once deployed: `https://YOUR-USERNAME.github.io/portfolio`

## 📁 Structure
```
portfolio/
├── index.html    ← The entire site (single file, no dependencies)
└── README.md
```

## 🚀 How to Deploy (GitHub Pages)

### Step 1 — Create a GitHub account (if you don't have one)
Go to [github.com](https://github.com) and sign up.

### Step 2 — Create a new repository
1. Click the **+** icon → **New repository**
2. Name it `portfolio` (or `YOUR-USERNAME.github.io` for a root URL)
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload your files
**Option A — via the GitHub website (easiest):**
1. Open your new repository
2. Click **Add file** → **Upload files**
3. Drag `index.html` and `README.md` into the upload area
4. Click **Commit changes**

**Option B — via Git (if you have Git installed):**
```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/portfolio.git
git push -u origin main
```

### Step 4 — Enable GitHub Pages
1. In your repository, go to **Settings** → **Pages** (left sidebar)
2. Under **Source**, select **Deploy from a branch**
3. Choose **main** branch, **/ (root)** folder
4. Click **Save**

### Step 5 — Visit your site
After ~1 minute, your site will be live at:
`https://YOUR-USERNAME.github.io/portfolio`

## ✏️ Customising the Site

Open `index.html` in any text editor. Things you might want to update:

- **Your name / tagline** — search for `Benita Ashley` and update
- **Profile photo** — replace the initials circle with an `<img>` tag
- **Add projects** — add a new section between Skills and Experience
- **Social links** — update the LinkedIn/email/phone in the Contact section
- **Colour scheme** — edit the CSS variables at the top (`:root { ... }`)

## 🎨 Colour Palette
| Variable | Value | Use |
|---|---|---|
| `--navy` | `#0d1b2a` | Dark backgrounds, hero |
| `--gold` | `#b8965a` | Accents, highlights |
| `--cream` | `#faf7f4` | Page background |
| `--slate` | `#4a6580` | Body text |
