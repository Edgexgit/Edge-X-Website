# Edge-X.ai — Website Launch Guide
**From domain name to fully live website in ~30 minutes**

---

## What You Have

| File | Purpose |
|---|---|
| `index.html` | Full website (single-page, zero dependencies) |
| `404.html` | Custom error page |
| `favicon.svg` | Browser tab icon |
| `manifest.json` | PWA / mobile home screen support |
| `sitemap.xml` | Google search indexing |
| `robots.txt` | Search crawler instructions |
| `netlify.toml` | Hosting config (security headers, caching, redirects) |

---

## Recommended Host: Cloudflare Pages

Free. Global CDN. Fastest performance worldwide. Perfect for this.

### Step 1 — Create a GitHub account (if you don't have one)
1. Go to **github.com** → Sign up (free)
2. Choose a username (e.g., `edge-x-ai`)

### Step 2 — Create a new repository
1. Click **New repository** (+ icon, top right)
2. Name it: `website`
3. Set to **Private**
4. Click **Create repository**

### Step 3 — Upload your files
1. Click **Add file → Upload files**
2. Drag and drop ALL files from your Edge-X.ai folder:
   - `index.html`
   - `404.html`
   - `favicon.svg`
   - `manifest.json`
   - `sitemap.xml`
   - `robots.txt`
   - `netlify.toml` *(keep this — harmless on Cloudflare)*
3. Click **Commit changes**

### Step 4 — Connect to Cloudflare Pages
1. Go to **dash.cloudflare.com** → Log in (or create free account)
2. Left sidebar → **Workers & Pages** → **Create application**
3. Click **Pages** tab → **Connect to Git**
4. Authorize GitHub → Select your `website` repository
5. Build settings:
   - **Framework preset**: None
   - **Build command**: *(leave blank)*
   - **Build output directory**: `/`
6. Click **Save and Deploy**

Cloudflare will deploy in ~60 seconds. You'll get a temporary URL like `website-abc.pages.dev`.

### Step 5 — Connect your domain (edge-x.ai)
1. In Cloudflare Pages → Your project → **Custom domains**
2. Click **Set up a custom domain**
3. Enter: `edge-x.ai` → Confirm

**If your domain is registered at Cloudflare** (recommended):
- DNS records are added automatically. Done.

**If your domain is at another registrar** (GoDaddy, Namecheap, etc.):
- Go to your registrar's DNS settings
- Add these records:
  ```
  Type: CNAME   Name: @    Value: website-abc.pages.dev
  Type: CNAME   Name: www  Value: website-abc.pages.dev
  ```
- DNS propagates in 5–60 minutes

### Step 6 — Enable email (hello@edge-x.ai, investors@edge-x.ai)
Cloudflare Email Routing is free and takes 2 minutes.
1. Cloudflare dashboard → Your domain → **Email** → **Email Routing**
2. Enable Email Routing
3. Add rules:
   - `hello@edge-x.ai` → forwards to `ash.agarwal@symx.ai`
   - `investors@edge-x.ai` → forwards to `ash.agarwal@symx.ai`
4. Verify your destination email address

---

## Alternative Host: Netlify (also free, easier form handling)

Use Netlify if you want the contact form to work without any backend code — Netlify captures form submissions automatically.

### Steps
1. Go to **netlify.com** → Sign up with GitHub (free)
2. Click **Add new site → Import an existing project → GitHub**
3. Select your repository
4. Build settings: leave all blank (static site)
5. Click **Deploy site**

You'll get a temporary URL like `edge-x-ai.netlify.app`.

### Connect domain on Netlify
1. Site settings → **Domain management → Add a domain**
2. Enter `edge-x.ai`
3. Follow DNS instructions (same as above — point CNAME records)

### Enable form notifications
1. Netlify dashboard → Your site → **Forms**
2. Click on `contact` form → **Form notifications**
3. Add email: `ash.agarwal@symx.ai`
4. Every form submission will now email you instantly

---

## After Launch — 5 Things to Do Immediately

### 1. Submit to Google Search Console (15 mins)
1. Go to **search.google.com/search-console**
2. Add property → Enter `https://edge-x.ai`
3. Verify via DNS (Cloudflare makes this 1-click)
4. Submit sitemap: `https://edge-x.ai/sitemap.xml`
5. Google will index your site within 48 hours

### 2. Set up Google Analytics 4 (optional, 10 mins)
1. Go to **analytics.google.com** → Create account
2. Create property → Web → Enter `edge-x.ai`
3. Copy the Measurement ID (G-XXXXXXXXXX)
4. Add to `index.html` just before `</head>`:
   ```html
   <script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
   <script>
     window.dataLayer = window.dataLayer || [];
     function gtag(){dataLayer.push(arguments);}
     gtag('js', new Date());
     gtag('config', 'G-XXXXXXXXXX');
   </script>
   ```

### 3. Create LinkedIn Company Page (20 mins)
1. linkedin.com → Work (grid icon) → Create a Company Page
2. Name: `Edge-X.ai`
3. URL: `linkedin.com/company/edge-x-ai`
4. Website: `https://edge-x.ai`
5. Industry: Technology / Artificial Intelligence
6. Post your first update: the launch announcement

### 4. Test performance score (5 mins)
1. Go to **pagespeed.web.dev**
2. Enter `https://edge-x.ai`
3. Target: 90+ on all four scores (Performance, Accessibility, Best Practices, SEO)

### 5. Set up uptime monitoring (free)
1. Go to **uptimerobot.com** → Sign up free
2. Add new monitor → HTTP(s) → `https://edge-x.ai`
3. Set check interval: 5 minutes
4. Add alert contact: `ash.agarwal@symx.ai`
5. You'll get an email if the site goes down

---

## Domain Transfer to Cloudflare (recommended for speed + cost)

If `edge-x.ai` is registered elsewhere, moving it to Cloudflare saves ~40% on renewal costs and makes DNS management seamless.

1. Cloudflare dashboard → **Domain Registration → Transfer Domains**
2. Enter `edge-x.ai`
3. Get auth code from current registrar
4. Complete transfer (~7 days)

---

## Security Checklist (already configured in netlify.toml / Cloudflare)

| Item | Status |
|---|---|
| HTTPS / SSL | ✅ Auto via Cloudflare or Netlify |
| HSTS header | ✅ In `netlify.toml` |
| X-Frame-Options (clickjacking) | ✅ Set to DENY |
| XSS protection | ✅ Enabled |
| Content-Type sniffing | ✅ Blocked |
| www → non-www redirect | ✅ Configured |
| Spam protection (honeypot) | ✅ In contact form |

---

## Updating the Website

Whenever you change content:
1. Edit the files in your folder
2. Go to GitHub → your `website` repo
3. Click on the file → Edit (pencil icon) → Paste new content → Commit
4. Cloudflare/Netlify auto-deploys within 60 seconds

For bigger updates, you can also drag-drop the whole folder again.

---

*Edge-X.ai — edge-x.ai — hello@edge-x.ai*
