# Gulfloop Website

Corporate services website for **Gulfloop** — Company Formation, PRO Services & Business Setup in Qatar.

## Project structure

```
gulfloop-website/
├── index.html          # Main website
├── favicon.svg         # Brand favicon
├── robots.txt          # Search engine rules
├── sitemap.xml         # SEO sitemap
├── site.webmanifest    # PWA / install metadata
├── vercel.json         # Vercel config + security headers
└── README.md
```

## SEO included

- Title, meta description, keywords
- Canonical URL
- Open Graph (Facebook / LinkedIn)
- Twitter Card
- Local geo tags (Doha, Qatar)
- JSON-LD structured data (ProfessionalService schema)
- robots.txt + sitemap.xml
- Theme color + web manifest

> **Note:** Replace `https://gulfloop.com` with your real domain after connecting it on Vercel.  
> Also update the phone number and email in `index.html` and the JSON-LD block.

## Deploy to Vercel (GitHub method)

1. Create a new GitHub repository
2. Upload all files in this folder
3. Go to [vercel.com](https://vercel.com) → **Add New Project**
4. Import the repository
5. Framework Preset: **Other** (or leave blank)
6. Click **Deploy**

Your site will be live in ~30 seconds.

### After deploy

1. **Custom domain** → Project Settings → Domains → add `gulfloop.com`
2. Update all instances of `https://gulfloop.com` in:
   - `index.html` (canonical, og:url, twitter:url, JSON-LD)
   - `sitemap.xml`
   - `robots.txt`
3. (Optional) Create an OG image `og-image.png` (1200×630) and upload it to the root

## Local preview

```bash
npx serve .
```

or simply open `index.html` in a browser.

---

© 2027 Gulfloop
