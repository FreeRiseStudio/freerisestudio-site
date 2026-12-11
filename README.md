# freerisestudio.com

The website for **FreeRise Studio**: the animated splash, a game and playtest page, an email signup and a press kit.

Plain static HTML/CSS with no build step: everything in `public/` is served as is.

| File (in `public/`) | What it is |
| --- | --- |
| `index.html` | Home page: animated splash (inline SVG + CSS animation), then the game section, playtest steps, email signup and footer. |
| `styles.css` | Shared styles for the sections below the splash and for the press kit. |
| `press/index.html` | Press kit at `/press/`: fact sheet, descriptions, trailer/screenshot slots, logo downloads, contact. |
| `press/logo/` | Downloadable logo files: FreeRise Studio (light, dark, feather icon) and Rook & Rampart (transparent, dark, 920×430 capsule); PNG + SVG. |
| `media/rook-rampart-logo.svg` | Rook & Rampart Battlements logo used as the game section title and in the press kit. |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-*.png`, `site.webmanifest` | Feather icons for browser tabs, phones and bookmarks. |
| `og-image.png` | Preview image shown when the link is shared on X, Discord, etc. |
| `fonts/bricolage-700.woff2` | Bricolage Grotesque Bold (SIL Open Font License), subset to Latin. |
| `fonts/bricolage-800c.woff2` | Bricolage Grotesque Condensed ExtraBold (same licence), the poster headline font, matching the wordmark. |
| `_headers` | Response headers (security headers, font caching). |

## Deploying on Cloudflare (Workers)

`wrangler.jsonc` tells Cloudflare to serve the `public/` folder as static assets.
The Worker is connected to this repo, with:

- Production branch: `main`
- Build command: *(empty)*
- Deploy command: `npx wrangler deploy`

Every merge to `main` deploys automatically. Add `freerisestudio.com` (and `www`) under the Worker's
**Settings → Domains & Routes**. The `name` in `wrangler.jsonc` must match the Worker's name in the dashboard.

## Editing

Every spot waiting on real content has a `PLACEHOLDER` HTML comment next to it. Search the files for `PLACEHOLDER` to find them all.
On the page, placeholder text has a dashed gold underline (`class="ph-text"`) and media slots are dark "screens" with a PLACEHOLDER sticker (`class="screen"`).

- **Discord invite:** https://discord.gg/Cj2hbURfkK (permanent invite, used in `index.html` and `press/index.html`).
- **Email signup:** goes to MailerLite (account "FreeRise Studio"). The form in `index.html` keeps the site's own look and posts to the MailerLite form URL in its `action`, with `fields[email]`, `ml-submit` and `anticsrf`. Google reCAPTCHA (on in the MailerLite form) loads only when someone starts typing; if you turn reCAPTCHA off in MailerLite, set the form's `data-recaptcha=""`. On success the form swaps for a "You're on the list!" card.
- **Game section (Rook & Rampart):** the big slot under the title plays a silent 12-second gameplay loop (`public/media/header-loop.mp4`, poster `header-loop-poster.webp`). Below the feature cards, the trailer (`public/media/trailer.mp4`, 27 s with music, poster `trailer-poster.webp`) plays on click; the press kit uses the same file. Screenshots live in `public/media/shots/` (`NAME.webp` full size for the viewer and press downloads, `NAME-800.webp` for the grid); feature card images are `public/media/feature-*.webp`. To add a screenshot, copy a `<li>` in the `.gallery` list in `index.html`. Cloudflare serves files up to 25 MiB, so keep videos under that.
- **Game name, pitch and press copy:** replace the highlighted `ph-text` spans and remove the `ph-text` wrapper.
- Social links and the contact email are in the footer of each page.
