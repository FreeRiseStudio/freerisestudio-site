# freerisestudio.com

The website for **FreeRise Studio**: the animated splash, a game and playtest page, an email signup and a press kit.

Plain static HTML/CSS with no build step: everything in `public/` is served as is.

| File (in `public/`) | What it is |
| --- | --- |
| `index.html` | Home page: animated splash (inline SVG + CSS animation), then the game section, playtest steps, email signup and footer. |
| `styles.css` | Shared styles for the sections below the splash and for the press kit. |
| `press/index.html` | Press kit at `/press/`: fact sheet, descriptions, trailer/screenshot slots, logo downloads, contact. |
| `press/logo/` | Downloadable logo files (light, dark, feather icon; PNG + SVG). |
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

- **Discord invite:** replace every `https://discord.gg/REPLACE-WITH-INVITE` (in `index.html` and `press/index.html`) with the real invite link.
- **Email signup:** set the form's `action` in `index.html` to your provider's URL (Buttondown or Mailchimp, see the comment above the form). While it's empty, the form shows a "not connected yet" message instead of submitting.
- **Gameplay clip and screenshots:** put files in `public/media/` and put a `<video>` / `<img>` inside each `.screen` (and remove its sticker and label) (example markup is in the comments).
- **Game name, pitch and press copy:** replace the highlighted `ph-text` spans and remove the `ph-text` wrapper.
- Social links and the contact email are in the footer of each page.
