# Deploy billcreate.in to GitHub Pages

## One-time setup (15 minutes)

### Step 1 — Create a GitHub repo

1. Go to github.com → New repository
2. Name it exactly: `billcreate.github.io`
3. Set it to **Public**
4. Do NOT add a README (keep it empty)

### Step 2 — Push this folder

```bash
cd /Users/rinkesh/Desktop/BillCreate/privacy-site

git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/billcreate.github.io.git
git push -u origin main
```

Replace `YOUR_GITHUB_USERNAME` with your actual GitHub username.

### Step 3 — Enable GitHub Pages

1. In the repo → Settings → Pages
2. Source: **Deploy from a branch**
3. Branch: `main` / `/ (root)`
4. Click Save

Your site will be live at `https://YOUR_GITHUB_USERNAME.github.io` in ~2 minutes.

### Step 4 — Connect your custom domain

> Skip this if you don't own billcreate.in yet. The site works fine at the github.io URL for Play Store submission — just update the URLs in app.json.

1. Buy `billcreate.in` from Namecheap / GoDaddy / Google Domains (~₹1000/year)
2. In your domain's DNS settings, add these records:

| Type | Name | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | YOUR_GITHUB_USERNAME.github.io |

3. In GitHub repo → Settings → Pages → Custom domain → enter `billcreate.in`
4. Check **Enforce HTTPS**
5. DNS propagation takes 10–30 minutes

### Step 5 — Verify URLs work

- https://billcreate.in → home page
- https://billcreate.in/privacy → privacy policy ✓ (this is what Play Store needs)
- https://billcreate.in/terms → terms of service
- https://billcreate.in/support → support / FAQ

---

## Don't own the domain yet?

Use a free alternative for your initial Play Store submission:

1. After pushing to GitHub Pages, your URLs will be:
   - `https://YOUR_USERNAME.github.io/privacy`

2. Update `app.json` temporarily:
```json
"privacyPolicyUrl": "https://YOUR_USERNAME.github.io/privacy"
```

3. Buy the domain later and update the URL in a future app update.
