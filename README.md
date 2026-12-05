# Hollogrammic Studios website

Plain HTML site for hollogrammic.com, hosted on GitHub Pages. No build step: edit the files, push, and the site updates.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site (styles and script are inside it) |
| `404.html` | Shown for any address that doesn't exist |
| `favicon.svg` | Browser tab icon |
| `CNAME` | Tells GitHub Pages the custom domain is `hollogrammic.com`. Don't delete it |
| `images/` | Create this folder for screenshots, cover art and `og.png` |

## Things to fill in

All the game info is in one place: the `SITE` block near the bottom of `index.html` (search for `EDIT THIS`). Fill in:

- `title`, `tagline`, `description`, `genres`, `release`
- `steamAppId`: the number in your Steam store URL. It powers every "Wishlist on Steam" button
- `youtubeTrailerId`: the "Watch trailer" buttons only appear once this is set
- `capsule`: tall cover art (600x900; your Steam library capsule works)
- `slides`: four 16:9 screenshots (1920x1080). They fill the hero carousel and the gallery
- `email` and any `socials` (blank ones stay hidden)

Put images in an `images/` folder, then write paths like `images/shot1.jpg`. Until you add them, the site shows placeholder art. Also add `images/og.png` (1200x630) for link previews.

## Publish on GitHub Pages

1. Create a new **public** repo on GitHub (for example `hollogrammic-site`).
2. Push these files to the `main` branch, with `index.html` at the top level.
3. In the repo, go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, then pick `main` and `/ (root)` and save.
4. Still on that page, under **Custom domain**, enter `hollogrammic.com` and save.
5. Once the DNS check passes (see below), tick **Enforce HTTPS**. The certificate can take up to an hour or so to appear.

Optional but recommended: verify the domain under your GitHub account's **Settings → Pages → Add a domain**. This stops anyone else from claiming it on GitHub Pages. GitHub gives you a TXT record to add at Hover.

## DNS at Hover

In Hover, go to the domain, then open the **DNS** tab.

1. Delete Hover's default records that point at its parking page. These are usually an `A` record for `@` and an `A` record (or CNAME) for `*`, and sometimes one for `www`.
2. Add these records:

| Type | Host | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |
| CNAME | www | YOUR-GITHUB-USERNAME.github.io |

Use your own GitHub username in the CNAME value. If the repo belongs to an organization, use the organization name.

DNS changes usually show up within an hour, but they can take up to a day. Once they're live, both `hollogrammic.com` and `www.hollogrammic.com` will open the site, and `www` redirects to the bare domain.

To check from a terminal:

```
dig hollogrammic.com +short
dig www.hollogrammic.com +short
```

## Email

The site uses `hello@hollogrammic.com`. That address won't receive anything until you set up email. Hover sells email forwarding, which forwards it to one of your existing inboxes. Otherwise, put an address you already have in `index.html`.
