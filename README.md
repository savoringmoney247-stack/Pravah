# Pravah — Multiple Income Streams Tracker

> *Pravah (प्रवाह) — Sanskrit/Hindi for "flow" or "stream"*

A beautiful, offline-first **Progressive Web App** to track, visualise, and grow multiple sources of income. Add streams, log payments, set goals, and understand your wealth in one glance.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🌊 **Multiple Streams** | Create unlimited income streams with custom icons, colors, and types |
| 📊 **Donut Chart** | Instant visual breakdown of income share per stream |
| 📅 **Period View** | Toggle between Monthly, Weekly, and Yearly totals |
| 📝 **Entry Logging** | Log individual payments / invoices inside each stream |
| 🎯 **Goals** | Set monthly income targets per stream or across all streams |
| 📈 **Insights** | Passive vs. Active split, diversification score, average per stream |
| 📆 **Monthly Trend** | 6-month bar chart showing income trajectory |
| 📱 **PWA Installable** | Installs on Android / iOS / Desktop, works fully offline |
| 🔒 **100% Private** | All data is local — nothing is sent to any server |

---

## 📁 File Structure

```
pravah/
├── index.html       ← Complete single-file SPA (HTML + CSS + JS)
├── manifest.json    ← PWA manifest (name, icons, shortcuts, theme)
├── sw.js            ← Service Worker (offline caching)
├── icon-192.png     ← App icon 192×192
├── icon-512.png     ← App icon 512×512
└── README.md        ← This file
```

---

## 🚀 Getting Started

### Quick Start — No Server
Double-click `index.html` in your browser. Everything works locally, but PWA install and Service Worker require serving over HTTPS.

### Local Dev Server
```bash
# Python 3
python3 -m http.server 8080

# Node.js
npx serve .

# Open: http://localhost:8080
```

### Deploy to the Web (enables PWA install)
| Platform | Command |
|---|---|
| **GitHub Pages** | Push to repo, enable Pages |
| **Netlify** | Drag-drop the folder |
| **Vercel** | `vercel --prod` |
| **Firebase** | `firebase deploy` |

---

## 📲 Install as PWA

### Android / Chrome
1. Open in Chrome → tap the **"Install Pravah"** banner
2. Or: ⋮ menu → *Add to Home Screen*

### iOS / Safari
1. Open in Safari → tap **Share** (□↑)
2. *Add to Home Screen* → **Add**

### Desktop
Click the ⊕ icon in the Chrome/Edge address bar → **Install**

---

## 🌊 Stream Types

| Type | Description |
|---|---|
| **Active** | Income earned by working (salary, freelance, consulting) |
| **Passive** | Income that runs itself (rental, royalties, ad revenue) |
| **Portfolio** | Investment returns (dividends, capital gains, interest) |
| **Side Hustle** | Part-time gigs, e-commerce, content creation |

---

## 🗃️ Data Format

All data is stored in `localStorage` under key `pravah_v1`:

```json
{
  "streams": [
    {
      "id": 1712345000,
      "name": "Freelance Design",
      "type": "active",
      "icon": "🎨",
      "color": "#1a7a6e",
      "notes": "Toptal clients",
      "entries": [
        {
          "id": 1712345001,
          "note": "March invoice",
          "amt": 45000,
          "date": "15 Mar"
        }
      ]
    }
  ],
  "goals": [
    {
      "id": 1712346000,
      "name": "Reach ₹1L/month",
      "target": 100000,
      "streamId": null
    }
  ]
}
```

---

## 📊 Insights Explained

**Diversification Score** = `100% − (top stream's % share)`
A score of 70%+ means no single stream dominates your income — good financial resilience.

**Passive Income %** = Sum of all passive/portfolio streams ÷ total income
Higher passive % means more financial freedom.

---

## 🎨 Design System

| Token | Value | Role |
|---|---|---|
| `--paper` | `#faf8f3` | Warm off-white background |
| `--ink` | `#1a1710` | Near-black text and cards |
| `--teal` | `#1a7a6e` | Primary stream color |
| `--gold` | `#c8952a` | Accent, logo, highlights |
| `--coral` | `#d9502a` | Danger, delete, contrast |
| Font — Display | Playfair Display | Logo, headings |
| Font — Mono | IBM Plex Mono | Numbers, labels, dates |
| Font — Body | IBM Plex Sans | UI text, descriptions |

---

## 🛠️ Customization

**Change currency:** Find all `₹` in `index.html`, replace with `$`, `€`, etc.

**Add more stream types:** Edit the `<select id="mType">` options and the `typeLabel` map in the JS.

**Add more icons/colors:** Append to the `EMOJIS` and `COLORS` arrays at the top of the script block.

**Change theme:** Tweak CSS variables in `:root`.

---

## 🔮 Roadmap

- [ ] CSV export of all entries
- [ ] Recurring entry automation (auto-log monthly amounts)
- [ ] Projections & forecasts
- [ ] Cloud sync (optional, via Firebase)
- [ ] Income vs. Expense combined dashboard (pair with Kharcha)
- [ ] Custom date range filtering
- [ ] Tax estimation per stream

---

## 🤝 Pairing with Kharcha

**Pravah** tracks *income sources*. **Kharcha** tracks *daily spending*. Together they give a complete picture:

```
Pravah  →  Where money comes FROM
Kharcha →  Where money GOES
```

Deploy both PWAs side by side for a complete personal finance suite.

---

## 📄 License

MIT — free to use, modify, and distribute.

---

*Built with ♥ and vanilla JS. No frameworks, no trackers, no cloud.*
