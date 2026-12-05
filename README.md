# Hollogrammic Studios website

Plain HTML site for hollogrammic.com, hosted on GitHub Pages. No build step: edit the files, push, and the site updates.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The home page: featured carousel, a card for each game, the studio and contact (styles and script are inside it) |
| `full-moon-uprising.html` | Full Moon Uprising's own page, at hollogrammic.com/full-moon-uprising |
| `404.html` | Shown for any address that doesn't exist |
| `favicon.svg` | Browser tab icon |
| `CNAME` | Tells GitHub Pages the custom domain is `hollogrammic.com`. Don't delete it |
| `images/full-moon-uprising/` | That game's art, from the Steam store kit (see below) |

Each game gets its own page file at the top level. GitHub Pages serves `full-moon-uprising.html` at `hollogrammic.com/full-moon-uprising`, without the `.html`.

## Things to fill in

Each page has an `EDIT THIS` block near the bottom (search for `EDIT THIS`). Leave a value as `''` to hide it; empty images show placeholder art.

### A game's page (`full-moon-uprising.html`)

The `GAME` block holds everything on that page:

- `title`, `status`, `release`, `platform`, `tagline`, `description` (the Steam short description), `genres`
- `about` (paragraphs for "About the game"; give a block a `heading` to start a sub-section) and `features` (bullet list). Leave either empty to hide it
- `steamAppId`: the number in your Steam store URL. It powers every "Wishlist on Steam" button
- `youtubeTrailerId`: the "Watch trailer" buttons only appear once this is set
- `banner`: wide art behind the title at the top, with no text (the Steam library hero works)
- `logo`: transparent logo shown instead of the text title. Leave it `''` to show the title as text
- `capsule`: tall cover art, 600x900 (the Steam library capsule)
- `screenshots`: the gallery. Normal in-game 16:9 screenshots (HUD is fine)

The page's `<title>` and `description`/`og:` tags at the top of the file are what Google, Discord and iMessage show. Keep them in step with `GAME`.

### The home page (`index.html`)

The `SITE` block has a short entry per game in `games`, plus the studio's `email` and `socials`:

- `slug`: the page's file name without `.html`, so `full-moon-uprising` links to `full-moon-uprising.html`
- `title`, `status`, `tagline`, `description`, `steamAppId`, `logo`: the same values as on the game's page. **When you change one (say `status` on release day), change it in both files.**
- `card`: wide art for the game's card, 920x430 (the Steam header capsule)
- `slides`: the hero carousel. 16:9 art (1920x1080) with no HUD or logo, because the title and buttons sit on top

The first game in `games` is the featured one: the top bar's "Wishlist on Steam" button points to it.

`email` and `socials` also appear in every game page's `SITE` block. Change them in each file.

## Adding a game

1. Copy `full-moon-uprising.html` and name it after the new game, for example `my-new-game.html`. That becomes `hollogrammic.com/my-new-game`, so use lowercase letters and dashes.
2. Make a folder `images/my-new-game/` for its art.
3. In the new file, fill in the `GAME` block, and update the `<title>`, `description`, `og:` and `canonical` tags at the top.
4. In `index.html`, add an entry to `SITE.games` with `slug: 'my-new-game'`. Put it first to make it the featured game.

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

The site uses `erik.helmers@hollogrammic.com` (Hover email). To change it, edit `email` in the `SITE` block of `index.html` and of each game page.
