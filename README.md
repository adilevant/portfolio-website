# adi-levant.com

Adì Levant's portfolio, hosted for free on GitHub Pages at **https://www.adi-levant.com**.
No build step: plain HTML pages plus one CSS file. Whatever is on the `main` branch is live.

```
index.html            Home
resume.html           Resume (timeline)
blog.html             Inspiration Station (post list + category filter)
post/*.html           One file per blog post
impressum.html        Impressum
datenschutz.html      Datenschutzerklärung
404.html              "Page not found"
css/style.css         All styling (colours at the top; phone rules in the @media (max-width: 760px) blocks)
fonts/                Poppins + Raleway, self-hosted (SIL Open Font License)
images/               All pictures and icons
files/cv.pdf          The "My concise CV" download
CNAME                 Tells GitHub the site lives at www.adi-levant.com
```

## How to update the site

The local copy lives in `Documents\portfolio-website` and is connected to
github.com/adilevant/portfolio-website.

1. **Edit** the files in that folder (or ask Claude to).
2. **Preview** locally before publishing: the `.claude` folder has a small preview
   server (`.claude/serve.ps1`), started from Claude's browser pane. It is private
   and never uploaded (see `.gitignore`).
3. **Publish**: commit and push to `main`. GitHub rebuilds the site in about a minute.

Avoid editing files directly on github.com while also changing them locally;
if you do, pull those changes first so the two copies don't conflict.

## Common changes

- **Replace the CV**: overwrite `files/cv.pdf` with the new PDF (keep the name).
  Visitors download it as `CV-Adi-Levant.pdf`.
- **Swap a picture**: replace the file in `images/` with one of the same name.
- **After changing `css/style.css`**: update the date in `style.css?v=…` on every page
  (all `.html` files, including `post/`), so visitors' browsers fetch the new
  styling right away instead of using a saved copy for up to 10 minutes.
- **New blog post**: copy a file in `post/`, change title, date and text, then add a
  matching card at the top of the list in `blog.html` with `data-cat="books"`,
  `"music"` or `"essays"`.
- **Optional pictures** that appear automatically once a file with this name exists:

  | File | What it is |
  |---|---|
  | `images/favicon.png` | Browser-tab icon (square, e.g. 192×192) |
  | `images/post-attention.jpg` | Blog cover for "Attention, Conversations, and Storytelling" |
  | `images/post-nubya.jpg` | Blog cover for "Nubya Garcia" |
  | `images/post-bordeaux.jpg` | Blog cover for "Books from Bordeaux" |
  | `images/book-the-years.jpg` | In the Bordeaux post: cover of *The Years* |
  | `images/book-paris-trilogy.jpg` | In the Bordeaux post: cover of *The Paris Trilogy* |

## Domain & hosting

- Domain `adi-levant.com` is registered at **INWX** (renews yearly; keep auto-renewal on).
- DNS is managed at INWX (Nameserver → adi-levant.com):

  | Type | Name | Value |
  |---|---|---|
  | A | *(empty)* | 185.199.108.153 |
  | A | *(empty)* | 185.199.109.153 |
  | A | *(empty)* | 185.199.110.153 |
  | A | *(empty)* | 185.199.111.153 |
  | CNAME | www | adilevant.github.io |

- GitHub → repository **Settings → Pages**: deploy from `main` / root, custom domain
  `www.adi-levant.com`, **Enforce HTTPS** on.
- Email (`adi.levant@posteo.de`) is with Posteo and independent of all of the above.
