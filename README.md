# Curigrove — first website

A lightweight, responsive, accessible studio website. No dependencies, build tools, paid hosting, trackers, or external fonts required.

## Contents
All site files live in the repository root and are referenced with root-relative paths (for example `/styles.css`), which suits the `www.curigrove.com` custom domain.
- `index.html` — homepage: hero, three primary project modules (Music Tree, Go World, Molumiya), studio approach, a short "From the Journal" entry
- `journal/index.html` — the Journal
- `impressum/index.html`, `datenschutz/index.html` — legal pages (currently drafts with placeholders; see below)
- `index (1).html` — compatibility page that redirects the old `/index%20(1).html` address to `/` without JavaScript
- `styles.css` — design and responsive layout
- `site.js` — current copyright year
- `logo.svg`, `favicon.svg` — vector identity
- `hero-grove.svg` — original vector illustration (kept unchanged; not shown on the current homepage)
- `images/lumis/` — small, website-owned crops of the original Lumi character sheets (do not edit, mirror or replace)
- `images/ink-wash/` — decorative ink-wash scenery and textures for the homepage (see below)
- `CNAME` — custom domain for GitHub Pages; do not edit

## Preview locally
Because links are root-relative, open the site through a local HTTP server from the repository root rather than double-clicking the file, for example:

```
python -m http.server 8000
```

Then visit `http://localhost:8000/`, `/journal/`, `/impressum/`, `/datenschutz/` and `/index%20(1).html` and check that styles, images and links load.

## Design notes (homepage, ink-wash refinement)
- Style: contemporary Chinese literati painting, bright and minimal: almost-white rice paper, charcoal / deep pine ink, sage, mineral blue-gray, muted earth, and cinnabar only for the small seal marks. Colours, type and spacing are CSS custom properties at the top of `styles.css`; the Journal and legal pages share the tokens, but the paper texture and all scenery are applied to the homepage only (`body.home` and homepage classes). No web fonts are loaded and there is no Chinese text on the page; the seal beside the headline is a leaf mark, not a character.
- Scenery in `images/ink-wash/` is original artwork painted procedurally for this site (seeded brush, wash and texture code rendered in Chrome canvas and exported as WebP with alpha): `hero-landscape` (layered mountains, mist, pine), `plum-branch`, `bamboo-sprig` (revealed when a module unrolls), `rock-low` (Lugigi's perch), `grove-shore` (distant hills and water lines below the modules), `brush-rule` (separators and the headline underline) and `paper-fibre` (a 256 px tile). Every `<img>` has `width`/`height`, empty `alt` and is decorative; real text stays in HTML.
- Project modules: `.scroll-module` articles in a wrapping `.module-grid` (3 across on desktop, 2 + 1 on tablets, 1 on phones; the single-column rules use a container query). To add a project, add another `.scroll-module` with the same inner structure; nothing depends on slot positions. Modules are informational (no links, default cursor). Each one is focusable (`tabindex="0"`, labelled by its heading) so keyboard users get the same effect as mouse users. When a project gets a verified public address, add a real link inside its module and remove the article's `tabindex` so focus does not land twice.
- Paper-unrolling interaction: by default the right edge of each sheet is still rolled around a slim paper roll. On hover (fine pointers only) or keyboard focus the roll travels outward while the sheet unrolls behind it, a small bamboo sprig appears and the paper lifts 3 px with a softer shadow (0.45 s, `cubic-bezier(.22,.61,.36,1)`). Only decorative layers move (`.scroll-paper`, `.scroll-roll`, `.scroll-ink`, driven by one `--open` custom property); the text never moves. Touch screens show the readable rolled state; with `prefers-reduced-motion: reduce` nothing unrolls or lifts and the focus outline remains.
- Lumis: Lubaumi in the hero, Lucece seated on Go World's top edge, Lugigi on the painted rock and Lunana beside the shore. They use normal blending and must rest on an edge (paws on the line), never overlap text; the space above a module that hosts a Lumi is reserved in CSS.
- The Journal appears once on the homepage as an unboxed editorial entry after the approach section, plus the navigation and footer links.
- Check changes at 320, 390, 768 and 1440 px wide and at 200% browser zoom, using the local preview above; hover and Tab through the three modules, and repeat with reduced motion enabled.

## Before releasing
- The Impressum and Datenschutz pages are unfinished drafts. Do not publish them, or any change containing them, until the placeholders are filled in and the content has been legally reviewed and approved.
- Releasing changes requires separate approval. Do not change the `CNAME`, Pages settings or DNS as part of normal content updates.

## Deploy to GitHub Pages (branch deployment)
1. Create **a separate public** repository on GitHub, for example `curigrove-site`. (With GitHub Free, Pages requires a public repository.) Never include credentials or personal data.
2. Ensure `index.html` is in the repository root and the site files are on `main`.
3. Repository **Settings → Pages**: choose `Deploy from a branch`, `main`, `/ (root)`, then Save.
4. Root-relative paths assume the custom domain; the temporary `https://USERNAME.github.io/curigrove-site/` address will not load styles correctly.
5. GitHub **profile Settings → Pages → Add a domain**: verify `curigrove.com` by adding the TXT record GitHub gives you in Porkbun DNS. Keep that TXT record afterward.
6. In the **repository** Settings → Pages → Custom domain, enter `www.curigrove.com` and Save. Github may create a `CNAME` file automatically. Do this before pointing DNS to GitHub.
7. In Porkbun Domain Management → DNS, follow their official **Quick DNS Config → Github** guide, specifying host `www` and `USERNAME.github.io` as the target. This sets up the GitHub Pages DNS records, including the appropriate apex IPs.
8. Verify that `www` is a CNAME directly to `USERNAME.github.io`, not `curigrove.com` and not a path ending with `/curigrove-site`. Apex `@` should point to the current GitHub Pages A records, or be configured by Porkbun’s Quick DNS workflow. Remove incompatible default parking A/CNAME records but do not remove the GitHub verification TXT record.
9. Back in the repository Settings → Pages, confirm DNS is valid and check **Enforce HTTPS** when available. DNS / certificates can take up to 24 hours.

**Important:** The domain stays registered at Porkbun; it is not transferred to GitHub. Never set a wildcard `*` DNS record. No separate Porkbun hosting plan is necessary.

### Official references
- GitHub Pages: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
- GitHub domain verification: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages
- Porkbun DNS walkthrough: https://kb.porkbun.com/article/64-how-to-connect-your-domain-to-github-pages

## How to update the site
- Change wording in `index.html`, `journal/index.html` and the legal pages directly. The supplied first journal entry is *draft starter copy*; revise it to reflect your own voice before publishing.
- Project modules are informational for now, deliberately not links to unpublished / unknown apps (see the design notes for adding a link later).
- To publish additional journal posts without a framework, create files such as `journal/my-new-post.html` and add links in `journal/index.html`. If the journal grows, consider moving to Astro or Eleventy later, but do not add complexity before it is useful.
- Do not include private family details, names, credentials, API keys, or user records in this public repository.
