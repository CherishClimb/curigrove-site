# Curigrove — first website

A lightweight, responsive, accessible studio website. No dependencies, build tools, paid hosting, trackers, or external fonts required.

## Contents
All site files live in the repository root and are referenced with root-relative paths (for example `/styles.css`), which suits the `www.curigrove.com` custom domain.
- `index.html` — homepage: hero, three primary project modules (Music Tree, Go World, Molumiya), studio approach, a short "From the Journal" entry. The Music Tree module links to the app at `https://music.curigrove.com/` and contains its small inline-SVG tree
- `journal/index.html` — the Journal
- `impressum/index.html`, `datenschutz/index.html` — legal pages (text finalized 7 December 2026; for release gates see below)
- `index (1).html` — compatibility page that redirects the old `/index%20(1).html` address to `/` without JavaScript
- `styles.css` — design and responsive layout
- `site.js` — current copyright year
- `logo.svg`, `favicon.svg` — vector identity
- `hero-grove.svg` — original vector illustration (kept unchanged; not shown on the current homepage)
- `images/lumis/` — website-owned transparent derivatives of the original Lumi character sheets (see below; the original sheets themselves are not part of the site and stay unchanged)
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
- Scenery in `images/ink-wash/` is original artwork painted procedurally for this site (seeded brush, wash and texture code rendered in Chrome canvas and exported as WebP with alpha): `hero-landscape` (layered mountains, mist, pine), `plum-branch`, `bamboo-sprig` (revealed when a module unrolls), `rock-low` (Lugigi's ink-painted rock), `botanical-front` / `botanical-back` (low grasses and small lavender flowers in front of and behind a Lumi), `contact-wash` (a soft painted contact shadow reused under each Lumi), `grove-shore` (distant hills and water lines below the modules), `brush-rule` (separators and the headline underline) and `paper-fibre` (a 256 px tile). Every `<img>` has `width`/`height`, empty `alt` and is decorative; real text stays in HTML.
- Project modules: `.scroll-module` elements in a wrapping `.module-grid` (3 across on desktop, 2 + 1 on tablets, 1 on phones; the single-column rules use a container query). To add a project, add another `.scroll-module` with the same inner structure; nothing depends on slot positions. Go World and Molumiya are informational `<article>`s (no links, default cursor), each focusable (`tabindex="0"`, labelled by its heading) so keyboard users get the same effect as mouse users.
- Music Tree is the one linked module: the `.scroll-module` element itself is a native `<a class="scroll-module module-link" href="https://music.curigrove.com/">` (same tab, no `tabindex`, no role, nothing interactive nested inside), so the whole sheet is one click / tap target and one keyboard stop. Its accessible name is its heading ("Music Tree", via `aria-labelledby`) and its description is the module text (`aria-describedby`); title, status and description are unchanged. A visible "Open Music Tree →" cue sits inside the same link. `https://music.curigrove.com/` is the permanent address chosen by the PO; do not swap in the older `cherishclimb.github.io/music-tree/` address. To link another project later, follow the same pattern only once its public address has been verified.
- The Music Tree tree (`.mt-tree`, inline SVG in `index.html`: about 7.3 KB of markup, 1.8 KB gzipped, no extra request): an original, simplified ink-wash drawing after the app's own tree (flared trunk, two main boughs, almond leaves in the app's blue / turquoise / lavender / pink, one small note), painted with two local SVG filters (`#mt-wash`, `#mt-brush`) for watercolour edges. It stands in a reserved row above the module's foot rule (88 × 97 px; 76 px wide in one-column layouts), is `aria-hidden` and ignores the pointer. On hover (fine pointers) or keyboard focus it grows from its roots (scale 0.9 → 1, crown 0.95 → 1) and unfolds four more leaves over 0.55 s with the same no-overshoot easing as the scroll; it uses its own `--grow` property, independent of the scroll's `--open`, and never moves the text. Touch screens show the complete resting tree and navigate on the first tap; with `prefers-reduced-motion: reduce` the tree stays at rest. Its reserved row makes the module row about 47 px taller on desktop than before (all modules stay equal height).
- Paper-unrolling interaction: by default the right edge of each sheet is still rolled around a slim paper roll. On hover (fine pointers only) or keyboard focus the roll travels outward while the sheet unrolls behind it, a small bamboo sprig appears and the paper lifts 3 px with a softer shadow (0.45 s, `cubic-bezier(.22,.61,.36,1)`). Only decorative layers move (`.scroll-paper`, `.scroll-roll`, `.scroll-ink`, driven by one `--open` custom property); the text never moves. Touch screens show the readable rolled state; with `prefers-reduced-motion: reduce` nothing unrolls or lifts and the focus outline remains.
- Lumis: each Lumi is a transparent WebP cut out of its original character sheet for the website only: the figure keeps its original drawing, colours and watercolour edges, while the sheet's paper, labels, reaction marks, drops, ground washes and incidental scenery (for example Lunana's moon, wisteria, flowers and rock) were removed. Pale fur inside the outline stays fully opaque; soft hair strands and edges keep a colour-distance matte with the paper colour removed, so no pale halo shows over darker scenery. A very gentle, shared colour grade (about 5% less saturation, 10% for Lugigi's blue, and a slightly warmer white) is the only colour change. No pose, expression or anatomy was redrawn or mirrored. To re-make a derivative, start again from the original sheet, never from the WebP.
- Each Lumi lives in a small `.perch` scene: the Lumi, a painted contact wash and its own planting share one grid cell anchored to the bottom edge, with offsets in percentages of the perch width, so the scene scales as one piece. Lubaumi lies on a tuft of grass beneath the plum bough in the hero; Lucece sits on Go World's top edge (`.perch-scroll`); Lugigi stands on the rock between the modules and the water; Lunana sits among low grasses on the shore. All perch layers ignore the pointer, never cover text, and the space above a module that hosts a Lumi is reserved in CSS. Adding modules does not add or move Lumis.
- The Journal appears once on the homepage as an unboxed editorial entry after the approach section, plus the navigation and footer links.
- Check changes at 320, 390, 768 and 1440 px wide and at 200% browser zoom, using the local preview above; hover and Tab through the three modules (Music Tree should be one stop and open the app with Enter), and repeat with reduced motion enabled.

## Before releasing
- The legal-page text is final as of 7 December 2026. Contact is by e-mail only (`contact@curigrove.com`); the site has no contact form. Finalized text does not mean the release gates have passed: the open contact-route question and the remaining points are in `docs/legal/FINAL-RELEASE-CHECK.md`.
- The owner has already authorized publishing this site, separately from Music Tree, once its concrete gates pass and the final changes are verified. No further publication confirmation is needed then. Until then, do not publish.
- Curigrove is intentionally unpublished; its current HTTP 404 is expected and is not a release blocker. Verify live URLs, HTTPS, legal links and actual hosting/device behavior immediately after the first deployment, not as a prerequisite to it.
- The authorization covers only the reviewed release, not unrelated changes. Do not change the `CNAME`, Pages settings or DNS as part of normal content updates.
- The Music Tree link points to a separate, already public app; checking that it loads is not a release of this site. The app itself, its hosting and DNS are managed in its own project and are not changed from here.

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
- Only Music Tree links out (to `https://music.curigrove.com/`); the other modules stay informational until their public addresses are verified (see the design notes).
- To publish additional journal posts without a framework, create files such as `journal/my-new-post.html` and add links in `journal/index.html`. If the journal grows, consider moving to Astro or Eleventy later, but do not add complexity before it is useful.
- Do not include private family details, names, credentials, API keys, or user records in this public repository.
