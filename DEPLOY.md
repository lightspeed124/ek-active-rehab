# How to Deploy EK Active Rehab Website

Choose one method below. All are free for static sites.

---

## Option A: Netlify (easiest — drag and drop)

### Step 1: Get your folder ready
- Use the **ek-active-rehab** folder (this project). It should contain: `index.html`, `style.css`, `script.js`, and the `images/` folder.

### Step 2: Go to Netlify Drop
- Open: **https://app.netlify.com/drop**

### Step 3: Sign up or log in
- Create a free Netlify account or log in.

### Step 4: Deploy
- **Drag the entire ek-active-rehab folder** onto the drop area.
- Wait for the upload to finish.

### Step 5: Get your live URL
- Netlify will show a URL like `https://random-name-12345.netlify.app`. Click it to view your site.

### Step 6 (optional): Custom domain
- In Netlify: **Site settings → Domain management → Add custom domain** (e.g. `ekactiverehab.ca`).

---

## Option B: Netlify with Git (auto deploy on push)

### Step 1: Create a new GitHub repo
- Create a repo named e.g. **ek-active-rehab** at https://github.com/new (do **not** initialise with README if this folder already has one).

### Step 2: Push this project to GitHub
From the **ek-active-rehab** folder in Terminal:

```bash
cd /Users/terrysong/crossing-game/ek-active-rehab
git init
git add .
git commit -m "Initial commit: EK Active Rehab website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/ek-active-rehab.git
git push -u origin main
```
(Replace `YOUR_USERNAME` with your GitHub username.)

### Step 3: Connect to Netlify
- Go to **https://app.netlify.com** → **Add new site → Import an existing project**.
- Choose **GitHub** and select the **ek-active-rehab** repository.

### Step 4: Build settings
- **Branch:** `main`
- **Build command:** leave empty
- **Publish directory:** `.` (one dot = root)
- Click **Deploy site**.

### Step 5: Live URL
- Your site will be at `https://something.netlify.app`. Every push to `main` will auto-deploy.

---

## Option C: Vercel

### Drag and drop
- Go to **https://vercel.com/new** and drag the **ek-active-rehab** folder onto the page. Vercel will deploy and give you a URL.

### With Git
- Push **ek-active-rehab** to GitHub (as in Option B, Step 2). Then in Vercel: **Add New → Project** → Import your **ek-active-rehab** repo → **Deploy**. Root directory: `.`

---

## Option D: GitHub Pages

### Step 1: Push to GitHub
- Create a repo (e.g. `ek-active-rehab`) and push this project as in Option B, Step 2.

### Step 2: Enable Pages
- On GitHub: open the repo → **Settings → Pages**.
- **Source:** Deploy from a branch  
- **Branch:** `main`  
- **Folder:** `/ (root)`  
- **Save**.

### Step 3: View site
- After a minute or two: **https://YOUR_USERNAME.github.io/ek-active-rehab/**

---

## Checklist before deploy

- [ ] Update phone, email, address, and Facebook link in `index.html` if needed.
- [ ] Replace images in `images/` with your own if desired.
- [ ] Test the site locally (`python3 -m http.server 8000`).

---

## Quick reference

| Method         | Best for            | URL example                     |
|----------------|---------------------|----------------------------------|
| Netlify Drop   | Fastest, no Git     | `https://xyz.netlify.app`       |
| Netlify + Git  | Auto deploy on push | `https://xyz.netlify.app`       |
| Vercel         | Same as above       | `https://xyz.vercel.app`        |
| GitHub Pages   | Free hosting        | `https://user.github.io/repo/`  |
