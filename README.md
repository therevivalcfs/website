# REVIVAL: Website

A static one-page site (plain HTML/CSS/JS) hosted free on GitHub Pages, on the client's GoDaddy domain.

## Structure

```
Revival/
├── index.html          One long scrolling page
├── styles.css          Brand colours, fonts, glows, arch frames
├── script.js           Mobile menu and footer year
├── 404.html            GitHub Pages "not found" page
├── .nojekyll           Tells GitHub Pages to serve files as-is
├── .gitignore          Keeps _originals/ out of the public repo
├── images/
│   ├── logo/           revival-wordmark.svg, revival-mark.svg, revival-mark-reverse.svg, favicon.png
│   ├── hero/           hero.webp
│   ├── gallery/        show-01.webp, show-02.webp …
│   ├── team/           person-01.webp … (portrait, 3:4)
│   ├── sponsors/       sponsor logos (SVG preferred)
│   └── social/         og-image.jpg (1200×630, for link previews)
└── _originals/         Full-resolution client files (NOT uploaded; gitignored)
```

## Checklist

### 1. Collect assets from the client
- [ ] Logo: circular mark, "REVIVAL" wordmark and reverse version (SVG or transparent PNG)
- [ ] Full-resolution show photos (put them in `_originals/`)
- [ ] Copy: about the charity, show date/venue/time, tagline
- [ ] Ticket link (Eventbrite) and donation link (JustGiving etc.)
- [ ] Sponsor logos
- [ ] Instagram: @revivalcfs

### 2. Fonts
- [ ] Decide: client buys the Agrandir Grand web licence, **or** keep Unbounded as the stand-in (already set up)
- If a licence is bought: add the `.woff2` files to a `fonts/` folder, add an `@font-face` rule, and change `--font-body` in `styles.css`

### 3–4. Design and build
- [ ] Compress every photo in [Squoosh](https://squoosh.app): WebP, under about 300 KB, around 1600px wide at most
- [ ] Replace every `TODO` in `index.html` (search for `TODO`)
- [ ] Check it on a phone early, since most visitors arrive from Instagram

### 5. Host on GitHub Pages
- [ ] Create the GitHub account with the client's email (or add them as owner later)
- [ ] Create a public repo and push these files
- [ ] Settings → Pages → Deploy from branch → `main` / root
- [ ] Preview at `username.github.io/repo-name`

### 6. Connect the GoDaddy domain
1. **First** set GitHub: Settings → Pages → Custom domain → enter the domain. This creates a `CNAME` file in the repo.
2. Then in GoDaddy (My Products → Domain → DNS):
   - Delete the "Parked" A record for `@`
   - Add four A records for `@`:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Add CNAME: `www` → `username.github.io`
3. Wait (from minutes to a few hours), then tick **Enforce HTTPS** on GitHub.

Skip all of GoDaddy's hosting, Website Builder and SSL upsells.

### 7. Forms, tickets, donations
- [ ] Create a Formspree form (or Web3Forms) and replace `TODO-FORM-ID` in `index.html`
- [ ] Ticket and donate buttons link out to external pages, so the site takes no payments

### 8. Launch and hand over
- [ ] Add `images/social/og-image.jpg` and replace `TODO-DOMAIN` in the og: meta tags
- [ ] Test link previews (send the URL in WhatsApp, or use the Facebook Sharing Debugger)
- [ ] Final mobile test
- [ ] Transfer the GitHub repo and all logins (GitHub, Formspree) to the client

## Local preview

Open `index.html` in a browser, or run:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.
