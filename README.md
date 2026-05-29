# Marketingsmith — Grace C. Steven

Personal portfolio website for Grace C. Steven, Brand Value Architect.

## Files

| File | Page |
|------|------|
| `index.html` | Home |
| `about.html` | About / Experience |
| `portfolio.html` | Portfolio — Hello Peatlands case study |
| `contact.html` | Contact |
| `media.html` | Media & Reel |
| `style.css` | Shared stylesheet |

Images are loaded directly from the existing Wix CDN URLs (no download needed).

---

## Deploy to GitHub Pages in 4 steps

1. **Create a new GitHub repository** at [github.com/new](https://github.com/new)  
   Name it anything, e.g. `marketingsmith` or `portfolio`

2. **Upload these files** — drag and drop all 6 files into the repo via the GitHub web interface  
   (or use `git push` if you prefer the command line)

3. **Enable GitHub Pages**  
   → Go to your repo → Settings → Pages  
   → Under *Source*, choose **Deploy from a branch**  
   → Select `main` branch, `/ (root)` folder  
   → Click Save

4. **Your site will be live** at:  
   `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`  
   (Takes about 1–2 minutes to go live)

---

## Contact Form Setup (free)

GitHub Pages only serves static files — forms need a free backend.

1. Sign up free at [formspree.io](https://formspree.io)
2. Create a new form — you'll get an endpoint like `https://formspree.io/f/xrgvabcd`
3. Open `contact.html` and replace `YOUR_FORM_ID` with your actual ID:
   ```html
   <form action="https://formspree.io/f/xrgvabcd" method="POST">
   ```

---

## Custom Domain (optional)

To use your own domain (e.g. `www.marketingsmith.com`):
1. In GitHub Pages settings, add your custom domain
2. At your domain registrar, add a CNAME record pointing to `YOUR-USERNAME.github.io`

---

## Updating Content

Edit the relevant HTML file directly in GitHub's web editor, commit the change, and the site updates automatically within seconds.

---

*Built with plain HTML + CSS. No frameworks, no build steps. Just files.*
