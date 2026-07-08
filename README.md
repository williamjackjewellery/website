# William Jack Jewellery — Website

A plain static site. `index.html` holds the markup, styles and scripts, and the
`assets/` folder holds the images and fonts. No build step, no dependencies.

```
WJJ Vercel/
├── index.html      ← the page (~90 KB)
├── assets/         ← images + fonts
├── vercel.json
└── README.md
```

## Deploy to Vercel via GitHub

### 1. Put it on GitHub
Create an empty repo on github.com, then from inside this folder:
```bash
git init
git add .
git commit -m "William Jack Jewellery site"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```
(You can also drag the whole folder onto GitHub's "upload files" page — every file is
now well under GitHub's 25 MB per-file limit.)

### 2. Deploy on Vercel
1. Go to https://vercel.com and sign in with GitHub.
2. **Add New… → Project**, and import the repo.
3. Leave all defaults — Framework Preset **Other**, no build command. Vercel serves
   `index.html` and the `assets/` folder automatically.
4. Click **Deploy**.

Live at `https://<project-name>.vercel.app`. Every `git push` to `main` redeploys.

### Deploy without GitHub (fastest)
```bash
npm i -g vercel
vercel --prod   # run from inside this folder
```

## Custom domain
Vercel project → **Settings → Domains → Add**, then follow the DNS steps.

## Editing
`index.html` is normal HTML/CSS/JS — open it in any editor to change text or styling.
To swap an image, drop a new file into `assets/` and update its reference in
`index.html`.
