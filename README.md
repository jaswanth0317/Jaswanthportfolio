# Portfolio — Gujjala Jaswanth Kumar

A single-file personal portfolio. No build step, no dependencies, no framework.
Just open `index.html` and it works.

---

## Before you publish — 3 things to fix

Open `index.html` in any text editor and search for these:

| Find | Replace with |
|---|---|
| `YOUR-LINKEDIN-HANDLE` (appears **twice**) | your real LinkedIn username, e.g. `jaswanth-kumar-g` |
| `Open to opportunities` | change or delete if you're not job-hunting |
| `jaswanth0317@gmail.com` | already correct — leave it, or swap to a work email |

Your resume also has a phone number. I deliberately **left it off** the site — public pages get scraped by spam bots. Add it back only if you want it.

---

## Putting it on GitHub (the easy way — all in the browser)

**1. Create the repo**

Go to [github.com/new](https://github.com/new).

- Repository name: **`YOUR-USERNAME.github.io`** — replace `YOUR-USERNAME` with your exact GitHub username. This exact name is what gets you the clean URL.
- Set it to **Public** (GitHub Pages needs this on free accounts)
- Don't tick "Add a README"
- Click **Create repository**

**2. Upload the file**

On the new empty repo page, click **uploading an existing file**.
Drag `index.html` in. Click **Commit changes**.

**3. Turn on Pages**

Go to **Settings** → **Pages** (left sidebar).

- Source: **Deploy from a branch**
- Branch: **`main`**, folder: **`/ (root)`**
- Click **Save**

**4. Wait ~2 minutes**

Refresh the Pages settings page. You'll see:

> Your site is live at `https://YOUR-USERNAME.github.io/`

That's your portfolio link. Put it on your LinkedIn, your resume, and your Instagram bio.

---

## If you prefer the command line

```bash
cd path/to/this/folder
git init
git add .
git commit -m "Portfolio site"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
git push -u origin main
```

Then do step 3 above (Settings → Pages) once.

---

## Updating it later

Edit `index.html`, then either drag the new file into GitHub (it'll overwrite),
or run:

```bash
git add . && git commit -m "Update" && git push
```

Changes go live in about a minute.

---

## Want a custom domain?

If you buy something like `jaswanthkumar.in`:

1. Add a file named `CNAME` to the repo containing just your domain
2. At your domain registrar, point a CNAME record to `YOUR-USERNAME.github.io`
3. In Settings → Pages, enter the domain and tick **Enforce HTTPS**

---

## What's inside

| Section | Content |
|---|---|
| Hero | Name, role, location, contact buttons |
| About | Professional summary + quick facts panel |
| Expertise | 6 skill groups as tag cards |
| Experience | Timeline — Sennova, Datavalley, The Park Hotel |
| Projects | 4 cards — MBA project, academic project, Instagram, digital products |
| Education | MBA + BHM, plus 5 certifications |
| Contact | Email, LinkedIn, Instagram |

Everything (HTML, CSS, JavaScript) lives in that one file. Fonts come from Google Fonts;
the page still renders fine without them.

**Colours** are CSS variables at the very top of the file — change `--accent` from
`#e0a458` to any hex code to re-skin the whole site in one edit.
