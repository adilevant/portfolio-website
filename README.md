# adi-levant.com

Static version of the portfolio, hosted for free on GitHub Pages.
No build step: plain HTML + one CSS file. Edit a page and upload it, done.

```
index.html            Home
resume.html           Resume
blog.html             Inspiration Station (post list + category filter)
post/*.html           One file per blog post
impressum.html        Impressum  (fill in the [placeholders]!)
datenschutz.html      Datenschutzerklärung (fill in the [placeholders]!)
404.html              "Page not found"
css/style.css         All styling (colours are at the top)
fonts/                Poppins + Raleway, self-hosted (SIL Open Font License)
images/               All pictures – see list below
files/cv.pdf          The "My concise CV" download
CNAME                 Tells GitHub the site lives at www.adi-levant.com
```

Old Wix links like `adi-levant.com/resume` and `/post/nubya-garcia` keep working.

## Images

All page photos and graphics are in `images/` (AVIF format, small and fast).
To swap one, upload a new file with the same name.

Optional – these slots are empty; the site looks fine without them, and they appear automatically once a file with that name is uploaded:

| File | What it is |
|---|---|
| `favicon.png` | Browser-tab icon (square, e.g. 192×192) |
| `post-attention.jpg` | Blog – cover for "Attention, Conversations, and Storytelling" |
| `post-nubya.jpg` | Blog – cover for "Nubya Garcia" |
| `post-bordeaux.jpg` | Blog – cover for "Books from Bordeaux" |
| `book-the-years.jpg` | In the Bordeaux post – cover of *The Years* |
| `book-paris-trilogy.jpg` | In the Bordeaux post – cover of *The Paris Trilogy* |

And the CV PDF as `files/cv.pdf`.

## Going live (one-time, ~20 minutes)

### 1. Put the files on GitHub
1. Create a free account at github.com.
2. Click **+ → New repository**. Name it e.g. `adi-levant-website`, set it **Public**, create it.
3. On the empty repo page click **uploading an existing file**, drag in *everything inside this folder* (not the folder itself, and you can skip `.claude`), then **Commit changes**.
   The `fonts`, `css`, `images`, `post` and `files` folders upload fine with drag & drop.

### 2. Turn on GitHub Pages
1. Repo → **Settings → Pages**.
2. *Source*: **Deploy from a branch**, branch **main**, folder **/ (root)** → Save.
3. Under *Custom domain* it should already show `www.adi-levant.com` (from the CNAME file). After DNS works (step 3), tick **Enforce HTTPS**.
4. Test it first at `https://<your-username>.github.io/adi-levant-website/` (after a minute or two).

### 3. Point the domain at GitHub
Where is the domain registered? If you bought it **through Wix**, manage DNS in Wix → *Domains → adi-levant.com → Manage DNS records*. If it's at another registrar, do it there.

Set these records (delete any old A / CNAME records for `@` and `www` that point to Wix):

| Type | Host / Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | `<your-username>.github.io` |

DNS can take from minutes up to 24 h. Then tick **Enforce HTTPS** in Settings → Pages.

### 4. Cancel the expensive Wix plan – in the right order
1. Only after the new site works on www.adi-levant.com, cancel the Wix **Premium / site plan** (that's the ~350 €).
2. **Don't cancel the domain** if it's registered at Wix – it's a separate, much cheaper yearly subscription. If you'd rather leave Wix entirely, transfer the domain to a registrar such as INWX, Porkbun or Namecheap (~10–20 €/year): unlock it in Wix and request the transfer code (Auth/EPP code).
3. Your email (`adi.levant@posteo.de`) is with Posteo, not Wix, so cancelling Wix doesn't affect it.

## Editing later
- **Text**: on github.com open the file → pencil icon → edit → *Commit changes*. Live in ~1 minute.
- **New blog post**: copy one file in `post/`, change the title, date and text, then add a matching card at the top of the list in `blog.html` (with `data-cat="books"`, `"music"` or `"essays"`).
