# Hollogrammic Studios website

Plain HTML site for hollogrammic.com, hosted on GitHub Pages. No build step: edit the files, push, and the site updates.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site (styles and script are inside it) |
| `404.html` | Shown for any address that doesn't exist |
| `favicon.svg` | Browser tab icon |
| `CNAME` | Tells GitHub Pages the custom domain is `hollogrammic.com`. Don't delete it |
| `images/` | Game art (from the Steam store kit): `capsule.jpg`, `logo.png`, hero slides `hero-*.jpg`, screenshots `shot-*.jpg`, and `og.jpg` (1200x630 link preview) |

## Things to fill in

All the game info is in one place: the `SITE` block near the bottom of `index.html` (search for `EDIT THIS`). Fill in:

- `title`, `tagline`, `description`, `genres`, `release`
- `about` (paragraphs for "About the game"; give a block a `heading` to start a sub-section) and `features` (bullet list). Leave either empty to hide it
- `steamAppId`: the number in your Steam store URL. It powers every "Wishlist on Steam" button
- `youtubeTrailerId`: the "Watch trailer" buttons only appear once this is set
- `capsule`: tall cover art (600x900; your Steam library capsule works)
- `slides`: four 16:9 screenshots (1920x1080). They fill the hero carousel and the gallery
- `email` and any `socials` (blank ones stay hidden)

Put images in the `images/` folder, then write paths like `images/shot-3.jpg`. Empty image values show placeholder art.

- `slides` fill the hero carousel. Use 16:9 art with no HUD or logo, because the title and buttons sit on top.
- `screenshots` fill the gallery under the description. Normal in-game screenshots (HUD is fine).
- `logo` replaces the text title in the hero. Leave it `''` to show the title as text.

## Publish on GitHub Pages

The site is served from the `ErikHeDev/ErikHeDev.github.io` repo, branch `main`, folder `/ (root)`, with the custom domain `hollogrammic.com` and Enforce HTTPS on. Pushing to `main` updates the live site within a minute or two.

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

The site uses `erik.helmers@hollogrammic.com` (Hover email). To change it, edit `email` in the `SITE` block in `index.html`.
