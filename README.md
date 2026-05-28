# Elevate Web Studio — Deployment Package

## Files Included
- `index.html` — Complete website (self-contained, no dependencies)
- `robots.txt` — SEO crawler instructions
- `sitemap.xml` — Update URLs before going live
- `.htaccess` — Apache server config (caching, HTTPS redirect, compression)
- `_headers` — Netlify headers config
- `vercel.json` — Vercel deployment config
- `netlify.toml` — Netlify deployment config

## Deployment Options

### Option 1: Netlify (Recommended — Free)
1. Go to https://netlify.com and sign up
2. Drag and drop this entire folder onto the Netlify dashboard
3. Your site is live instantly with a free SSL certificate
4. Connect your custom domain in Site Settings → Domain Management

### Option 2: Vercel (Free)
1. Go to https://vercel.com and sign up
2. Install Vercel CLI: npm i -g vercel
3. Run `vercel` inside this folder
4. Follow the prompts — live in seconds

### Option 3: Traditional Hosting (cPanel/FTP)
1. Upload all files to your `public_html` folder via FTP
2. Make sure `index.html` is in the root
3. The `.htaccess` file handles HTTPS redirect automatically

### Option 4: GitHub Pages
1. Create a new GitHub repository
2. Upload all files
3. Go to Settings → Pages → Deploy from main branch

## Before Going Live — Checklist
- [ ] Update `sitemap.xml` with your real domain
- [ ] Update `robots.txt` sitemap URL with your real domain
- [ ] Switch Stripe from TEST mode to LIVE mode in your Stripe dashboard
- [ ] Add your logo to Stripe Branding settings (gold #C9A84C)
- [ ] Set up Google Analytics (add GA4 tag to index.html <head>)
- [ ] Test on mobile (iPhone + Android)
- [ ] Test all pricing buttons → Stripe checkout
- [ ] Test contact form

## Stripe Live Mode
Your current Stripe link is in TEST mode:
`https://buy.stripe.com/test_28E8wPdrE4D67em48B77O00`

Replace with your LIVE payment link from:
Stripe Dashboard → Payment Links → Create new link

## Support
elevate.webstudio28@gmail.com
+44 7704 550300
