# IFNG – Intelligence For Next-Generation

Official website for **IFNG (Intelligence For Next-Generation)** — a technology company delivering AI solutions, software development, website creation, server management, and more.

**Owner:** Prabin Karn  
**Contact:** +977 9815399903  
**WhatsApp:** [Chat Now](https://wa.me/9779815399903)

---

## 📁 File Structure

```
ifng/
├── index.html              ← Main website (single page)
├── assets/
│   ├── css/
│   │   └── style.css       ← All styles
│   ├── js/
│   │   └── main.js         ← Interactions, animations, WhatsApp form
│   └── images/
│       └── favicon.svg     ← Browser tab icon
└── README.md
```

---

## 🚀 Deploy to GitHub Pages (Step by Step)

### Method 1 – GitHub Web UI (Easiest)

1. Go to [github.com](https://github.com) and sign in (or create an account)
2. Click **"New repository"**
3. Name it: `ifng-website` (or `yourusername.github.io` for a root domain)
4. Set to **Public**, then click **Create repository**
5. Click **"uploading an existing file"**
6. Drag and drop ALL files **maintaining the folder structure**:
   - `index.html`
   - `assets/css/style.css`
   - `assets/js/main.js`
   - `assets/images/favicon.svg`
7. Click **Commit changes**
8. Go to **Settings → Pages**
9. Under **Source**, select `main` branch → `/root` folder → **Save**
10. Your site will be live at: `https://yourusername.github.io/ifng-website`

### Method 2 – Git CLI

```bash
# Clone your new empty repo
git clone https://github.com/yourusername/ifng-website.git
cd ifng-website

# Copy all IFNG files here (maintaining folder structure)
# Then:
git add .
git commit -m "Initial IFNG website launch"
git push origin main
```

Then enable GitHub Pages in repo **Settings → Pages**.

---

## ✨ Features

- **Fully responsive** — mobile, tablet, desktop
- **WhatsApp integration** — contact form sends messages directly to +977 9815399903
- **Floating WhatsApp button** — always-visible chat shortcut
- **Animated hero** — orbs, floating chips, counter animations
- **Scroll reveal** — cards animate in as you scroll
- **Services grid** — 8 service cards with real images
- **AI Technologies section** — dedicated AI showcase
- **Tech stack grid** — 16 technologies displayed
- **Portfolio** — 6 project showcases
- **About section** — Prabin Karn's founder card
- **Testimonials** — 3 client reviews
- **Active nav highlighting** — current section highlighted
- **Smooth scrolling** — all anchor links
- **Scroll-to-top button** — appears after scrolling down

---

## 🎨 Customization

### Change company info
Edit `index.html` — search and replace:
- `IFNG` → Your company name
- `Prabin Karn` → Owner name
- `+977 9815399903` → Your phone number
- `9779815399903` → Your WhatsApp number (no + or spaces)

### Update colors
Edit `assets/css/style.css` → change CSS variables at top:
```css
:root {
  --accent: #e8ff47;    /* Main accent (yellow-green) */
  --accent2: #00d4ff;   /* AI section accent (cyan) */
  --bg: #060810;        /* Main background */
}
```

### Custom domain (optional)
1. Add a `CNAME` file in root with your domain: `www.ifng.tech`
2. Configure DNS with your domain registrar

---

## 📞 Contact

**WhatsApp:** https://wa.me/9779815399903  
**Owner:** Prabin Karn — Founder & CEO, IFNG
