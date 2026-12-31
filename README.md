# Static Blog Example

Live demo: <https://lornatang.github.io/static-blog-example/>

A small, hand-built personal blog that uses the same files on **GitHub Pages** and **Cloudflare Pages**.

- No framework, no npm install, no build step, no external requests.
- Responsive layout, light/dark theme, reading progress, active table of contents, copy-to-clipboard, and an accessible tabbed interactive figure.
- Cloudflare Pages extras: `_headers` (CSP + cache policy) and `_redirects` (true 302 redirects).
- GitHub Pages: included workflow in `.github/workflows/pages.yml`; `/go/github/` falls back to a tiny meta-refresh page because GitHub Pages ignores `_redirects`.

## Preview locally

```bash
cd /Users/lcy/Downloads/static-blog-example
python3 -m http.server 8787 --directory site
open http://127.0.0.1:8787/
```

## Files

```text
static-blog-example/
├── .github/workflows/pages.yml   # GitHub Pages deployment (uploads ./site)
├── README.md
└── site/                         # publish this directory
    ├── index.html                # homepage
    ├── blog/index.html           # writing index
    ├── blog/static-first/        # full sample article
    ├── go/github/index.html      # GitHub Pages redirect fallback
    ├── assets/                   # style.css, post.css, site.js, post.js, theme-init.js
    ├── 404.html
    ├── _headers                  # Cloudflare Pages only
    ├── _redirects                # Cloudflare Pages only
    ├── favicon.svg
    └── robots.txt
```

## Deploy to GitHub Pages

1. Create a public repository and push this folder to the `main` branch.
2. In the repository, open **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.
3. Push again (or run the **Deploy static site to Pages** workflow). The workflow publishes `./site`.
4. Site is available at `https://<user>.github.io/<repo>/`.
5. For a custom domain: **Settings → Pages → Custom domain**, enter the domain, then configure DNS per GitHub's docs: apex `A`/`AAAA` records for the root domain plus a `www` `CNAME` to `<user>.github.io`; wait for DNS check, then enable **Enforce HTTPS**.

All links in `site/` are relative, so the project-site URL with a `/repo/` prefix works without edits.

## Deploy to Cloudflare Pages

1. In Cloudflare Dashboard, open **Workers & Pages → Create → Pages → Connect to Git** and select the repository.
2. Framework preset: **None**. Build command: **leave empty**. Build output directory: **`site`**.
3. Deploy. Branch pushes get preview URLs; `main` becomes production.
4. Custom domain: **Custom domains → Set up a custom domain**. If DNS is already on Cloudflare, it creates the record and certificate automatically.
5. `site/_headers` and `site/_redirects` are picked up automatically at deploy time. `/go/github/` returns a real 302, and the CSP/security/cache headers are applied.

Direct upload without Git also works: upload the contents of `site/` as the project's files.

## Customize

- Replace the demo persona (`Lin Chen`) and copy in `site/index.html`, `site/blog/index.html`, and `site/blog/static-first/index.html`.
- Change colors and typography tokens at the top of `site/assets/style.css` (`:root` and `[data-theme="dark"]`).
- Toggle light/dark in the header; preference is stored in `localStorage` under `theme`.
- Edit `site/_redirects` for Cloudflare redirects. If you add a redirect, also add a small fallback page under `site/go/.../index.html` if it needs to work on GitHub Pages.
- Replace `site/robots.txt`; add a sitemap after you know your final canonical domain.

## Platform differences in this example

| Feature | GitHub Pages | Cloudflare Pages |
|---|---|---|
| Site files | yes | yes |
| Custom domain + HTTPS | yes, via repo settings + DNS | yes, via Pages custom domains |
| `_headers` CSP/cache | ignored (file is served as text) | applied |
| `_redirects` 302 | ignored | applied |
| `/go/github/` | HTML meta-refresh fallback | 302 redirect |
| Private repo on free plan | no (public repository on Free) | yes |
| Branch preview URLs | no | yes |

## Optional: custom domain

Buy the domain from any registrar. Both hosts stay free for this scale; the domain is the only recurring cost. If the DNS is on Cloudflare, Cloudflare Pages setup is one click. On GitHub Pages, use GitHub's documented apex `A`/`AAAA` records and `www` CNAME.
