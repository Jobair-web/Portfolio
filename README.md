# Md. Jobair — Portfolio (Static Version)

Full-Stack Web Developer portfolio। Plain HTML, CSS ও JavaScript দিয়ে বানানো, কোনো build step বা `npm install` লাগে না।

## Folder structure

```
portfolio/
├── index.html          # পুরো page-এর structure
├── css/style.css       # design tokens, dark/light theme, animation
├── js/main.js          # সব content data + interaction (এখানেই বদলান)
├── images/             # portrait.jpg, brothers-crockeries.webp, caterpro.jpg, rigrent.jpg, fleet-orbit.jpg, bazardor.jpg, unitypulse.jpg
├── resume/Md_Jobair_Resume.pdf   # download file; the in-page #resume view is generated from js/main.js
└── README.md
```

## VS Code-এ local-এ চালানো

**Option 1 (সহজ):** VS Code-এ folder খুলুন → Extensions থেকে **Live Server** install করুন → `index.html`-এ right click → **Open with Live Server**।

**Option 2:** terminal-এ folder-এর ভেতরে:

```bash
npx serve .
```

তারপর browser-এ `http://localhost:3000` খুলুন। (Node.js install থাকতে হবে।)

> Google Fonts লোড হতে internet লাগে। Internet না থাকলে fallback font দেখাবে, বাকি সব ঠিক থাকবে।

## Vercel-এ deploy

**Option 1: GitHub দিয়ে (recommended)**
1. এই folder-টা একটা নতুন GitHub repository-তে push করুন।
2. [vercel.com](https://vercel.com) → **Add New → Project** → repository import করুন।
3. **Framework Preset: Other**। Build Command আর Output Directory **খালি রাখুন**, Root Directory `./`।
4. **Deploy** চাপুন।

**Option 2: CLI দিয়ে**

```bash
npm i -g vercel
vercel        # প্রথমবার login ও প্রশ্নের উত্তর দিন
vercel --prod
```

## Content বদলানো (`js/main.js`)

| কী বদলাবেন | কোথায় |
|---|---|
| Social links (GitHub, LinkedIn, Facebook) | `links` array |
| Email (Copy/Send button সহ) | `EMAIL` constant |
| Skills (নাম, icon, level, description) | `skills` object, প্রতিটা `S(name, iconKey, color, 'a'/'p', description)`; icon SVG গুলো `IC` object-এ |
| Experience | `jobs` array |
| Projects (নাম, description, tech, live/GitHub link, features) | `P` array |
| Education | `edu` array |
| Project screenshot | `images/` folder-এ ছবি বদলান, `P`-তে `img` path ঠিক রাখুন |
| Resume | `resume/Md_Jobair_Resume.pdf` file বদলান (নাম একই রাখুন) |
| Phone / WhatsApp | `js/main.js`-এ `+880 1898-415482` খুঁজে বদলান |

## এখনো যা নেই

- Contact section এখন direct email (Copy / Send) ও social icon ব্যবহার করে; কোনো form নেই, তাই backend ছাড়াই কাজ করে।
- Project detail page-এ "Problem / Challenges / Solutions" write-up এখনো "coming soon"।
- এটা static HTML version। Next.js 16 / TypeScript / Better Auth সংস্করণ আলাদা project হিসেবে বানানো হবে।
