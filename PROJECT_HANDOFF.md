# Costera Suite website — project handoff

## Démarrer opens selected pack in Facturation (1 November 2026, latest)

The six pricing card buttons now open `https://costerasuite.com/clients/?subscription&costera_plan=<slug>` for the exact monthly or annual pack. Perfex sends signed-out visitors to login and retains the original URL for the login return. The billing view validates the slug, selects its monthly/annual group and marks the card; its action remains the explicit step that starts a trial or changes subscription. This supersedes the signup-button URLs documented below. The live marketing `index.html` SHA-256 is `d7e73b244ac7ea866a364b7771433dc31f79b7ae26cba2c745bde82f48077db2`; main JS is `b17e4cc86124d80a899cca16907be4b5f1c0f907b8f94a73ebc16b757f09648c`. The full home backup is `/root/costera-backups/2026-11-01-selected-pack-home/home-before.tar.gz`. Live Chrome verified six URLs/prices, desktop/mobile layout, generic trial navigation and signed-out login redirect. Authenticated selection and purchase remain untested. Perfex file changes and backup are documented in `C:\Users\EDITO\Downloads\costera suite\recovered-live\selected-pack-flow\HANDOFF.md`.

## Pricing to Perfex SaaS packs deployed (1 November 2026)

The user chose the existing Perfex SaaS monthly offers as the source of truth. The `/home/pricing` page now shows 490/890/1489 MAD monthly, 4900/8900/14890 MAD annually (two months free), 3 users per offer, and a 7-day trial. Feature lists reflect the enabled core capabilities and modules. Each Démarrer button links to `/authentication/register?ps_plan=<verified-package-slug>` for the selected plan and billing period. General trial CTAs lead to `/home/pricing#offres` to let visitors select a pack. Live desktop/mobile checks passed all six links, prices and user labels, with no horizontal overflow. Final `index.html` SHA-256: `fb1e15a6b459a097078ba42791e325fb24c6bf17a89950473205a3fffb871fd4`; new JS asset: `6628158adb4f6bb5189a37f2aa7a7f04947a52f080c14c9e6807c63a69646a87`. The prior live RAS simulator chunk was preserved. Full home backups: `/root/costera-backups/2026-11-01-pricing-plan-links/` and `2026-11-01-pricing-plan-links-v2/`.

Perfex changes are outside this React repository: three annual packages added in the live SaaS database; successful trial selection now opens `/clients/?subscription`; the annual Business card is highlighted. See the local handoff at `C:\Users\EDITO\Downloads\costera suite\recovered-live\plan-link-integration\HANDOFF.md`. No test purchase or real signup was performed, so the complete customer journey remains unverified.

## RAS V2.5 deployed and verified (19 October 2026)

This supersedes the pending-access/deployment notes below. The user supplied
working SSH access. The complete live `home` directory was backed up and the
archive listing checked before installing three new hashed assets, then
atomically replacing `index.html`. Existing assets were retained. Backup:
`/root/costera-home-pre-ras-v25-20261019T211854Z.tar.gz`, SHA-256
`698e8d07c5cf45b0a3b46e0b0de86d7c1fa8457a9a01fea302ac1c309bbe62bc`.

Deployed files: `index-gG6TZqOY.js`, `RasSimulatorPage-Y2iKsTea.js`,
`RasSimulatorPage-C0c-G0xr.css`, and `index.html`. Uploaded asset hashes matched
local bytes. The public HTML SHA-256 matches the local build:
`36fc388b81a66190d75e7c132d96f67b36239982a382e23fabdff4b3c24934a4`.
The old/new main JS are identical after normalizing simulator chunk filenames.
The shared CSS and PDF library were already identical and were not overwritten.

Public HTTP checks returned 200 for the home, tools hub, simulator, pricing,
login and all five required build assets. A live Brave session rendered V2.5,
showed no uncertainty answer, calculated the reference net 100,000 DH
(5,000 DH IS and 15,000 DH TVA retained), and displayed the successful PDF
download message. No browser console error was captured. This verifies the
download handler; the downloaded PDF was not separately inspected. The supplied
Node PDF test had passed with 2 pages. Mobile visual QA and full route-remount
audit remain pending. No CRM, database or server configuration was changed.

A `costera-project` skill was created with verified project references and
installed at `C:\Users\EDITO\.codex\skills\costera-project`. Its ignored local
`private/credentials.dpapi` holds the user-provided access under Windows
CurrentUser encryption. The credential loader was exercised successfully without
displaying values. Matching source is in the workspace's `costera-skills-reference`
checkout. No credential, encrypted bundle or private inventory belongs in GitHub.
Website source commit `daf9c41` was pushed to GitHub main. The Costera skill
was also published to `ezzakiayman/codex-skills` main (initial commit `1fecb12`)
and its installed reference is synchronized. The private DPAPI bundle remains
local and excluded from GitHub.

## RAS V2.5 integration prepared locally (19 October 2026)

Access follow-up: found the private access inventory in the older Costera
project's `.private/` directory. It records the hosting/panel address and
username, but explicitly states that SSH and panel passwords/keys are not
stored in that file. Do not copy that inventory into this repository. Opened
the recorded aaPanel endpoint in Brave; it displays Login with no active
hosting session. The username is entered, the password field is empty, and
the tab is marked for handoff. User was asked to sign in there. Windows SSH
configuration points to a different VPS, and the inspected Windows/Ubuntu SSH
directories contain no private key. No authentication reset or login guessing
was attempted. Deployment remains pending authenticated hosting access.

Additional browser check passed: a fresh private-enterprise journey (500m DH
CA band, invoice 2026-10-19, payment 2026-10-30, personnel transport, attestation
explicitly yes, 250,000 DH HT, TVA 10%) returns net 256,250 DH, TVA retained
18,750 DH, zero IS. Both attestation choices initially have aria-pressed false.
The viewport override was reset after a 375px check; mobile visual QA remains
inconclusive and is not recorded as passed.

The user requested updating the **production** simulator using the supplied
`Costera_Dossier_Complet_Integration_Simulateur_RAS_V2_5_FINAL` package and
explicitly authorized proceeding. Production target confirmed by browser:
`https://costerasuite.com/home/resources/tools/simulateur-ras`.

This checkout was cloned from GitHub `main` at `dc76629`. The older Desktop
`costera-landing` copy lacks the simulator and must not be used to replace the
current production site. Production still displayed the old uncertainty option
when inspected. No server upload, production edit, GitHub push or deployment
has been performed for V2.5 in this session.

Local changes copy the supplied modular V2.5 files into
`src/ras-simulator/source/` and regenerate the scoped CSS and React controller.
The supplied amount script binds on initial script execution; React now imports
the generated `amount-controller.js`, which exposes an explicit `bind(input)`
called after mount. The generator disconnects its MutationObserver and aborts
the delegated container click handler on unmount. The obsolete reminder timer
cleanup was removed because V2.5 no longer defines that timer. Shared navigation,
footer, simulator route, and lazy same-origin PDF library loading are retained.
The source fiscal rules are copied from the supplied package, without additional
fiscal changes or independent legal validation.

Checks completed:

- Supplied package tests: 43 scenarios, 93 services, 11 amount cases, 13 reference
  cases passed; PDF test generated 2 pages.
- `node src/ras-simulator/generate.mjs` and `npm run build:home` passed.
- Production-build browser preview at port 4174 with `--base /home/`: simulator
  mounts, uncertainty option absent, sample returns net 100,000 DH with 5,000 DH
  IS and 15,000 DH TVA retained.
- Clicking PDF displayed the application's successful-download status. The
  browser automation download-event wait timed out; no downloaded PDF file was
  inspected in this session. The supplied Node PDF-generation test passed.
- Transport du personnel hides IS qualification; 250,000 DH HT, TVA 10%, bank
  client and attestation yes returns 256,250 DH net, 18,750 DH TVA retention,
  zero IS. Direct calculation, previous/next, and amount grouping were exercised.
- Desktop screenshot inspected; mobile layout, complete fresh-input private
  enterprise journey, and a full route-remount audit remain to be checked.

Pending: obtain a usable hosting/SSH deployment session or the path to an
existing credential bundle from the user. Authorization is already received;
do not request publication approval again. Back up the live website before
deployment, verify existing production build/environment compatibility, copy
hashed assets before replacing HTML, and verify the live route and PDF after
upload. Do not replace CRM files or server configuration.

No installed Costera project skill was found. The GitHub `codex-skills` main
branch was also inspected via a separate workspace clone and contains Escolia,
Skillgate and Zakoura project skills, with no matching Costera skill. Unrelated
skills remain unchanged. This handoff is saved locally only.

Package date: 2026-10-02. This handoff covers the React/Vite website in `Site Web/costera-landing`. It is separate from the Perfex CRM application and the older PHP handoff package.

## What is included

The ZIP contains the editable website source, all media used by the site, its lockfile, archived static pages, browser-check scripts, preview images, deployment configuration, and a ready-made production build in `dist/`. This guide is also inside the ZIP. `node_modules`, Git history, browser profiles, temporary test results, deployment archives, environment secrets, and server credentials are intentionally excluded.

## Pages

| Route | Page |
| --- | --- |
| `/` | Gestion Commerciale landing page |
| `/pricing` | Pricing in MAD |
| `/costera-suite` | Costera Suite platform and solutions overview |
| `/platform`, `/solutions` | Redirect to `/costera-suite` |
| `/solutions/growth-cloud` | Growth Cloud |
| `/solutions/sales-cloud` | Sales Cloud |
| `/solutions/revenue-performance` | Revenue Performance Cloud |
| `/costera-intelligence` | Costera Intelligence |
| `/industries` | Industry solutions |
| `/resources` | Resources and searchable articles |
| `/resources/:slug` | Resource article |
| `/contact` | Contact and trial inquiries |
| `/request-demo` | Personalized demo request form |

The shared navigation and footer are in `src/App.jsx`. The login link opens `https://costerasuite.com/login`. Trial buttons lead to the contact page; demo buttons lead to the demo request page, sometimes with a preselected solution.

## Main files

| Path | Purpose |
| --- | --- |
| `src/App.jsx` | Routes, shared header/footer, home page, pricing page |
| `src/RequestDemoPage.jsx` and `src/request-demo.css` | Demo request page and styling |
| `src/*ReferencePage.jsx` and matching CSS | Product, industry, resources, and contact pages |
| `src/SuitePages.jsx`, `src/CosteraSuitePage.jsx` | Suite content and article pages |
| `src/assetPath.js` | Resolves asset URLs for root or `/home/` deployment |
| `public/assets/` | Website images, logos, icons, and fonts |
| `assets/` | Additional local media retained with the project |
| `styles.css`, `pricing.css`, `src/*.css` | Site styling |
| `checks/` | Browser audit scripts and fixture page |
| `legacy/` | Archived static site files |
| `deploy/nginx-spa.conf` | Nginx SPA fallback for `/home/` |
| `dist/` | Production build ready for `/home/` |
| `previews/` | Desktop and mobile review screenshots |

## Run locally

Install Node.js and npm, extract the ZIP, and run from the `costera-landing` folder:

```powershell
npm ci
npm run dev
```

Open the URL printed by Vite, usually `http://127.0.0.1:5173/`. `npm ci` uses the included `package-lock.json` to restore dependencies.

## Build and deploy

The current live website is mounted at `https://costerasuite.com/home/`. To rebuild for that path:

```powershell
npm run build:home
```

This creates `dist/`. Deploy the **contents** of `dist/` to the site's `/home/` document directory. Preserve a backup of the existing deployment, copy assets before replacing `index.html`, and ensure the web server serves `/home/index.html` for client-side routes. The included `deploy/nginx-spa.conf` shows the Nginx rule. The included `public/.htaccess` is for a root-mounted Apache build; it is not the `/home/` Nginx configuration.

For a site mounted at the domain root, use `npm run build` and configure a root SPA fallback instead. The ZIP's `dist/` was built for `/home/`, so rebuild it if the mount path changes.

## Forms and integrations

The contact and demo forms use the optional `VITE_CONTACT_ENDPOINT`. The newsletter form uses the optional `VITE_NEWSLETTER_ENDPOINT`. Copy `.env.example` to `.env` and set endpoint URLs before building if direct submission is needed. Never put passwords or API secrets in `VITE_` variables; Vite embeds these values in browser code.

Without a configured endpoint, each form opens a prepared email in the visitor's mail application. The visitor must send that email. A production endpoint must accept the documented POST JSON, allow the website origin, and return success only after the message or subscription is stored or delivered. Test a complete submission before relying on it.

## Validation and version

The latest `npm run build:home` completed successfully before this package was created. `checks/pricing-preview.ps1` audits routes, responsive layout, assets, navigation, and pricing controls; `checks/intelligence-preview.ps1` checks reference pages. Run the relevant checks after changing page layout or links.

The packaged source corresponds to local Git commit `80e43e3ed853049ce5945debc441187692f01908` (`Add demo request page and production home deployment updates`). At packaging time, that commit had **not** been pushed to `https://github.com/ezzakiayman/costera-suite-website` because GitHub authentication was unavailable in this session. The ZIP is an independent copy of the complete website and does not require GitHub access.

## GitHub publication update (11 October 2026)

The Desktop source package was used to update the public GitHub `main` branch.
Before publication, GitHub was at `863c3c4` and lacked `/request-demo`.
The Desktop `dist/` HTML, main JS, and main CSS matched the deployed files at
`/www/wwwroot/costerasuite.com/home` by SHA-256. Other live assets were not
hash-checked. No production deployment was performed during the GitHub update.

The published source changes five stylesheet URLs for the Manrope fonts and
executive image to use `public/assets/` through Vite's `/home/` base path.
This lets a clean GitHub checkout build without unresolved asset warnings;
its generated asset filenames differed from the then-deployed build until
the deployment recorded below.
`npm run build:home` passed. Desktop and mobile browser checks passed for
`/costera-intelligence` and `/request-demo` (images, links, and overflow).
The older pricing audit failed on a stale DOM selector and needs updating.

The eight home feature-card descriptions were changed to plain text on
11 October 2026. Previously hidden `<br />` elements joined words when CSS
set `display:none`; normal spaces now let the text wrap naturally. The
`/home/` build passed, and desktop/mobile browser checks found all eight
cards and images with no horizontal overflow. The source was subsequently
deployed as recorded below.

## Live deployment (11 October 2026)

The feature-card spacing build from source commit `c73b261` was deployed to
`/www/wwwroot/costerasuite.com/home`. A full pre-deployment backup is stored
on the VPS at `/root/costera-home-pre-c73b261-20261011.tar.gz`. The build was
staged and checksum-verified, then assets were copied before `index.html`.
No Perfex CRM files or server configuration were changed.

The deployed `index.html`, `index-BDxjhT5j.js`, and `index-DtcGx2zX.css`
SHA-256 hashes matched the local production build. From the VPS, public HTTP
checks returned 200 for `/home/`, `/home/pricing`, `/home/request-demo`, the
new JS/CSS assets, and the separate `/login` page. The new JS contains the
corrected phrase `informations de vos`. Full browser checks of the live domain
were not run; the matching local build passed desktop/mobile card checks.

## Resource article rewrite and deployment (11 October 2026)

The three existing `/resources/:slug` articles were rewritten in French in
`src/SuitePages.jsx`, preserving their slugs, images, categories, and the
Resources page layout. Each now has seven practical sections. The guide covers
a progressive commercial rollout; the facturation case is explicitly
illustrative and distinguishes possible automation from confirmed setup; the
comparison provides balanced selection criteria for a Moroccan business.
No invented client results, specific regulatory compliance claim, or
unverified competitor comparison was added.

`npm run build:home` passed. Local desktop/mobile browser checks passed for
the Resources hub and all three article URLs, including images, links, and
horizontal overflow. Source commit `a6ba494` was pushed to GitHub `main`.
The matching build was deployed to `/www/wwwroot/costerasuite.com/home` after
a full backup at `/root/costera-home-pre-articles-20261011.tar.gz`. The
uploaded archive, live `index.html`, and live `index-BBlAAODM.js` passed
SHA-256 checks against their staging copies. Public HTTP checks returned 200
for `/home/`, `/home/resources`, all three article routes, and the new JS.
These HTTP checks do not replace a full live-browser audit. The article
template still uses a generic CTA and generic per-route title; deeper
article-specific SEO and conversion changes were outside this content-only
request.

## Resource library expansion (11 October 2026)

The Resources library now has 15 articles: three each in Guides pratiques,
Cas d’usage, Comparatifs, Automatisation, and Facturation. Twelve new French
articles are in `src/additionalResourceArticles.js`; the three existing
articles, their slugs, and the shared article layout remain unchanged.
`ResourcesReferencePage.jsx` now filters by each article's own type, so
Automatisation and Facturation no longer reuse the same case-study result.
The unfiltered heading is "Tous les articles" to reflect the full list.

`npm run build:home` passed. Data checks found exactly three articles per
requested rubrique, unique new slugs, and five sections per new article.
Local Chrome rendered 15 cards and a new article's full body. Source commit
`2957d35` was pushed to GitHub `main` and its build deployed under
`/www/wwwroot/costerasuite.com/home`. A full pre-deployment backup is at
`/root/costera-home-pre-15articles-20261011.tar.gz`. Uploaded archive and
staged/live HTML and JS hashes matched. Public HTTPS checks returned 200 for
the Resources page, all 15 article URLs, and `index-Cw0p_Etz.js`; live Chrome
rendered all 15 cards. Full interactive filter and mobile browser audits of
the live domain remain unrun. No Perfex CRM files were changed.

## Distinct resource imagery (11 October 2026)

Each of the 15 resource articles now uses a different image file and a
different SHA-256 image hash. Twelve assignments in
`src/additionalResourceArticles.js` use existing relevant project assets or
three new 1672x941 invoice-focused images in `public/assets/`:
`article-preparer-facture.png`, `article-suivi-impayes.png`, and
`article-avoirs-corrections.png`. The three new assets were made with the
built-in image generation tool using prompts for invoice preparation,
overdue-payment review, and collaborative invoice correction. Original
resource imagery, text, slugs, layout, and category filters remain unchanged.

`npm run build:home` passed. Asset checks found 15 existing files with
distinct hashes; the Resources page was visually inspected locally on desktop.
Source commit `4c1be7a` was pushed to GitHub `main`. The matching build was
deployed to `/www/wwwroot/costerasuite.com/home` after backing up the prior
site to `/root/costera-home-pre-unique-images-20261011.tar.gz`. The upload,
staged/live HTML, and staged/live `index-BkcfJqdN.js` passed SHA-256 checks.
Public HTTPS checks returned 200 for the Resources page, new finance images,
and related article routes; live Chrome rendered 15 cards with 15 distinct
image URLs. Full live mobile and image-decoding audits remain unrun.

## Resource image optimization (11 October 2026)

All 15 article source PNGs remain untouched in `public/assets/`, while the
Resources page now uses 30 generated WebP variants in
`public/assets/resources/`: 720px-wide card images (quality 74) and
1600px-wide article images (quality 78), encoded with FFmpeg/libwebp. The
Resources hero also uses the optimized WebP for the contact-migration article.
The original 15 PNGs total 24.2 MiB; all card variants together are about
0.31 MiB and all article variants together are about 0.93 MiB. Cards retain
lazy loading and now request asynchronous decoding. Layout, slugs, and article
text did not change.

`npm run build:home` passed; all 30 paths resolved, and local Chrome rendered
15 distinct card images plus the optimized hero/article image. Source commit
`ba8d8b8` was pushed to GitHub `main`. The matching build was deployed to
`/www/wwwroot/costerasuite.com/home` after a full backup at
`/root/costera-home-pre-webp-20261011.tar.gz`. Uploaded archive and staged/live
HTML/JS hashes matched. Public HTTPS returned 200 with `image/webp`; a checked
invoice card was 27,142 bytes and its article image 77,680 bytes. Live Chrome
rendered all 15 unique WebP card URLs and a WebP article image. The live image
response had Last-Modified and ETag headers but no explicit Cache-Control;
server cache-header tuning and full mobile/image-decoding audits remain open.

## Favicon correction (11 October 2026)

The previous `public/assets/costera_favicon.ico` depicted a rounded purple
square with extra text, unlike the site logo. The official C mark was cropped
from the transparent `public/assets/costera-logo-official.png` and exported
with transparent padding as `public/assets/costera-favicon-v2.png` (256x256);
the ICO fallback was replaced with the same mark. The page now references
the new PNG filename in `index.html` to avoid reusing the old cached icon URL.
The source logo and other site imagery were not changed.

The mark was inspected at 16px and 32px, and the ICO retained transparency.
`npm run build:home` passed. Source commit `74d5f89` was pushed to GitHub
`main`. A full pre-deployment backup is at
`/root/costera-home-pre-favicon-20261011.tar.gz`. Only the two favicon files
and `index.html` were installed under `/www/wwwroot/costerasuite.com/home`;
uploaded archive and staged/live file hashes matched. Public HTTPS returned
200 for both icons with the expected content types, and live HTML/Chrome
included the new favicon link. No Perfex CRM files were changed.

## Perfex admin access check (11 October 2026)

Public HTTPS checks confirmed `/admin` redirects to
`https://costerasuite.com/admin/authentication`, which serves the Perfex
administrator email/password form and links to
`/admin/authentication/forgot_password`. The website navigation's `/login`
destination is a separate customer-facing page. No admin credentials were
tested, no account session was opened, and no CRM/server settings changed.

## Perfex public FAQ (11 October 2026)

The Perfex knowledge base is separate from the React website in this repository.
One public category, `Accès, inscription et essai gratuit`, and the ten French
questions and answers supplied by the user were published in Perfex's native
knowledge-base tables. The category is at
`https://costerasuite.com/knowledge-base/category/acces-inscription-essai-gratuit`.
The tables had no category or article records before insertion. The public
category listed ten article links, all ten article pages returned HTTP 200,
and a search for `Trial` found the relevant article. No CRM PHP template,
React source, or website asset was changed for this publication.

## Pricing registration buttons (12 October 2026)

The Essential, Business, and Performance card actions on `/pricing` now all
read `Démarrer` and link directly to
`https://costerasuite.com/authentication/register`. The rest of the pricing
page and shared navigation retain their previous actions. `npm run build:home`
passed; the focused desktop/mobile pricing browser audit passed 15 checks.
The full-site browser audit still stops in its unrelated resources input test.
The live `/home/pricing` page serves the new `index-BK89ZfCh.js` bundle; public
checks found three corrected labels, no old misspelling, and HTTP 200 for the
registration form. Only the built JS and `index.html` were deployed. The
previous live HTML and JS are backed up at
`/root/costera-home-pre-demarrer-20261012.tar.gz`.

## Notes for a new maintainer

- Keep the public logo and product images in `public/assets/`; references in React use `src/assetPath.js` so `/home/` URLs resolve correctly.
- Do not upload the `previews/`, `legacy/`, source files, or this guide to the public document directory when deploying. Upload only `dist/` contents.
- Keep hosting, SSH, aaPanel, CRM, and API credentials in a password manager. None are included in this package.

## Free tools and RAS simulator (14 October 2026)

The public React site now has `Ressources > Outils gratuits` at
`/home/resources/tools`, with a card linking to
`/home/resources/tools/simulateur-ras`. Both routes use the existing shared
header and footer. The simulator is adapted from the separate static package
under `Desktop/zakoura lms/module 2/Costera_Dossier_Complet_Integration_Simulateur_RAS (1)`;
its copied source is in `src/ras-simulator/source/`. Run
`node src/ras-simulator/generate.mjs` after changing the copied CSS or
controller source. The generator scopes CSS to the simulator and adapts the
standalone DOM handlers to its React mount. `src/RasSimulatorPage.jsx` loads
pdf-lib as a same-origin script on the first PDF request, because importing
the UMD bundle directly did not expose `window.PDFLib` in the production build.

The user stated that a Moroccan tax professional approved the package's
2026-2028 rules for publication. This is user-provided approval, not an
independent legal review. The supplied 11 amount and 13 reference calculation
tests passed. `npm run build:home` passed. A production-mode local browser
verified the sample calculation (100,000 DH HT, 20,000 DH TVA, 5,000 DH IS
retained, 15,000 DH TVA retained, 100,000 DH net), PDF generation, and a
375px mobile viewport without horizontal overflow. Public HTTPS returned 200
for both routes, and a live browser verified the same sample and successful
PDF generation. The deployed `index.html` SHA-256 is
`265543d3004a077287875b15c9fa0c5c5354b6e6b80ed2914dad6369a0ea6b3e`.
The pre-integration and pre-PDF-fix deployment backups are at
`/root/costera-home-pre-ras-20261014.tar.gz` and
`/root/costera-home-pre-pdf-fix-20261014.tar.gz`. Only the new hashed build
assets and `index.html` were installed in `/www/wwwroot/costerasuite.com/home`;
Perfex templates were not changed for this feature.

## CRM client cleanup (14 October 2026)

At the user's explicit direction, the main Perfex database was backed up and
then older customer records were removed in one checked transaction. The cutoff
was `2026-10-14 00:00:00` in the application's `Africa/Casablanca` timezone.
Active SaaS tenant client ID 1 was explicitly preserved as an exception, along
with client IDs 6073, 6074, and 6075 created on 14 October. Both SaaS company
records, including today's active tenant, remain active.

The transaction deleted 6,071 old clients, 6,070 contacts, 48,560 contact
permissions, 6,070 contact user-metadata rows, 2 paid invoices and 2 payment
records, 4 estimates, 1 expense, 1 contract, and their audited item/tax,
activity, file-index, related-item, and customer-group rows. Independent
post-checks found exactly the four protected clients, four contacts, seven
invoices belonging to the preserved tenant, and both active SaaS companies.
The SQL backup covers all 455 main-database tables, is root-only (`0600`), and
is stored at `/root/costera-backups/2026-10-14/client-cleanup/main-before.sql`
with SHA-256
`2f494500063d1ba9b666de7598bc5e3cb57c796b179a6ed2c35bfe1843f50e1e`.
The root-only cleanup script and result audit are in the same server directory;
a credential-free local copy of the script is in the workspace's ignored
`private/` directory. The expense file's database index was removed but the
physical upload file was not deleted. Do not restore the full backup into a
running production database without first accounting for newer records.

## Client #1 removal and Perfex access repair (14 October 2026)

The user later authorized permanent removal of client ID 1 and its `ltd`
tenant, superseding the exception above. A fresh root-only full database dump
and tenant upload archive were validated before execution. The guarded cleanup
removed the client, contact, seven invoices and linked records, SaaS company
ID 1, 187 `ltd_` tables, and the `ltd` uploads. Independent checks found only
today's client IDs 6073, 6074, and 6075, with the active `coin` tenant on
client 6074 and its 126 tables. The backup and audit are under
`/root/costera-backups/2026-10-14/client-1-delete/`; do not publish them or
restore the full dump over newer production data.

For client 6074, Perfex's `admin/clients/login_as_client` action set the
client session but redirected to `/`, which the public Nginx site routes to
the marketing `/home`. The live `Clients.php` action now redirects to
`site_url('clients')`; `php -l` passed. The active primary contact was verified.
An authenticated browser click still needs user validation.

`coin.costerasuite.com` resolved to the VPS but initially hit aaPanel's default
site and had no matching TLS certificate. A dedicated Nginx host now serves
the existing Perfex app, sends HTTP to HTTPS, and routes the tenant root and
`/home` to `/admin` (avoiding the app's `/home` self-redirect and the public
marketing directory). A Let's Encrypt certificate for the exact hostname is
installed with a deploy hook to reload the aaPanel Nginx instance. Issuance,
renewal dry run, Nginx syntax, certificate hostname, root-to-admin-login
redirect chain, and both tenant login pages passed. Main-site `/home/` still
returns 200. No user password or authenticated tenant sign-in was tested.

## Automatic tenant subdomains (14 October 2026)

Authoritative wildcard DNS already sends arbitrary `*.costerasuite.com` names
to the VPS. The server now has a wildcard HTTP Nginx host for ACME challenges
and an idempotent `/usr/local/sbin/costera-tenant-provision.php` job running
each minute from `/etc/cron.d/costera-tenant-provision`. It reads active Perfex
SaaS tenant slugs, validates each hostname, skips an already configured host,
and otherwise issues a hostname-specific Let's Encrypt certificate, installs
an exact Nginx vhost from `/etc/costera/tenant-vhost.template.conf`, tests the
configuration, and reloads aaPanel Nginx. A shared renewal deploy hook reloads
Nginx after Certbot renews certificates. No DNS API secret is used.

The authoritative DNS lookup and a staging ACME challenge for an unregistered
probe name passed. PHP lint, provisioner dry run and no-op execution for the
existing `coin` tenant, template comparison to the working `coin` vhost,
Nginx syntax, cron's first tick, and main/CRM/coin HTTP checks passed. No test
customer was created in production, so a complete new-tenant signup/login
remains unverified. A new active tenant's HTTPS host may take around a minute
plus certificate issuance to become available. Check
`/var/log/costera-tenant-provision.log` if provisioning fails; rate limits or
DNS/ACME outages can delay it. Credential-free local deployment sources are in
`recovered-live/perfex-tenant-provisioner/` outside this repository.

## Perfex verification and trial UI (1 November 2026)

This is a live Perfex change, separate from the React marketing source. The
`/verification` page now shows one Costera logo, clear confirmation steps, and
the existing resend action. Registration waits until email verification (and
admin approval, when enabled) before sending the welcome email. Verification
and welcome templates for French, English, and Spanish have branded layouts.
SaaS trial notices show an `Acheter` action and plan cards show
`Acheter ce forfait`, retaining the existing package-selection route.

The live page was visually checked, all changed PHP files passed lint, and
six stored mail templates were checked for their logo and action link.
Authenticated email delivery, a fresh verification click and a purchase remain
untested. Backups and exact files are described in
`C:\Users\EDITO\Downloads\costera suite\recovered-live\verification-welcome-trial\HANDOFF.md`.

## French SaaS invoice alert (1 November 2026)

The live Perfex French overdue-invoice message now reads `Votre Facture est en
Attente de Paiement !`; its existing payment link reads `Payer la facture`.
The payment route and billing logic are unchanged. PHP lint passed. The
authenticated Stunart dashboard still needs a visual recheck. Source, backup
and hash are recorded in
`C:\Users\EDITO\Downloads\costera suite\recovered-live\invoice-alert-copy-20261101\HANDOFF.md`.

## Tenant deployment email (1 November 2026)

The live Perfex SaaS customer email sent after a tenant is deployed now matches
the branded verification and welcome emails. It has distinct administrator and
client-portal buttons and fallback URLs, with French, English and Spanish copy.
The existing merge fields and provisioning flow are unchanged. PHP lint and a
post-update database check passed for all three active templates. The original
rows are backed up under `/root/costera-backups/2026-11-01-tenant-deployment-email/`.
No real email was sent, so inbox rendering and delivery remain unverified.
Local implementation and checks:
`C:\Users\EDITO\Downloads\costera suite\recovered-live\tenant-deployment-email\HANDOFF.md`.

## Pricing registration-first flow (1 November 2026)

The six `/home/pricing` pack buttons now open Perfex registration with the
selected monthly or annual package slug. Perfex saves the selected billing URL
in the same browser session, so an existing customer can sign in from the
registration page, while a new customer can complete signup and email
verification before seeing the selected package in Facturation. The public
billing route stays login-protected. The React build, PHP lint, public GETs,
and live browser checks of monthly and annual buttons passed. No signup or
purchase was performed, so the full post-verification selection remains
unverified. Local source, hashes, rollback copies and screenshot:
`C:\Users\EDITO\Downloads\costera suite\recovered-live\pricing-registration-flow\HANDOFF.md`.

## SaaS onboarding UI and trial copy (1 November 2026)

The live Perfex SaaS provisioning splash now presents one branded setup card
and an indeterminate progress bar, hiding technical deployment steps while
retaining status polling and completion reload. Active trial notices show the
package and remaining days without invoice or due-date text; plan-card CTAs
say `Acheter maintenant` in French. English and Spanish copy and day grammar
were updated too. Overdue invoice behavior after a trial is unchanged. Six
PHP files passed lint; JS syntax, a focused status-poll/reload check, and
public logo/login/pricing URLs passed.
No tenant provisioning was triggered for QA, and visual QA of the new splash
remains pending. Local source, hashes and rollback location:
`C:\Users\EDITO\Downloads\costera suite\recovered-live\saas-onboarding-ui\HANDOFF.md`.

## Tenant administrator setup guide (4 November 2026)

The live Perfex tenant admin dashboard now shows a collapsible five-step
setup guide above its widgets, restricted to tenant administrators. Progress
reads tenant logo/address, collaborator, customer and first estimate/invoice
records; links open real Perfex setup screens. French, English and Spanish
copy is included. The tenant email hook uses an uploaded tenant logo when its
file exists, with company-name fallback. No tenant logo file was present on
4 November, so a real delivered email with a logo has not been verified.
PHP lint, render checks and 1440/390 px static previews without overflow passed; authenticated dashboard visual/click QA is
pending. Rollback and hashes: `C:\Users\EDITO\Downloads\costera suite\recovered-live\tenant-admin-onboarding\HANDOFF.md`.

The earlier 1 November tenant client fix removed parent SaaS subscription and
tenant management controls from tenant customer accounts and repaired the
tenant forgot-password layout and broken logo reference. Public reset pages
returned 200; authenticated access and delivered email remain untested.

## Tenant billing guide and UI (4 November 2026)

The live Perfex tenant admin billing bridge now shows a compact version of the
setup guide on subscription/account billing routes. The embedded billing view
has a responsive frame; the parent customer billing detail has a clearer table
and wider totals card. PHP lint, focused render checks, CSS delivery and
desktop/mobile static previews passed. Authenticated tenant billing visual and
click QA remains pending. Source staging, hashes and rollback:
`C:\Users\EDITO\Downloads\costera suite\recovered-live\tenant-billing-guide\HANDOFF.md`.
# Perfex tenant access and billing (4 November 2026)

The live Perfex tenant customer login no longer offers self-registration, and tenant `/authentication/register` redirects to login. The main Costera SaaS signup remains available. After a tenant has a selected package, its billing menu and old subscription bookmarks lead to `admin/billing/my_account?redirect=clients`; tenants without a package can still choose one. The added outer billing card and tinted summary surface were removed. Public route checks passed for Total Energie and Biia; authenticated billing and purchase QA is pending. See `C:\Users\EDITO\Downloads\costera suite\recovered-live\tenant-access-billing-correction\HANDOFF.md`.

# Perfex SaaS invoice offline payment (4 November 2026)

The live parent Costera SaaS invoice page offers bank transfer and cheque with receipt upload and a pending-review message. The payee details come from a user-provided private PDF and are excluded from this repository. The feature is restricted to the logged-in owner of an unpaid SaaS package invoice; submitting proof opens a staff review ticket and does not record payment. PHP lint, eligibility checks and public route checks passed. Authenticated submission QA remains pending. See `C:\Users\EDITO\Downloads\costera suite\recovered-live\invoice-offline-proof-20261104\HANDOFF.md`.

## Offline payment proof correction (4 November 2026)

The earlier support-ticket submission path failed in production. The live Perfex SaaS invoice helper now sends the validated proof as an email attachment to Costera's admin address using the existing Perfex mail settings. The customer sees feedback beside the form and is returned to the invoice rather than a blank frame. Staff must still verify the payment manually; the invoice is not marked paid. PHP lint passed and the deployed helper hash is 807137d2dbebab1f54924a0b7597b02137de02cd1f4d5ec3735ab6639356ed13. There has been no post-switch proof submission, so end-to-end mail delivery and attachment receipt are pending. Private bank details are excluded from this repository. See the local invoice-offline-proof-20261104 handoff for the full sequence.

The invoice proof form also needed a hidden submission field: its JavaScript disables the submit button during upload, which had removed the button name from the POST. The live view now includes the hidden field and passed PHP lint; SHA-256 124106a83ef65a1bd4220741ce2af8db28b17e5c93b463097eb0f2cf93fa1aa6. Final email delivery still awaits one fresh customer submission.

## SaaS invoice payment selector (4 November 2026)

The live parent Perfex SaaS invoice proof form now shows a single required payment-method dropdown instead of separate bank-transfer and cheque radio controls. Selecting a method reveals the matching existing instructions. Staging/live PHP lint passed; view hash ca6808c3f969761cc2834419bb6795f375889f02dc2e71217276cd08d7f14a6d. Authenticated visual and proof-email delivery checks remain pending.

## SaaS invoice proof resend (4 November 2026)

The invoice header action now reads Choisir un mode de paiement. An invoice with a pending proof offers Renvoyer un justificatif; expanding it allows a new validated upload. The admin email identifies the new proof as a replacement. A production submission created one pending marker, confirming Perfex mailer acceptance, but inbox/attachment delivery and the resend path have not been verified end to end. Payment is still recorded manually after verification. PHP lint passed; live view hash 974fb11a71ee4988c4aeb068f066473968dfff314d0c9a19a275bebc15eb64f2 and helper hash 7c74ac8383e4cd60f3a7f5fed8458a812e2e63df85df560ce927da14789aa66e.

## Main Perfex admin Settings drawer (5 November 2026)

The live Perfex branding CSS was adjusted so the sidebar Paramètres drawer stays above the fixed sidebar and within the viewport. Authenticated main-admin browser QA confirmed opening, closing and reopening the drawer. This is a Perfex application change, not a marketing-site source change. The live CSS hash is `4d96b3e2825c47291815bcc69ffb08c8b0db07fc425a3557e8468644557060da`; root-only backup and rollback notes are in `C:\Users\EDITO\Downloads\costera suite\recovered-live\main-admin-settings-20261105\HANDOFF.md`. Tenant admin visual QA is pending.

## Main Perfex staff removal check (5 November 2026)

After the user confirmed deletion of one staff member and transfer to the remaining administrator, the Perfex browser session showed the target account already absent. A full reload showed one remaining staff member. The agent did not issue the final delete click after resuming, and transfer of every assigned record was not independently audited. This was a CRM operation, not a marketing-site code change. Personal account details are excluded here. Local record: `C:\Users\EDITO\Downloads\costera suite\recovered-live\staff-removal-20261105\HANDOFF.md`.

## Perfex registration spam guard (20 November 2026)

Repeated signup POSTs caused verification and staff notification emails. A scoped guard was installed in the live Perfex `Authentication.php` registration handler. It temporarily blocks the observed source subnet and limits other registration attempts per IP and IPv4 subnet; signup GET and login remain available. Staging and live PHP lint, isolated guard tests, and public signup/login GET checks passed. Two later POSTs from an incident source returned HTTP 429 in the production log. No marketing-site code or customer records changed. The live controller hash is `f650d5ed0e636ebb44b0b37a8aa49154ccfec35dd7f2e90a7822bf2de306bd4b`; root-only backup and detailed test notes are in `C:\Users\EDITO\Downloads\costera suite\recovered-live\registration-spam-20261120\HANDOFF.md`.

The follow-up audit traced an automated GET-form/POST-registration/verification redirect pattern. The rendered signup form had a CSRF token but no active human challenge or honeypot fields. Perfex sends the contact verification email and admin new-registration email before the contact verifies their address; the current welcome email waits for verification. The inspected sources did not use the subscription action. Ten later POSTs after deployment returned HTTP 429. No further production code or settings changed during the audit. See the local incident handoff for evidence and limits.

RIPEstat places the three incident source addresses in one announced prefix under AS212743 (Eternity Networks LLC). This is network ownership/routing data only; the human behind the activity remains unknown. Exact IPs and source details stay in the local incident handoff rather than this public repository. No external report was sent.

The deeper full-day Nginx check found 57 public signup-page GETs and 57 registration POSTs from those sources. The GETs had no referrer; the POSTs referred to the signup page, and no marketing, pricing or subscription request was seen from those sources. This cannot show how the form URL was found. RIPE registry country is not a reliable physical location, and RIPEstat returned no geolocation. The person and location remain unknown; the exact IPs and incident evidence are in the local attribution report. No production setting changed during this check.

On 23 November, the temporary incident block expired and registration spam resumed from the same subnet. The live Perfex registration handler now keeps that subnet blocked for signup POSTs, requires the form to be open in the same session for eight seconds, and enables the registration-only renamed-field honeypot with hidden decoys in the Costera theme. Existing rate limits remain. PHP lint, guard harness, live signup/login GET, rendered-form audit, and a deliberately incomplete nine-second form submission passed. No account was created in the smoke test. The first postdeployment log check had no new attacker POST yet, so a live blocked bot request remains to be observed. No marketing-site source changed. Private evidence, backup paths and hashes: `C:\Users\EDITO\Downloads\costera suite\recovered-live\registration-spam-20261120\HANDOFF_20261123.md`.

A later read-only audit of a customer highlighted by the user found creation through the Perfex admin client form before the registration spam wave, not through public signup. A stored contact login time could reflect admin login-as-client; a package invoice was admin initiated and had no recorded payment or provisioned tenant at audit time. This does not establish the contact's real-world identity and does not link the account to the spam. Personal account details are kept only in a local report, not this repository. No production data was changed.

A follow-up read-only SaaS-table check found no tenant for that highlighted customer by client ID or matching company/slug name. No subdomain can be given from the current tenant records. Customer identity and private details remain in the local-only report; no production changes were made.

The cause was verified in live Perfex code and options: the admin package-assignment route generates an invoice but does not create a SaaS company. First-company auto-create is enabled only in the separate client subscription flow. With no company row, the deployer has no pending instance to provision and no tenant subdomain exists. The associated invoice is unpaid, which may separately affect access. The private customer/invoice identifiers are kept in the local audit. No tenant or payment was changed.

Fleet tenant provisioning (23 November 2026): At the user's request, an existing Fleet-package customer's missing SaaS company was created through the live Perfex SaaS model using its existing unpaid invoice. The SaaS hook provisioned it to active and produced an individual TLS certificate and Nginx host. HTTPS root redirects to client login; client and admin login pages return 200 with valid TLS. No second invoice was created, and payment status was not changed. Temporary guarded provisioning routes and token were removed. Authenticated tenant login and feature access remain untested. Exact account identifiers and subdomain are kept in the local-only fleet-tenant handoff, not this public skill.

Public Fleet signup link (24 November 2026): The user chose to make the existing Fleet SaaS package visible to all new customers. A guarded production update set its private flag off and removed its prior one-customer assignment while preserving other package settings; a root-only package backup was made. The live registration controller's costera_plan allowlist now accepts the Fleet slug and retains it for the selected billing view after signup. The direct registration GET returned 200 with a form; main and existing tenant login GETs returned 200. PHP lint and read-only package-state check passed. No customer, invoice or subscription was created in testing; a complete signup/verification/purchase journey remains unverified. Root-only rollback: /root/costera-backups/2026-11-24-fleet-public/. Live controller hash: db9b2e06bff2471185bbbd0960bc9d46b0858ef615f75bcfba985776fef280ff.

Path-based tenant asset routing (24 November 2026): A new tenant billing page under a /{slug}/ps/ route rendered without styling because prefixed shared asset URLs returned 404. The main Nginx vhost now rewrites only /{slug}/ps/assets/ to the existing /assets/ tree. The active aaPanel Nginx config passed syntax validation and was reloaded. Prefixed core/tenant CSS, app JS and font CSS returned 200 with correct MIME types; a nonexistent asset returned 404, and main and tenant login routes returned 200. No billing logic or customer data changed. Authenticated visual QA after refresh remains pending. Root-only rollback: /root/costera-backups/2026-11-24-tenant-path-assets/costerasuite.com.before.conf; live vhost hash bb0fd604734ffa871123d2c1e1694709158d66e401905b60831c5af3913478e4. Local detailed handoff: C:\Users\EDITO\Downloads\costera suite\recovered-live\tenant-path-assets-20261124\HANDOFF.md.

Cross-tenant verification (24 November 2026): The same prefixed CSS returned HTTP 200 for three distinct tenant slugs; prefixed app JavaScript returned HTTP 200 for a fourth. The active aaPanel Nginx configuration still passed syntax validation. This confirms the generic asset rewrite across sampled path-based tenants. Authenticated rendering and every tenant-specific page were not individually tested.

Tenant billing scroll and access links (24 November 2026): The live tenant-admin billing bridge no longer fixes its embedded client billing page to a viewport height; the child reports its content height and the parent resizes it, aiming for one continuous outer scroll. The Details card now prefers an active tenant's subdomain for client and admin access and keeps the path URL as a secondary fallback. Three PHP templates passed lint and extracted inline JavaScript passed syntax checks; sampled subdomain and path URLs redirected correctly. No package, invoice or customer data changed. Authenticated visual QA remains pending because browser automation timed out. Root-only rollback: /root/costera-backups/2026-11-24-billing-single-scroll/. Live hashes: bridge 27d6550572403117a482eac27ed58b30500614d9e4c05ab261356c9b3b87c374; child scripts be4d67e9217d30a13e1946e25dc7471d620724e49bbc7925926ff8a6c30e89f8; details ca0410a96d86868dd976cbf8f95b5e0085fbad2480f61bc823ecc737415a2177. Local detailed handoff: C:\Users\EDITO\Downloads\costera suite\recovered-live\tenant-billing-homogeneous-20261124\HANDOFF.md.

Tenant deployment email subdomain links (24 November 2026): The SaaS deployment mail trait now overrides instance URL merge fields for customer and admin deployment notices only. The customer email's admin and client buttons and visible fallback links prefer the tenant subdomain, even when the package lacks enable_subdomain metadata. Other SaaS mail templates retain existing URL behavior. Staged and live PHP lint passed; an isolated harness checked both deployment notices, unrelated-mail preservation, and invalid-slug fallback. Sampled subdomain client/admin login routes returned 200. No email was sent, so inbox rendering and first-provisioning timing remain unverified. Previously sent emails are unchanged. Live trait SHA-256: 7882ff919cb3c00cddb59c3a37012e388ccf27db6e127248b0452e1168f9fcf8. Root-only rollback: /root/costera-backups/2026-11-24-tenant-deployment-email-subdomain/. Local detail: C:\Users\EDITO\Downloads\costera suite\recovered-live\tenant-deployment-email-subdomain-20261124\HANDOFF.md.

Product review, 28 November 2026. The three CRM pricing cards use the selected billing period. The bottom trial CTA in App.jsx always uses the monthly Essential slug. The public annual Essential registration URL returned HTTP 200 on a read-only GET. End-to-end selection after verification, inbox delivery, and payment-proof attachment receipt remain open checks. Recommended priorities include a repeatable onboarding test and a staff review queue for payment proofs. This review changed no production behavior.
Tenant admin onboarding, 28 November 2026. Deployed the shared onboarding view for dashboard and billing. It shows the first unfinished step, progress in the summary, and six shortcuts. Billing and completed setup start collapsed. Local browser fixtures passed at 320, 390, 768 and 1440 px across FR, EN and ES, including keyboard disclosure and completed-state behavior. Live file passed lint and byte comparison. Authenticated live visual review is pending. Rollback file is /root/costera-backups/2026-11-28-tenant-workspace/before.php.
Trial sign-in, 28 November 2026. Production Perfex SaaS Authentication now verifies the local listener certificate for the selected tenant subdomain before generating the short-lived code. An unready certificate selects the existing tenant path on the main domain. The nested destination is encoded. Expired tenant-admin links go to the normal tenant admin login. On-server fixture verified a matching certificate, a mismatched name, nested destination and expired-link recovery. The live file matched staging and the affected public admin login returned 200. A fresh authenticated trial journey remains unverified. Rollback is under /root/costera-backups/2026-11-28-trial-tls/.
Billing overview UI, 28 November 2026. The shared SaaS single-workspace client view used inside the tenant billing bridge shows the package name under the company name when available. The plan precedes workspace details in document order. Scoped styles simplify quota panels and remove the viewport minimum height for this overview. The CSS and PHP matched staging in production and the public versioned stylesheet matched the installed bytes. Representative local browser fixtures passed ordering and horizontal overflow checks at 320, 390, 900 and 1440 px. The signed-out billing URL redirected. Authenticated rendering and iframe scrolling still need visual confirmation. Rollback is under /root/costera-backups/2026-11-28-billing-overview/.
Embedded billing background, 28 November 2026. Deployed a scoped transparent canvas for the embedded client document in Perfex SaaS client/scripts.php. Desktop and mobile Chrome fixture pixel checks matched across the iframe edge while card interiors remained white. Production file passed lint and matched staging. Authenticated live appearance is pending. Rollback is under /root/costera-backups/2026-11-28-billing-background/.
Public UX review, 28 November 2026. Browser checks covered 23 routes at two widths plus targeted follow-ups. Industries opened through internal navigation but returned 403 on direct entry. Annual pricing cards linked correctly, the bottom CTA targeted monthly Essential, and the annual registration screen did not display the selected offer. Demo and contact required email composition. The mobile simulator displayed inputs after its initial blank loading area and logged a React rendering error. Findings and prioritized acceptance checks are in the local recovered-live/ux-review-20261128/AUDIT-UI-UX.md. Authenticated staff workflows and inbox delivery need separate testing. No production change.

## 28 November 2026 · Website and SaaS UX release

Public pricing reads the active public Perfex catalog. Signup displays plan, price, period and trial duration. The CRM monthly and annual offers show seven days and the Fleet invitation shows two days at the time of testing. The generic CTA returns to the offers, and the annual selection and resource filters survive navigation. Direct Industries entry is served through a relative index symlink. Keep it when publishing into a real industries asset directory. The Nginx example documents an alternate exact route.

Contact and demo use the same accessible form with three contact fields and consent. A successful server response carries a CRM reference. The parent-only costera_intake controller validates the form and uses CSRF, an hourly address limit and an idempotency key. The public website depends on its catalog, token and submit endpoints. Local Vite proxies the read-only catalog. The simulator uses one DOM mount, shows a loading state and reflows at 320 px.

Tenant setup links the Fleet step to vehicles when the subscribed module, permission and table are available. CRM setup links to estimates. Missing workspace responses use HTTP 404 with localized help. Registration, setup, review and the public site share basic color and keyboard-focus styles.

In the parent admin, Justificatifs de paiement lists newly submitted proofs and links each one to the invoice. The customer can replace a proof or read the requested correction. The current file is held behind an admin-only download. A revision check handles concurrent replacements. Paid status comes from the invoice. Existing email-only submissions are not backfilled. Receipt of a proof does not book a payment.

Verified in production: seven signup summaries, annual pricing links, filter and history, one unassigned synthetic CRM inquiry with its reference, guest redirect from the review queue, invalid-workspace 404 and mobile simulation to PDF. Fixture checks covered the CRM/Fleet next action in French, English and Spanish and four review states. Temporary database tests covered receipt, duplicate, replacement, stale version and paid invoice. Production customer payment, inbox delivery and a full new signup-to-workspace session were not exercised. A local read-only baseline script counts customer, workspace, lead and review records. It does not measure per-visitor abandonment. Production PHP source, attachments and access material stay outside the public repositories.

## 28 November 2026 · System email design and payment proof delivery

Production Perfex now uses a responsive HTML envelope across current and legacy template sends, simple notifications and direct HTML composed by the Perfex mailer. Main mail uses the Costera logo. Tenant messages use the tenant company logo when present and its company name otherwise. Existing verification, welcome and provisioning cards are recognized to avoid a second card. Plain-text templates and custom envelope options are preserved.

The offline-proof helper previously supplied a temporary path as an explicitly typed attachment. Both transports interpret that argument as a byte buffer. The helper now passes verified bytes, embeds PNG and JPEG using a Content-ID and attaches PDF files. Queue replay preserves embedded image Content-IDs in PHPMailer. Download and confirmation links require a parent administrator. Confirmation checks the current proof revision and opens the normal payment form for its invoice. Only the staff member's submission in Perfex records a payment.

Verified on the VPS using synthetic attachments. Six generated PHPMailer MIME messages covered direct and queued JPG, PNG and PDF. Decoded bytes matched the fixtures, with the referenced inline image or PDF attachment in each message. CodeIgniter attachment buffers, tenant logo and fallback, plain text, login, the public logo and unauthenticated redirects were also checked. All eight deployed files passed PHP lint and post-install hash checks. The customer screenshot confirmed delivery of the prior message. Its stored proof had a valid image signature. Rendering of a newly delivered message in Gmail and a real payment confirmation remain untested. Existing messages retain their original contents.

## Tenant portal links, payment review and company setup · 28 November 2026

The SaaS billing Details card labels the tenant administration and the customer portal separately. The tenant host uses /admin for staff and / for customers, with existing custom-domain and path fallbacks. No DNS changes. Public checks reached the corresponding admin and customer login forms.

The tenant dashboard and SaaS invoice show « Vérification de paiement en cours » after receipt. The dashboard reads the parent review status using the tenant owner and invoice together, with an expiring receipt fallback for historical submissions. A correction can direct the user back to the invoice. Paid and cancelled invoices do not display a payment reminder. The existing native payment workflow remains in place.

The company settings form defaults empty fields from the owning customer's registered details. It uses available billing address fields first and retains previously saved tenant settings. Saving is explicit. This release adds FR/EN/ES copy. Staged PHP tests using read-only data verified the company name, saved-value precedence, current receipt, pending and paid banners and isolation from an unrelated invoice. Files passed PHP lint and post-install checksum checks. The actual password-protected page layout was not visually inspected.

After user confirmation, Perfex removed 28 test customers and their 28 contacts through its native deletion workflow. Checks confirmed the target IDs and names and the absence of linked SaaS tenants or business records before commit. An independent production query found zero remaining target customers and contacts.

Business sidebar check, 28 November 2026. Both monthly and annual Business packages include delivery_notes and goals. Read-only production checks confirmed both active on the reported workspace. Native staff navigation places Notes de livraison under Commercial (view or view_own) and Objectifs under Utilitaires (view). Authenticated rendering was not inspected. No production changes.

## French system emails and Costera display branding · 28 November 2026

Production resolves modern and legacy system templates in French. An editable French template takes precedence and stock fallback phrases are translated before merge fields are populated. Modern sends scope the language change and restore the caller's locale. French copy, real reporting periods, SMTP diagnostics, and primary account actions use the shared Costera email design with workspace branding. Manually authored content remains under its author's control.

The SaaS catalog, module display headers, selected extension screens and language labels now use Costera branding. The setup help link opens the Costera knowledge base. Runtime identifiers and vendor attribution metadata were retained. PHP lint, baseline checks and post-install checksums passed. Tests covered 113 distinct mail types, token and markup preservation, 98 live parent templates and 571 template selections across six active workspaces. A password reset MIME message was composed without transmission. A sample activity report rendered its actual dates and French status. All 300 live package module labels had zero vendor-name substrings. Six public account and help routes returned 200 with zero visible vendor mentions in the returned HTML. Inbox rendering, authenticated pages in every extension and customer PDF output were not exhaustively verified. The release and private rollback details are in the local mail-fr-brand handoff.

Pilot review, 29 November 2026. The functional audit was reviewed as a specification, without modifying production or running acceptance tests. Open pilot checks include staff login, tenant/client isolation, document history, payment allocation and reconciliation between exports and source documents. Treat fiscal examples as illustrative pending qualified validation. Existing mail and signup checks do not establish completion of these acceptance tests.

Isolated pilot acceptance run, 29 November 2026. Three synthetic staff/admin/client sessions completed login. Sales created an estimate, the customer portal listed and opened it, and the administrator marked acceptance and converted it. Two partial payments reconciled to the invoice total in the native CSV. A regenerated PDF took the updated customer name, retained address and invoice terms, and did not print the estimate reference. Conversion used default invoice terms. The French UI still exported English payment column headings. These are fixture results from installed commercial components on a clean isolated instance. Real tenant roles, cross-tenant isolation and fiscal workflows remain unverified. No production records changed.

Invoice pilot corrections, 29 November 2026. Production stores the billed recipient identity on issuance, including draft numbering, and the source quote number and accepted terms on conversion. French payment CSV headings are localized. Five installed code hashes and seven invoice schemas checked. The post-install isolated HTTP run found identical full text in both PDFs before and after renaming the fixture customer and changing source terms. Direct and draft invoices and reconciliation of two payments passed. Legacy invoices without snapshots cannot reconstruct prior customer identity. No live financial records were created or rewritten.

29 November 2026 — Customer acceptance tested through the live tenant customer portal with an expressly authorized zero-value QA estimate. Signed-in contact opened the estimate from its list, submitted the identity form and test signature, followed the automatic redirect, and downloaded both PDFs. Exactly one invoice was created. Source reference, conditions, line, quantity, currency, total, and saved signature were verified. A separate isolated nonzero scenario reconciled subtotal, VAT and total. Open PDF wording issues: untranslated zero-amount-in-words and signature labels. The live QA financial records were retained as authorized. Do not publish the documents, identities, links or tokens.

29 November 2026 — French MAD wording and PDF signature labels were corrected in production. The original signed QA estimate and its linked invoice were regenerated under their tenant context. Full extracted text compared with both archived originals after normalizing whitespace and substituting the expected labels. Both display zero dirhams in French, with the signatory, timestamp and signature intact on the estimate. Nine French amount cases and both page renders passed. Documents remain private.

Pilot status review, 29 November 2026. The audit has 13 acceptance scenarios. R05 is validated using live customer acceptance plus the isolated dated conversion. Nine scenarios have partial evidence and three (R04, R08, R10) still lack scenario-level acceptance evidence. The local pilot-recipe status matrix lists each closure criterion. Prioritize staff access and isolation before further pilot rollout. This was a documentation review.

29 November 2026, isolated CRM acceptance follow-up. An additional read-only employee signed in through the shared staff entry and saw the expected navigation. Two synthetic customers saw separate estimate and invoice lists. The signed estimate generated one invoice. A linked delivery note was reused on repeat conversion. A partial credit PDF and cash-only payments export reconciled to the settled invoice. A closed-period transfer was refused and an open-period transfer recorded. SaaS monthly selection returned HTTP 500 in the isolated copy; annual change and renewal remain unverified. No production records were changed. Keep local evidence private.

Isolated CRM acceptance, 29 November 2026. Pair the SaaS module with the matching customized module loader and tenant details helper in disposable copies. Monthly subscription, annual switch with cancellation of the unpaid monthly invoice, and one annual renewal across two scheduler runs passed. Effective staff permissions, cash reconciliation and an attributed reversing journal entry were checked. Observed gaps included issuer identity changing on invoice reprint, no automatic delivery remainder on repeat conversion, and an advance-payment application schema mismatch. Two synthetic workspaces were provisioned. Read the private pilot acceptance report for role boundaries, fiscal/export gaps, UI results and the tenant login verdict. No production deployment.

Isolated tenant portal follow-up. Two separately provisioned trial workspaces, two owner lists and two independent customer logins passed over a verified local HTTPS hostname. Each contact opened its own company profile and recorded a login only in its expected tenant context. This is normal-flow evidence and does not certify every API or storage path.

Tenant branding and onboarding update. Fixed a verified 404 on path-based tenant logos using the tenant's stored static asset in settings previews, shared branding and both sign-in views. The company step accepts an existing light or dark logo plus the company address; its action points to whichever entry is missing. Six live PHP files were backed up and hash-verified. Both public sign-in views served the tenant PNG after deployment. Ten isolated dashboard/billing renders passed. No customer profile data was edited.

## 2026-11-29 · Tenant logo across customer and staff surfaces

Tenant sign-in uses one tenant mark on the form. Shared navigation and staff header resolve an available tenant-local variant, then use the tenant name when no image exists. Shared HTML email composition and PDF branding use the tenant storage path. A configured custom PDF logo still takes precedence. Sign-in was tested on two tenants and the main platform at 390 and 1440 pixels, including customer recovery on the reported tenant. An isolated PDF rendered with aaPanel PHP 8.3 contained an embedded logo, and an unsent HTML email contained its tenant URL. Isolated checks covered wide, tall, missing and alternate variants. The authenticated workspace was not browsed in this pass. Company setup still requires the company address as well as a saved logo for step 2.

## 2026-11-29 · Automatic HTTPS for tenant subdomains

The production certificate provisioner now converts database underscores to URL hyphens as the CRM does, rejects ambiguous normalized labels and provisions only active tenants. The job runs every minute, requests an individual certificate, checks Nginx configuration before reload and retries missing hosts on subsequent runs. A previously skipped active tenant received its certificate and exact virtual host. All six active tenant login pages returned HTTP 200 with certificate verification enabled from an external client. HTTP redirected to HTTPS on the newly provisioned host. Wildcard DNS resolved a fresh unused label. The Certbot renewal timer is enabled and a successful renewal triggers an Nginx reload. Issuance can take longer than one cron interval. Previously documented trial sign-in fallback still covers that interval. No QA tenant was created for this test.
A Certbot renewal dry run against the staging CA subsequently succeeded for the newly issued certificate.

## 2026-11-29 · Pilot CRM interface

The pilot tenant now has workspace and portal invoice indicators grouped by currency, recent documents, permission-aware shortcuts and a read-only customer company profile. Client-side company updates are rejected by the controller. The commercial sidebar orders existing authorized modules; the customer registration form in the staff area retains both address entries without visible region fields. Posted historic region values are preserved. French delivery module titles use Bons de livraison and its customer menu uses Livraisons. The pilot invoice payment form summarizes invoice total, receipts and balance before posting. Export form layout, tab identity, client copyright and mobile table containment were updated. The tenant logo is used for the tab when no dedicated icon is available.

Public login and recovery were checked in production at 390 and 1440 px. Three synthetic accounts signed in through the ordinary forms of an isolated CRM with the pilot views. Six protected page/role checks passed, including company-update refusal, staff restrictions, payment and export form rendering. No business records or test users were created on production. Staff and customer portfolio data, fiscal field definitions, tax qualification and fiscal export functionality were outside this presentation release. The responsive replay uses isolated fixtures and does not certify every installed module.

## 2026-11-29 · Shared tenant interface

The dashboard, commercial navigation, read-only customer company profile and payment/export presentation now use the CRM tenant context at request time for existing and future tenant workspaces. The main platform keeps its own layout. Brand assets come from each tenant's storage and the company name is the fallback. The original pilot keeps its copyright override; the rest use their company identity. Dashboard actions and invoice indicators also check disabled package modules.

All six active workspaces passed public staff/customer login checks at 390 and 1440 px (24 screens), plus a separate main-platform check. Three workspaces had configured, available logo files; three had no logo configured. With a synthetic new tenant identity, three users signed in through the real login forms in an isolated CRM and six protected role/page checks passed, including tenant-specific logos in both authenticated headers. No production account was created to test signup or provisioning.

## 2026-11-29 · Dashboard and core CRM pages

The shared tenant dashboard puts actionable quotes and invoices first, links to the underlying records, shows up to three financial measures per currency and retains recent documents. The portal scopes the action queue to the signed-in contact's customer account. The queue uses the balance after payments and credits. Staff shortcuts follow module entitlements and capabilities, including a Fleet link for authorized Fleet staff. Tenant headers still resolve their own company identity. The setup checklist expands by default at two or fewer completed steps and is collapsible at every stage.

Costera's main admin dashboard received the shared title and authorized customer creation action. Staff Clients, Devis and Factures lists and customer quote and invoice lists now share the visual hierarchy. The subscription overview uses the same panel styling. Fourteen files passed installation hash checks and PHP lint where applicable. An isolated CRM using three synthetic sign-ins passed eleven protected page or role checks, including customer scope, partial-payment balance and preservation of staff restrictions. Eleven responsive browser previews covered widths from 320 to 1440 pixels. Production served the stylesheet on both direct and prefixed asset routes, and five signed-out route checks reached HTTP 200. Authenticated production billing and Fleet workflows were outside this verification.

Local release, rollback location and previews: `recovered-live/dashboard-refresh/`.


## 2026-11-29 · Dashboard indicators and completed setup

Production workspace and customer dashboards now give the balance, overdue amount and paid total distinct violet, amber and green treatments. Amounts use responsive 20–26 px type. The shared setup guide emits no markup once all five steps are complete, including in its compact variant. PHP lint, 18 guide render states in three languages and eight dashboard viewport checks passed. Production served the updated stylesheet with matching SHA-256 on the direct and tenant-prefixed asset routes. The viewport checks used isolated dashboard previews. Local release, rollback location and preview: `recovered-live/dashboard-metric-emphasis/`.


## 2026-11-29 · Dashboard widget redesign

The core admin dashboard, tenant customer home, customizable dashboard and editor use shared widget styling. Quick statistics and quota cards use larger amounts and distinct colors. Financial status panels, tables, charts, calendar, tasks, tickets, and module cards share the Costera visual hierarchy. The existing widget settings button is a keyboard-accessible control and is visible on mobile. Escape closes its panel and returns focus. The native widget hooks, identifiers and save routes are retained.

Six files were deployed with baseline and installed SHA-256 checks and PHP lint for the templates. An isolated authenticated CRM verified all 13 built-in widget IDs, role and customer navigation and persistence of visibility and order. Browser replay checked layout at 320, 390, 768 and 1440 pixels and exercised keyboard activation, hide/show, drop-zone preview and sortable initialization. Optional module and quota markup used representative browser fixtures. The new stylesheet was verified over HTTPS on the main and prefixed tenant paths. Each installed module's authenticated data and actions were not exhaustively exercised. Local release, validation evidence and rollback pointer: `recovered-live/dashboard-widget-redesign/`.


## 2026-11-29 · Staff sidebar and settings drawer

The main administration and tenant staff menus use a fixed, scrollable sidebar with workspace branding, a compact profile card, clearer active and nested links, and a sticky Settings entry when the existing preference permits it. Tenant logos resolve through the tenant helper. The main workspace keeps its branded logo asset. The left drawer has a sticky heading and an accessible close button. The native menu, module hooks, permission filters and settings routes are retained. On mobile, sidebar and drawer focus returns to the opening control on Escape. The desktop header is offset with the same sidebar width to keep its toggle clickable.

Six files were deployed with verified baseline and installed SHA-256 hashes. PHP and JavaScript syntax checks passed. Isolated authenticated requests covered the primary admin, tenant admin and limited tenant staff menu. Browser replay using rendered navigation and native MetisMenu and Bootstrap behavior exercised submenus, profile drop-down, Settings and keyboard navigation at 320, 390, 768 and 1440 pixels for both workspace types. Production served the exact CSS and JS over HTTPS on direct and prefixed tenant paths. Authenticated UI interaction was tested in isolated recipe and browser replay. Local release, checks, preview images and rollback pointer: `recovered-live/sidebar-redesign/`.


## 2026-11-29 · Initial results in CRM dropdowns

The shared asynchronous dropdowns now load up to 20 options on first open and when their search field is cleared. The existing Bootstrap Select component retains its typed search and selected options. First results are enabled for the shared relation endpoint, catalogue search and timer task chooser. Customer and contact assignment checks apply before the preview limit. Client-dependent project fields preserve their selected customer filter. Initial relation responses contain only picker fields. Third-party search endpoints retain their own behavior.

Seven files were installed with verified baselines and PHP/JavaScript syntax checks. Isolated authenticated checks covered active/assigned customers, contacts, project context, catalogue and assigned tasks, and retained typed search beyond the initial limit. Browser replay verified opening, filtering, clearing, selection retention and dependent choices at 390 and 1440 px using the installed picker library. The live asset was checked on direct and tenant-prefixed URLs. Form interactions were exercised in the isolated recipe and browser replay. Local release and rollback pointer: `recovered-live/dropdown-initial-results/`.


## 2026-11-30 · TEST 07 — premier lot local

Corrections candidates dans `recovered-live/test07/release/` : six libellés français de statut, deux libellés de conversion en BL, affichage de la référence du devis sur la facture HTML et PDF, et hauteur du menu latéral. La référence figée est prioritaire ; les anciennes factures utilisent les liaisons de devis du tenant. Quatre tests PHP sur données fictives passent. À 1280 × 640, Chrome atteint la dernière entrée des menus principal et tenant sans déplacer la page. Les cinq fichiers PHP passent le lint. Deux connexions SSH ont expiré avant authentification. Aucun déploiement ni test de portail en production. Avant livraison, comparer avec le code installé et fusionner uniquement les changements ciblés. Restent à traiter la régularisation documentée, le mapping fiscal figé, le parcours facture/BL dans les deux sens, la numérotation et la recette PDF sur deux tenants.


## TEST 07 — premier lot installé

Connexion SSH rétablie. Huit fichiers installés et vérifiés par SHA-256 après comparaison avec les sources en production et sauvegarde. La facture affiche la référence du devis dans la prévisualisation admin, la vue client et le modèle PDF. Le bouton depuis une facture possède son libellé propre. La version installée conserve la traduction du message de réception du justificatif. Quatre tests PHP du résolveur et sept contrôles de syntaxe réussis ; défilement testé localement en Chrome à 1280 × 640. La recette authentifiée et les téléchargements sur deux tenants restent ouverts, ainsi que les règles de régularisation, la filiation des BL et les mentions fiscales figées.

## Widget Encaissements

Le graphique des paiements dispose d’un conteneur dédié de hauteur comprise entre 210 et 280 px. Les vues initiale, hebdomadaire et mensuelle utilisent cette hauteur. Les traductions françaises du titre, des périodes et du lien vers le rapport ont été corrigées. Trois fichiers déployés après comparaison des empreintes et contrôle PHP. Neuf rendus Chrome sur données fictives à 390, 1157 et 1440 px ont mesuré 267 px pour une fenêtre de 890 px de haut. Aucun contrôle de données client en production. Dossier local : recovered-live/payment-chart.

## TEST 08 — préparation locale du 2 décembre 2026

Correctif candidat dans recovered-live/test08. Le formatage partagé cible les champs fiscaux clients reconnus par slug, et la création de facture intègre les valeurs dans son instantané. Les conversions vers un BL préparent une référence source structurée enregistrée à la création. Le modèle et les deux fiches la présentent. Le titre français du PDF a été corrigé. Neuf fichiers PHP passent le lint et sept contrôles avec données fictives passent. Les deux connexions au VPS ont expiré avant authentification. Aucun déploiement ni migration. Avant publication, vérifier les slugs réels, les modèles de reçu et leurs affectations, préparer la migration additive des espaces existants, contrôler les BL multiples et éditer les quatre PDF en recette depuis les deux rôles. Les vérifications locales portent sur les fonctions partagées, pas sur les PDF générés.

## TEST 08 — production et recette isolée, 2 décembre 2026

Onze fichiers applicatifs installés après comparaison des sources, sauvegarde et contrôle des empreintes. Six tables de bons de livraison ont reçu une colonne nullable pour la référence source. Le contrôle après installation confirme les six colonnes. Le bloc destinataire prend en charge les identifiants fiscaux clients, y compris les champs dupliqués par suffixe. Les nouvelles factures enregistrent leurs identifiants dans l’instantané d’émission. Les nouveaux BL conservent le document source. La fiche facture permet un BL supplémentaire et détecte le renvoi du même formulaire. Cinq préfixes par défaut DN- ont été réglés sur BL- pour les prochains documents. Vingt-quatre modèles d’e-mails de livraison ont passé le contrôle des anciens libellés, sans envoi.

En recette isolée sur le VPS, les quatre documents (devis, facture, BL, reçu) ont été téléchargés via les deux rôles. Les huit PDF sont en A4 avec texte identique par paire, identifiants complets et champ vide omis. Références devis/facture et facture/BL/reçu contrôlées, deux BL distincts sur la même facture, double soumission sans troisième BL, et BL issu d’un devis avant facturation vérifiés. La facture et le reçu réédités après modification du client conservent son identité fiscale. Aucune écriture commerciale de recette en production. Le reçu natif correspond à une seule imputation. Aucune reconstitution rétroactive des identifiants ou des origines absents des documents historiques. Le parcours commande fournisseur et tous les formats d’export n’ont pas fait l’objet d’une recette de bout en bout.

## Identifiants fiscaux des entreprises et clients — 2 décembre 2026

En production, les cinq champs sont configurés pour les fiches entreprise et client. Seul l’ICE est obligatoire parmi les identifiants fiscaux. L’IF, le RC, la TP et la CNSS sont facultatifs. Les nouveaux espaces initialisent les définitions lors de la première utilisation. Sept fichiers applicatifs vérifiés après installation. Sauvegarde préalable des définitions et vérification indépendante de 80 définitions sur huit espaces, dont le principal. Le champ ICE est visible dans le formulaire public d’inscription.

Recette isolée avec des données distinctes pour l’émetteur et le client. Création de client et enregistrement de la société acceptés avec l’ICE seul. L’absence d’ICE sur la nouvelle fiche client et la tentative d’effacement sur la fiche société ont été refusées. Trente PDF contrôlés, quinze avec les cinq identifiants et quinze avec l’ICE seul. Les huit types couverts sont le devis, la facture, le reçu, le bon de livraison, l’avoir, l’offre rattachée à un client, le contrat et le relevé de compte. Les champs facultatifs vides ne produisent aucun libellé fiscal dans ces PDF. Les variantes de l’extension de personnalisation ont fait l’objet d’une vérification de leur code de rendu. Les anciens instantanés de factures ne sont pas enrichis rétroactivement. Le contrat présente les identifiants actuels des parties. Aucune fiche commerciale réelle créée pour la recette.

## Montants en lettres sur les PDF commerciaux — 2 décembre 2026

Les modèles PDF partagés par les espaces présentent le total en lettres françaises. Déploiement vérifié de quatorze fichiers et sauvegarde des versions précédentes. Les documents concernés sont le devis, la facture, le reçu (montant encaissé), le BL (montant ou quantité selon la visibilité des prix), l’avoir, la proposition, le contrat valorisé et le relevé (solde signé). Le rendu suit la précision monétaire du document et fonctionne indépendamment de l’ancienne option. Les montants et les numéros en base restent ceux du document.

Recette isolée de trente-deux PDF avec les modèles standard et les fichiers de rendu personnalisés, y compris des téléchargements internes et clients. Une seule mention en lettres par document testé. Paiement partiel, centimes, solde négatif, million, BL avec et sans prix contrôlés. Cinq contrôles supplémentaires sur le convertisseur réellement installé. Les modèles de l’extension personnalisée ont été testés avec leurs fonctions de rendu dans la copie isolée. Aucun document client réel créé ou réémis pour la recette.

## Facture PDF et devis source — 2 décembre 2026

Les modèles standard et personnalisé incluent en production le même en-tête de facture. Les dates et les références de devis figurent dans un bandeau, puis les coordonnées et identifiants fiscaux dans deux colonnes. Le numéro de devis provient du résolveur de l’application, qui privilégie la référence enregistrée à l’émission et consulte à défaut la liaison documentaire. Les factures autonomes omettent cette rubrique. Trois fichiers installés avec sauvegarde et vérification des empreintes.

Les deux modèles ont été vérifiés en recette avec les téléchargements interne et client, un devis lié sans instantané et une facture indépendante. Le PDF réel signalé a ensuite été régénéré avec le moteur de production, contrôlé par extraction de texte et rendu visuel, et remis au demandeur en privé. Référence correcte, une page A4, total et montant en lettres vérifiés. Aucun document client inclus dans la publication.

## Référence facultative du bon de commande sur facture

Le formulaire de création et de modification propose un champ facultatif avec une aide visible. La valeur est conservée par facture et peut être effacée. Les espaces existants et futurs initialisent la colonne nullable au premier enregistrement du champ. L’en-tête PDF commun aux deux modèles affiche la référence à côté du devis quand elle existe. Six fichiers partagés déployés après sauvegarde, contrôle PHP et vérification des empreintes.

En recette isolée, création, relecture, modification et effacement ont été testés sur les formulaires de facturation. Douze PDF contrôlés sur les deux modèles, avec téléchargement interne et client, les deux références, chaque référence seule et aucune référence. Positions verticales mesurées, absence de ligne résiduelle et aperçu visuel vérifiés. Les écritures commerciales de test ont été limitées aux copies isolées.


## Conversion manuelle d’un devis en facture — 3 décembre 2026

Le bouton ouvre le formulaire natif de création de facture prérempli avec les données du devis. Les anciens liens de conversion passent également par le formulaire. Le POST d’enregistrement crée la facture et rattache le devis dans une transaction avec verrou sur le devis. Un devis déjà facturé renvoie vers la facture existante. L’acceptation automatique depuis le portail client et l’enregistrement explicite en brouillon restent pris en charge.

Déploiement de sept fichiers applicatifs partagés après sauvegarde et vérification des empreintes. Recette HTTP authentifiée sur données isolées : préremplissage et TVA, abandon et réouverture sans réservation du numéro, modification de ligne, d’échéance et de référence de commande, enregistrement avec référence source, renvoi du même formulaire sans doublon et sauvegarde en brouillon. La conversion automatique côté client a également été rejouée. Aucun document commercial de recette créé en production.

## Prototype V1.4.28 — poste de recette visuelle, 7 décembre 2026

Le banc local recovered-live/ui-v1428/check-reference.ps1 compare les rendus du prototype propriétaire en utilisant Playwright et les navigateurs Chrome et Edge Windows installés. Vérification des empreintes des dix-neuf fichiers du manifeste. Exécution réussie sur six rubriques à 390, 430, 800, 801, 1024 et 1440 px, pour un total de 72 contrôles et douze captures. Volet déployé de 306 px dès 801 px et libellé commercial complet. Les résultats concernent la référence locale. Le raccordement au CRM de recette, les deux tenants fictifs et la recette métier de cette version restent à préparer. Aucun changement en production.

## Suivi des lots V1.4.28

Après chaque mise à jour, présenter les sept lots (0 à 6), leur état et le nombre de lots terminés, en cours et à démarrer. Cocher chaque sous-tâche terminée et vérifiée. Garder le lot ouvert tant que des éléments de son périmètre restent à livrer ou à vérifier.

État au 7 décembre 2026 : 0/7 terminé, 1 en cours, 6 à démarrer.

- [ ] Lot 0 — Préparation (en cours)
  - [x] Lire le dossier propriétaire et vérifier les 19 empreintes du manifeste.
  - [x] Préparer le banc visuel et enregistrer les 72 contrôles réussis et les 12 captures Chrome et Edge.
  - [ ] Raccorder le CRM de recette, préparer deux tenants fictifs et leurs rôles, compléter la correspondance des 24 rubriques avec le backend.
- [ ] Lot 1 — Navigation et devis vers facture (à démarrer pour la V1.4.28).
- [ ] Lot 2 — Relation client.
- [ ] Lot 3 — Vente et facturation.
- [ ] Lot 4 — Gestion quotidienne.
- [ ] Lot 5 — Tableau de bord, administration et portail client.
- [ ] Lot 6 — Recette finale et mise en ligne.


## V1.4.28 — lot 0 clôturé le 7 décembre 2026

Suivi des sept lots après chaque mise à jour. Lot 0 coché, lots 1 à 6 à démarrer. Référence propriétaire vérifiée (19 empreintes), 72 contrôles visuels sur Chrome et Edge, 12 captures. CRM de recette 3.4.1 et module SaaS 0.4.1, isolés du trafic public. Deux tenants fictifs, chacun avec administrateur, commercial, comptabilité et contact portail. Huit connexions et huit écrans vérifiés via les formulaires natifs. Sauvegarde synthétique restaurée et comparée sur 355 tables. Cartographie des 24 rubriques (143 champs et 144 couples rubrique/action, actions sans objet comprises). Les routes documentées sur source ne constituent pas une validation des 98 parcours ni une intégration du prototype. Bons de livraison et Opportunités restent à activer dans le pack de recette de leurs lots. Aucun déploiement de production. Prochain lot : navigation et conversion devis vers facture. Rapport local : recovered-live/ui-v1428/lot0/RECETTE.md.


## V1.4.28 — validation du lot 0 et démarrage du lot 1 le 7 décembre 2026

Lot 0 validé par le propriétaire. Lot 1 en cours en recette isolée. Lots 2 à 6 à démarrer. Menu des tenants adapté aux trois modes ordinateur (306 px déployé dès 801 px, compact 78 px, masqué) et au volet mobile. Quarante-deux contrôles de navigation réussis sur le rendu du CRM dans Chrome et Edge. Neuf contrôles serveur de conversion par tenant fictif : ouverture préremplie, annulation sans écriture, enregistrement unique, lien de référence et réouverture sans doublon. Chrome a vérifié le retour au devis avec recherche, tri, taille et première page conservés sur le CRM de recette. Restent les filtres métier avancés, la pagination ultérieure, les commandes des fenêtres et la validation du clic Enregistrer par un collaborateur autorisé. Aucune modification de production. Rapport local : recovered-live/ui-v1428/lot1/RECETTE.md.


## V1.4.28 — vérification visuelle après chaque mise à jour, 8 décembre 2026

Pour toute livraison qui change une interface, joindre au rapport du lot et au compte rendu une comparaison en images de l’UI proposée et de l’UI réalisée en recette, côte à côte. Reprendre le même écran, le même état et la même taille de fenêtre. Couvrir ordinateur et mobile pour les interfaces responsives. Distinguer les points conformes, les écarts et les vues encore sans preuve. Une livraison sans changement visible est indiquée comme telle. Lot 1 : premières planches créées pour la navigation sur Devis. Largeur déployée conforme ; écarts ouverts sur la sélection de Devis, le regroupement et l’ordre des entrées, et le fond derrière le volet mobile. Éditeur de conversion à comparer. Lot 0 validé, lot 1 en cours, lots 2 à 6 à démarrer. Aucune modification en production.


## V1.4.28 · lot 1 terminé en recette le 8 décembre 2026

Lot 0 validé par le propriétaire. Lot 1 terminé techniquement sur la copie isolée. Les lots 2 à 6 restent à démarrer. Bilan de deux lots terminés sur sept et aucune mise en production.

Le menu des tenants reprend les groupes et l’ordre de la maquette pour les destinations autorisées, signale la rubrique active et assombrit le fond sur mobile. Les comparaisons du menu et de l’éditeur sont disponibles localement en largeur ordinateur et mobile. Le CRM conserve le formulaire de facture en pleine page et la marque du tenant. Le profil de recette ne dispose pas de toutes les rubriques du prototype.

Les 72 contrôles de navigation Chrome et Edge ont réussi sur six largeurs. Deux tenants fictifs ont servi à valider les données de conversion. Le parcours collaborateur vérifie le retour au même devis avec filtre et pagination, l’annulation des modifications d’adresse et la création d’une seule facture au clic sur Enregistrer. Sa réouverture et son attribution au collaborateur ont été contrôlées. Les droits temporaires de recette ont été retirés. La validation visuelle du propriétaire reste distincte de la recette technique.


## V1.4.28 · éditeur de facture en fenêtre, 8 décembre 2026

Le choix visuel du propriétaire est implémenté dans la vue partagée des tenants en recette isolée. La facture s’ouvre dans un dialogue centré avec fond assombri, contenu défilant et actions visibles. Le client, les lignes, les taxes et la référence du devis restent fournis par le formulaire natif. Le fond conserve la navigation du tenant. La route de l’éditeur reste dédiée.

Les comparaisons locales avec COSTERA.html couvrent 1440 × 880 et 390 × 844. Dix contrôles de conversion et huit contrôles de création et modification ordinaires ont réussi dans Chrome. La base confirme une seule facture du collaborateur au clic sur Enregistrer, avec les montants et le client attendus et sans doublon à la réouverture. La vue partagée a été contrôlée sur un second tenant fictif. Les droits provisoires ont été retirés.

Deux lots terminés en recette sur sept. Le lot 0 est validé et la présentation du lot 1 est soumise au propriétaire. Les lots 2 à 6 n’ont pas commencé. Aucune modification en production.

## V1.4.28 · Relation client · 8 décembre 2026

Le propriétaire a validé le lot 1, y compris la fenêtre de facture. Le lot 2 est terminé en recette isolée, en attente de validation visuelle. Les seize scénarios TC-004 à TC-019 ont réussi pour les prospects, clients, contacts et opportunités. L’œil consulte la fiche, le menu propose les actions autorisées, les formulaires préremplis conservent les modifications au rechargement et la suppression passe par une confirmation. Le Kanban et la liste des opportunités se consultent séparément.

Les 52 contrôles Chrome d’affichage, de rubrique active et de volet mobile ont réussi sur six largeurs. Dix comparaisons locales couvrent cinq écrans en 1440 × 880 et 390 × 844. Les formulaires métier et la marque du tenant sont conservés. Seules des données fictives ont été utilisées. Avant diffusion, prévoir le champ de relance des prospects dans les tenants concernés et vérifier l’activation du module Opportunités selon le pack. Aucun déploiement en production. Trois lots terminés en recette sur sept, dont deux validés par le propriétaire. Lots 3 à 6 non démarrés.

## V1.4.28 · Fidélité visuelle du lot 2 · 8 décembre 2026

Le propriétaire a demandé d’utiliser COSTERA.html comme référence de mise en page pour chaque écran. Une validation fonctionnelle seule ne vaut pas validation visuelle. Pour chaque livraison d’interface, conserver les captures précédentes, comparer les deux rendus aux mêmes dimensions, tester les commandes réelles, préciser les données et les droits qui diffèrent et consigner tout écart restant.

La barre supérieure, le fil d’Ariane, les titres, les actions et les indicateurs de Relation client ont été repris en recette isolée. Les quatre listes totalisent 38 repères conformes à un pixel près sur les formats 390 et 1440 px. Les 92 vérifications de mise en page et de navigation passent sur onze largeurs entre 320 et 1440 px. Le dossier de recette contient dix comparaisons de cinq écrans, leur version précédente et une galerie locale. Le tenant garde son identité, ses actions et ses droits. L’export des opportunités est disponible en CSV. Aucun changement en production. Lots 0 et 1 validés, lot 2 en attente de validation visuelle, lots 3 à 6 non démarrés.

Contrôle complémentaire de l’import des prospects. Dans le tenant fictif, le formulaire explique l’absence de statut de qualification et présélectionne le statut admissible unique. La simulation dans le CRM reste bloquée par son alerte de stockage insuffisant. Aucune ligne importée. Le test unitaire a lu la ligne CSV. Ce parcours reste ouvert et ne fait pas partie des seize cas initiaux.


## Lot 2 · Import CSV des prospects · 8 décembre 2026

Le forfait fictif partagé du banc isolé ne définissait aucun quota de stockage. Le CRM le lisait comme 0 octet. Le supplément de stockage individuel du tenant testé a été réglé à 16 Mio. Le forfait partagé, le tenant témoin et la production restent inchangés. Le contrôle natif accepte le petit fichier et refuse un dépassement d’un octet.

Le formulaire natif a affiché l’aperçu sans créer de fiche. Un seul envoi définitif a créé un seul prospect fictif. Sa fiche a été rouverte après rechargement et le tenant témoin ne contient aucune copie. Le blocage fonctionnel de l’import est levé en recette. Lots 0 et 1 validés, lot 2 en attente de validation visuelle du propriétaire, lots 3 à 6 non démarrés.


Préparation visuelle de Vente et facturation. Les 20 vues du comparateur Relation client ont été rouvertes dans Chrome. Les sept écrans commerciaux du prototype ont été capturés en 1440 × 880 et 390 × 844, sans débordement horizontal de page. Le menu Catalogue ouvre la page « Articles & services ». Les 28 cas TC-020 à TC-047 ont été extraits pour la recette métier. Ces captures montrent uniquement la référence. Intégration CRM du lot 3 en attente. La validation visuelle du lot 2 par le propriétaire reste ouverte. Aucune modification en production.


## V1.4.28 · Lot 3 Vente et facturation · 8 décembre 2026

Le propriétaire a validé le lot 2. Sur le banc isolé, les sept listes commerciales ont été raccordées et les 28 scénarios TC-020 à TC-047 vérifiés. Les comparaisons avec le prototype couvrent les sept écrans sur ordinateur et mobile. Les listes restent contenues dans la largeur de la page sur les 35 configurations testées. Les données, l’identité, la devise et les actions autorisées restent celles du tenant.

Pour les bons de livraison, la recette a nécessité une attribution individuelle du module au tenant fictif. Le tenant témoin a conservé son refus d’accès et le forfait partagé est inchangé. La suppression d’un bon sans signature a été corrigée et retestée. La fenêtre de facture s’ouvre et se ferme sans écriture sur les deux formats. Les lots 0 à 2 sont validés par le propriétaire. Le lot 3 attend sa revue visuelle. Les lots 4 à 6 et la production ne sont pas engagés.


## Costera v1.4.28 · Lot 4 · Calendrier en recette

La route admin/utilities/calendar présente la vue Agenda du prototype avec le flux réel et les formulaires du CRM. Le parcours privé du propriétaire a été vérifié sur Atlas, de la création à la suppression, avec modification, annulation et contrôle de visibilité par un second profil. Les 33 contrôles navigateur couvrent le parcours, les dates, les filtres et les deux formats. Quatre fichiers installés vérifiés par empreinte. Aucun événement de test restant dans les deux tenants fictifs. Le titre et le début de la grille ont les mêmes coordonnées que la référence en 1440 × 880 et 390 × 844. Les types et rappels restent ceux du CRM. La revue visuelle du propriétaire reste ouverte. Aucun déploiement en production. Rapport local dans recovered-live/ui-v1428/lot4/calendrier/BILAN.md. Aucune conclusion sur le reste du lot 4.


## V1.4.28 · Lot 4 Gestion quotidienne · 8 décembre 2026

Le propriétaire a validé le lot 3. Le lot 4 a été intégré dans la copie de recette. Les 24 scénarios TC-048 à TC-071 ont été vérifiés dans les six rubriques métier. L’Agenda a fait l’objet de 33 contrôles supplémentaires. La maquette et le CRM ont été capturés pour les sept écrans en 1440 × 880 et 390 × 844. Les 35 combinaisons de largeur et de rubrique n’ont présenté aucun débordement horizontal de page. Le nom et la devise du tenant ainsi que les droits du profil restent ceux de l’application. Les écarts visuels sont documentés. Le tableau Abonnements mobile commence plus haut quand le montant réel tient sur une ligne.

Les parcours couvrent la consultation, l’édition persistante, l’annulation et la confirmation de suppression, avec contrôle des témoins et des droits. La recette Abonnements utilise des brouillons locaux et un catalogue Stripe de test en lecture seule. La relecture a lieu dans le CRM ordinaire. Aucun encaissement externe n’a été testé. Le commercial a pu ouvrir un projet attribué sans pouvoir le modifier ni le supprimer, et son attribution temporaire a été restaurée. Le CSV Support a été relu et comparé à la liste autorisée. Les preuves et les comparaisons sont conservées localement dans recovered-live/ui-v1428/lot4/RECETTE.md et comparaison/index.html.

Sur Dépenses, le dépôt d’un justificatif retournait HTTP 500 en recette. Après rétablissement de l’initialisation native du stockage du tenant, un véritable dépôt multipart a réussi. Le document téléchargé est identique à l’original et seule la copie du tenant déposant contient une pièce. Les protections de lecture et de dépôt gardent des droits distincts.

Les lots 0 à 3 sont validés par le propriétaire. Les scénarios du lot 4 sont cochés et sa validation visuelle par le propriétaire reste ouverte. Les lots 5 et 6 ne sont pas engagés. Aucun déploiement en production.


## V1.4.28 · Lot 5 Tableau de bord, administration et portail client · 8 décembre 2026

Le propriétaire a validé le lot 4. Les six écrans du lot 5 ont été intégrés sur la copie de recette. Les treize cas TC-001 à TC-003 et TC-072 à TC-081 sont vérifiés, ainsi que l’invitation TC-097 sans mot de passe en clair. Le transport externe de l’invitation est resté désactivé. Le modèle désactivé sur le tenant de recette a été activé pour le contrôle, puis rétabli. Le formulaire indique cette condition. La configuration de production n’a pas été inspectée. Les 32 contrôles du portail client authentifié couvrent les parcours et droits des contacts fictifs. Le rapport natif des factures et ses filtres ont été exercés, et les données d’export rapprochées sur les deux tenants de recette.

Les huit indicateurs du tableau de bord ont été vérifiés sur trois périodes. Les étapes métier de démarrage sont distinctes des consultations de tutoriels. La fixture serveur de fin de configuration confirme le masquage du panneau à cinq étapes réelles sur cinq. Les paramètres reprennent l’indication de la sous-rubrique active. Un seul groupe Administration est visible sur les huit routes de contrôle. Les 14 tutoriels de l’Academy fonctionnent avec le droit natif de consultation du centre d’aide. Les médias annoncés à venir dans le prototype ne sont pas livrés.

Le portail conserve l’en-tête client et les droits du contact. Les 12 comparaisons en 1440 × 880 et 390 × 844 sont disponibles localement dans recovered-live/ui-v1428/lot5/comparaison/index.html. Trente combinaisons écran et largeur ont été contrôlées sans débordement horizontal. Le bilan et les preuves sont référencés dans recovered-live/ui-v1428/lot5/RECETTE.md. Aucun fichier de preuve privé n’est publié.

Les lots 0 à 4 sont validés par le propriétaire. Le lot 5 est terminé en recette et attend sa validation visuelle. Le lot 6 et la mise en production restent à engager.


## V1.4.28 · Lot 6 Recette finale · 9 décembre 2026

Le propriétaire a validé le lot 5. La recette isolée a examiné les 98 scenarios du propriétaire. 97 sont validés et 1 restent ouverts. Cas ouverts — TC-096. TC-096 (P0) produit des totaux nominaux conformes, mais le recalcul indépendant du HT et du TTC à la sauvegarde reste à valider. L'en-tête des PDF a été corrigé puis retesté en recette. Le sélecteur Google Drive non configuré a été désactivé sur le tenant de recette utilisé pour les éditions.

Les 52 comparaisons avec COSTERA.html couvrent 26 écrans à 1440 et 390 pixels. Les 104 contrôles de la galerie, les 25 contrôles du portail authentifié et la restauration de la base et des fichiers sur une copie jetable ont réussi. Les contrôles physiques iPhone, iPad et Android et les validations de navigateurs non confirmées restent dans la matrice de recette. L'état détaillé est consigné dans recovered-live/ui-v1428/lot6/RECETTE.md. Aucun déploiement en production pour ce lot.


## V1.4.28 · Reprise TC-096 · 9 décembre 2026

Le diagnostic en lecture seule de la recette isolée a confirmé les deux calculs de TVA et leur point d'appel. Un candidat local basé sur le fichier mesuré du banc partage le calcul de la TVA, du HT, de la remise et du TTC entre la prévisualisation et les écritures simulées de devis et de facture. Il applique l'arrondi à la ligne déjà utilisé par l'éditeur. Les 12 tests PHP passent, y compris le rejet en calcul d'une remise fixe avant taxe sur un sous-total nul.

TC-096 reste ouvert. Le candidat doit être raccordé à une validation avant écriture, puis rejoué avec les formulaires, PDF et conversions. Le recalcul actuel intervient après la création de l'en-tête de facture et la mise à jour du statut. Le candidat demeure local. Détails dans recovered-live/ui-v1428/lot6/chaines/p0/REPRISE.md.


## V1.4.28 · TC-096 vérifié en recette · 9 décembre 2026

Le correctif a été installé sur la recette isolée après sauvegarde et vérification de la syntaxe PHP. Les devis et factures recalculent leurs totaux à partir des lignes et taxes enregistrées dans une transaction. Une remise fixe avant TVA sur un sous-total nul annule l’écriture et la numérotation. Le traitement conserve l’arrondi à la ligne de l’éditeur. Le montant arrondi est vérifié en base sur quatre pièces et dans les PDF de devis et facture.

Le rejeu couvre la création, la modification, les deux rejets de remise, les conversions de devis, les règlements et l’avoir. TC-096 est coché et la matrice atteint 98 sur 98 en recette. Les cas spécialisés de fusion, récurrence et conversions d’options n’ont pas été rejoués sur cette version. Les appareils de la matrice restent à vérifier. Les preuves sont dans recovered-live/ui-v1428/lot6/chaines/p0/VALIDATION.md. La production reste en attente.


## V1.4.28 · Contrôle avant déploiement général · 9 décembre 2026

Le propriétaire a demandé le déploiement général. Le relevé en lecture seule compare le code de production et celui du banc isolé. Il retrouve 69 divergences et 94 chemins présents uniquement en recette dans le périmètre étudié. Trente empreintes correspondent aux fichiers locaux de livraison, quatre au correctif TC-096 et un contrôleur est explicitement réservé à la recette. Il reste 128 écarts à rapprocher des sources et des installateurs avant de produire le paquet de livraison. La copie de recette ne constitue pas un paquet installable.

Les 98 scénarios restent cochés. Les essais physiques Safari iPhone et Chrome Android exigés par le dossier propriétaire ne disposent pas encore de résultats enregistrés. Le contrôle et les empreintes sont consignés localement dans recovered-live/ui-v1428/lot6/DEPLOIEMENT_GENERAL.md. Aucune bascule ou modification de production n’a été effectuée.


## V1.4.28 · Rapprochement avant déploiement général · 9 décembre 2026

Le rapprochement des 128 écarts initialement sans correspondance a reconnu 115 contenus locaux et 7 empreintes dans les journaux d’installation. Les 6 écarts restants ont été inspectés en lecture seule. Trois bibliothèques d’e-mail de production contiennent le modèle français, la mise en page et les images intégrées de Costera qui seraient perdus par copie directe de la recette. Deux vues comportent des ajouts tenant et la signature PDF doit encore être rapprochée. Dossier local recovered-live/ui-v1428/lot6/DEPLOIEMENT_GENERAL.md.

La confirmation du propriétaire autorise la préparation du déploiement. Le paquet final, sa revue et les preuves des essais physiques restent en attente. Aucune modification de production.


## V1.4.28 · Vérification du paquet général · 9 décembre 2026

Le propriétaire a confirmé le déploiement général. Le nouveau relevé en lecture seule confirme les 163 empreintes du comparatif. Il distingue 158 chemins candidats, quatre fichiers de production à conserver et un contrôleur de recette à exclure. Les hooks actuels du CRM de production enregistrent les langues prises en charge. Ceux de la recette enregistrent le journal de suppression ajouté au lot 6. Les routes diffèrent aussi. La livraison doit intégrer les ajouts dans la configuration de production, puis vérifier le paquet combiné avant bascule. Aucune modification en production.


## V1.4.28 · Assemblage du paquet candidat · 9 décembre 2026

Un paquet candidat de 159 fichiers a été assemblé dans le répertoire privé de recette. Les 118 vérifications de syntaxe PHP passent. Le paquet préserve les routes actuelles et conserve les bibliothèques de production de l’e-mail et de la signature PDF. Le fichier des hooks combine les langues prises en charge avec le journal des suppressions. Le contrôleur de test reste exclu. Le paquet assemblé doit encore être vérifié dans un environnement utilisant cette combinaison. Les essais physiques du dossier de recette restent à confirmer. Aucune modification de production. Voir recovered-live/ui-v1428/lot6/DEPLOIEMENT_GENERAL.md.


## V1.4.28 · Publication générale · 9 décembre 2026

Le propriétaire a autorisé la bascule générale. Le paquet final a réussi huit contrôles de connexion et d’accès aux écrans dans le clone isolé sur deux tenants fictifs. Les 159 fichiers du paquet ont été publiés sur le CRM partagé après sauvegarde du code concerné et de la base CRM principale. Les 159 empreintes serveur concordent. Les ressources publiques CSS et JavaScript de la nouvelle interface correspondent au paquet. L’accueil et les connexions administrateur et client sur Costera et BiiA ont passé le contrôle HTTP après publication.

La configuration de langues, les routes et bibliothèques d’e-mail et de signature PDF conservées de production restent en place. Aucun document de test n’a été créé en production. Les essais physiques iPhone et Android restent non exécutés. Les relevés privés figurent dans recovered-live/ui-v1428/lot6/DEPLOIEMENT_GENERAL.md.


## Comparaison visuelle du 14 décembre 2026

Le rapport local lot6/comparaison/audit.html annote 26 écrans aux largeurs 1440 et 390 px. Les 104 empreintes des images sources concordent et les 104 contrôles Chrome de la galerie ont réussi. Les 41 ressources CSS et JS Costera publiques de l’inventaire concordent avec la livraison. Priorités à examiner : widgets sous la ligne de flottaison, origine du document dans la fenêtre de facture et accès aux listes sur téléphone. Les images proviennent de la recette. Le rendu connecté actuel en production et les appareils physiques restent à vérifier. Aucun changement du CRM.


## Lot A · Tableau de bord · 14 décembre 2026

Première itération installée en recette isolée uniquement. Le service MariaDB du laboratoire a été relancé sans réinitialisation. La vue tenant du tableau de bord regroupe les documents en onglets, replie le guide sur petit écran, ajoute un pipeline pour les profils autorisés et propose le masquage et le déplacement des widgets dans ce navigateur. Des répartitions horizontales complètent les graphiques natifs.

Sur Atlas, Chrome a vérifié les profils administrateur et commercial, les onglets disponibles, le changement de période, le masquage, la réorganisation, la persistance après rechargement et la réinitialisation. Comparaisons locales maquette, avant et après dans recovered-live/ui-v1428/lotA/index.html. Le dossier lotA contient les sources et la vue assemblée. Repartir de la vue de recette actuelle pour la suite. La validation visuelle, le contrôle sur un second tenant, les appareils physiques et le déploiement restent ouverts. Aucune modification de production.


## Lot A · Clôture en recette · 14 décembre 2026

Les widgets de travail, contrats et tickets présentent des listes compactes inspirées de COSTERA.html. Le tableau d’origine s’ouvre sur demande avec ses données et contrôles. Le widget Plan et quotas présente les compteurs principaux et offre un détail dépliable des quotas du tenant. La vue est assemblée par lotA/build.py puis installée avec lotA/stage.py dans le laboratoire isolé.

Les 38 contrôles ciblés ont réussi sur les profils administrateur Atlas et Cèdre aux largeurs 1440 et 390 px. Les 14 valeurs de quota ont été rapprochées par tenant et format. Le tableau des contrats a été vérifié sur Atlas, où il est présent. Les cinq onglets de travail, les tableaux détaillés, le masquage des quotas, le chargement sans erreur et l’absence de débordement ont été vérifiés sur les deux tenants. La recette commerciale Atlas a contrôlé les interactions existantes. Les comparaisons sont dans recovered-live/ui-v1428/lotA/index.html. Les données, filtres natifs et liens de gestion expliquent les différences restantes dans les captures. Recette sur Chrome avec tailles d’écran simulées. La version du lot A reste en recette.


## Lot B · Navigation · 14 décembre 2026

Lot A validé par le propriétaire. Le lot B a été installé dans la recette Atlas et Cèdre. Les deux ressources du menu du lot 1 ont été mises à jour à partir de leurs empreintes vérifiées. Le menu reprend l’ordre des rubriques de COSTERA.html, le profil en pied de panneau, le style des sous-menus et le tiroir mobile. Les liens de modules autorisés figurent après le Centre d’aide. Le tiroir isole le fond, permet la navigation au clavier et rend le focus au bouton d’ouverture.

Les 22 contrôles Chrome ont réussi pour les administrateurs d’Atlas et Cèdre et le commercial Atlas. Ils couvrent les trois modes ordinateur et leur persistance, l’ouverture et la fermeture des sous-menus, les routes Clients et Centre d’aide, le profil, le focus mobile, les éléments réservés aux administrateurs et les largeurs de 320 à 1440 px. Les comparaisons et les tests cochés sont dans recovered-live/ui-v1428/lotB/index.html. Les tailles mobiles sont simulées. Le lot B est disponible en recette pour validation.


## Lot C · Facturation · 14 décembre 2026

Lot B validé par le propriétaire. Le lot C est installé en recette. L’éditeur de facture ouvre la numérotation et la récurrence en tête, puis présente le client, le devis d’origine et les dates. Le lien vers les devis réutilise la liste autorisée et la conversion native. La référence de commande reste facultative avec son aide. Les formulaires de devis et d’avoir reprennent les blocs principaux de la maquette dans leurs pages CRM. Le lot n’introduit aucun changement des règles de numérotation, de taxe ou de conversion.

La recette compte 32 contrôles Chrome à 1440 et 390 px sur Atlas et Cèdre et 18 contrôles de conversion par HTTP et lecture de la base isolée. Sur les deux tenants, une conversion fictive a créé une seule facture avec le client, les lignes, la TVA et les montants du devis. Le lien vers le devis et la référence de commande sont conservés. L’ouverture, l’annulation et la réouverture ne créent pas de facture supplémentaire. Les captures et la liste des vérifications sont dans recovered-live/ui-v1428/lotC/index.html. La taille mobile est simulée. Lot C prêt pour validation en recette.


## Lot D · Responsive · 14 décembre 2026

Lot C validé par le propriétaire. Le lot D est installé en recette. Les tableaux larges conservent leurs colonnes dans une zone de défilement accessible au clavier. Sur petit écran, la consigne de défilement s’affiche lorsque nécessaire, les actions restent visibles sans survol et un raccourci mène aux listes profondes. Les indicateurs sont plus compacts et les filtres de règlements sont en grille.

Les essais Chrome couvrent 37 ouvertures d’écran sur Atlas et Cèdre à cinq largeurs, de 320 à 1440 px. Les bons de livraison ont été contrôlés sur Atlas et leur refus d’accès sur Cèdre correspond aux droits de cet abonnement. Six interactions ciblées ont aussi réussi sur Atlas. La galerie avec les tests cochés est dans recovered-live/ui-v1428/lotD/index.html. Les tailles mobiles et tablette sont simulées. Le lot D reste en recette pour validation.


## Lot E · Portail client · 14 décembre 2026

Lot D validé par le propriétaire. Le lot E est installé en recette. Le portail reprend les cartes de services, les statuts de documents et les panneaux de COSTERA.html dans la navigation des contacts. Les deux thèmes utilisent toujours le moteur de logo du tenant. Les listes de devis et factures défilent à l’intérieur de la page sur mobile.

Les 43 contrôles ont réussi dans Chrome sur Atlas et Cèdre. Les tests vérifient les deux logos fictifs distincts, la conservation de leurs proportions, le repli sur le nom sans image, les permissions du contact, le refus d’accès aux devis pour le profil facturation, les listes, le profil, l’assistance et le menu mobile. Le thème Costera Suite a également été vérifié sur Cèdre, puis le thème initial de ce tenant a été rétabli. Les logos de test et leur desserte HTTP sont bornés au laboratoire isolé. Les comparaisons et les tests cochés sont dans recovered-live/ui-v1428/lotE/index.html. Le lot reste en recette pour validation visuelle. Les tailles mobiles sont simulées.


## Lot F · Audit final avant mise en production · 14 décembre 2026

Lot E validé par le propriétaire. Les lots A à E assemblés ont réussi 351 contrôles en recette sur Atlas et Cèdre, incluant les parcours du tableau de bord à l’éditeur de facture, les conversions en base sur des devis fictifs et le portail avec ses droits client. Les tests navigateur couvrent Chrome de 320 à 1440 px et les comparaisons avec COSTERA.html sont disponibles à 1440 et 390 px.

Le rejeu a trouvé puis corrigé la reconstruction du résumé des quotas quand un widget masqué est réaffiché après avoir quitté le tableau de bord. Le cas est couvert sur les deux tenants. Les 19 empreintes du candidat, y compris le menu du lot B intégré aux ressources du lot D, concordent avant et après le rejeu. Rapport et planches dans recovered-live/ui-v1428/lotF/index.html. Les appareils physiques restent à vérifier. Audit terminé en recette, publication applicative en production encore à autoriser.


## Publication des lots A à E après validation du lot F · 14 décembre 2026

Le propriétaire a validé le lot F et autorisé la diffusion générale. Les lots A à E sont publiés dans le CRM commun. Le thème utilisé en production est Costera Suite. Sur les 19 fichiers de recette, 15 s’appliquent à ce serveur. Les quatre vues du thème alternatif absent ont été écartées. La vue d’accueil du portail appelée par le thème et son dictionnaire sont inclus. Le menu B est intégré aux deux ressources du lot D. Aucun changement de données métier, de statut ou de logo de tenant.

La sauvegarde privée du code concerné et de la base CRM principale a été vérifiée avant remplacement. Les 15 empreintes et les dix contrôles syntaxiques PHP ont été revérifiés après publication, ainsi que la lecture des vues du portail par le serveur web. Aucun retour arrière déclenché. Cinq routes publiques ont répondu avant et après. Les cinq ressources statiques servies ont été vérifiées pour chaque accès actif. Les vues publiques ordinateur et mobile ont été contrôlées sans débordement. Certains accès affichent un blocage pour impayé, avec « 400 » dans le contenu malgré une réponse HTTP 200. Conserver les restrictions et distinguer le contenu du statut HTTP lors des contrôles.

Les 351 contrôles du lot F restent des résultats de recette. Après publication, 16 vues internes de recette ont été vérifiées avec les ressources publiques publiées et 40 contrôles du portail sous le thème Costera Suite ont réussi sur Atlas et Cèdre. Le script de vérification du tableau attend le focus clavier uniquement en cas de débordement. Les thèmes de recette ont été rétablis. Les sessions clients réelles et les téléphones physiques ne sont pas couverts. Le rapport local de 22 pages contient 17 comparaisons dans recovered-live/ui-v1428/deploiement-AE/output/pdf/. Conserver les traces et sauvegardes privées hors dépôt.


## Stabilité du premier affichage des tenants · 14 décembre 2026

Le propriétaire a autorisé la publication générale du correctif après recette et sauvegarde. Le cadre initial utilisait une marge de 230 px avant l’application tardive du menu Costera. Le mode du menu est désormais établi dès le début du corps de page. La barre supérieure, le profil, le guide et les formulaires de facture, devis et avoir sont organisés dès que leur balisage est disponible. Les calculs et les graphiques tributaires du CRM conservent leur initialisation différée. Préserver les protections contre une double initialisation dans les scripts externes. Lors d’une évolution du menu ou de la grille des documents, vérifier aussi les fragments intégrés aux vues. Les huit fichiers du correctif remplacent les empreintes antérieures pour les parties concernées des lots A à D.

Recette isolée sur Atlas et Cèdre, 290 contrôles réussis (38 + 22 + 32 + 192 et 6 contrôles de parcours). En complément, 24 mesures de navigation et rechargement sur le tableau de bord, les factures et leur éditeur à 1 440 et 390 px, dont 12 avec un retard artificiel de 1,5 seconde sur le script du menu. Le déplacement horizontal mesuré du cadre passe de 76 px sur ordinateur et 230 px sur mobile à 0 px. Ce contrôle ne mesure pas la durée de chargement des données ni tous les déplacements internes. Pour les captures de recette, le navigateur isolé doit autoriser les deux logos fictifs du lot E sur le domaine partagé du laboratoire. Le fichier local affichage/marques.cjs les fournit au banc de test.

Sauvegarde privée du code et de la base vérifiée. Huit fichiers publiés dans le CRM commun, contrôlés par empreinte, sans retour arrière. Les cinq routes publiques répondent en HTTP 200. Les huit vues publiques de connexion ont été contrôlées aux deux formats et les deux scripts vérifiés pour six tenants actifs. Les 24 mesures ont aussi réussi en recette avec les scripts téléchargés depuis la production. Aucun changement de données métier ni de logo en production. Les sessions privées de clients réels et les téléphones physiques ne sont pas couverts. Les contrôles du portail E sont ceux de la publication précédente. Rapport local de comparaison avec COSTERA.html dans recovered-live/ui-v1428/affichage/output/pdf/. Garder hors dépôt les captures, les PDF et les sauvegardes.


## Tableau de bord des tenants · 16 décembre 2026

Dans « Aperçu des documents », la vue Costera ne génère plus les trois cartes de montants des factures en attente, échues et payées ni leur séparateur. La condition côté serveur dans application/views/admin/dashboard/widgets/finance_overview.php suit celle du tableau de bord Costera. Les statuts, les liens et les autres indicateurs sont conservés. La vue classique, le tableau de bord hors tenant et les données de facturation restent inchangés.

Contrôlé avant et après sur Atlas et Cèdre en recette à 1 440 et 390 px, y compris après rechargement, avec ouverture de chaque onglet. Les totaux classiques et les indicateurs de la liste des factures sont présents. Un fichier publié après sauvegarde et vérification PHP. Empreinte de production identique à la recette et deux pages publiques de connexion en HTTP 200. Les écrans privés de production et les téléphones physiques n’ont pas été testés. Les captures locales dans recovered-live/ui-v1428/apercu-documents remplacent la comparaison de ce bloc dans le rapport du 14 décembre.


## Calendrier et actions rapides des tenants · 16 décembre 2026

Le tableau de bord Costera des tenants conserve FullCalendar, le flux natif, les filtres et le formulaire existant. Le mois commence le lundi, la grille est affichée en entier et un lien mène à l’agenda complet. Sur petit écran, toucher un compteur ouvre le détail de la journée. « Nouvel événement » est disponible dans les actions rapides et dans le calendrier lorsque le module calendrier est présent. Les vues classiques et la page Agenda n’ont pas été modifiées.

Une seule vue PHP publiée après sauvegarde, application/views/admin/dashboard/dashboard.php, empreinte abrégée e6143f3228eb. Contrôles de production sur le fichier et deux routes publiques. En recette sur Atlas et Cèdre, vérification du mois à 1 440, 390 et 320 px, des commandes de navigation, des filtres, des vues semaine et jour, du rechargement, du formulaire natif et de sa fermeture à 1 440 et 390 px. En simulation tactile à 390 px, vérification du détail de journée, du toucher sur la date et du raccourci. Aucun enregistrement soumis. Les comptes privés de production et les appareils physiques restent hors test.

La référence historique COSTERA_V1_4_28_HANDOFF_DEV/frontend/COSTERA.html était absente de cette copie. Ne pas affirmer une conformité exacte sans retrouver le fichier et refaire la comparaison. Le rapport local recovered-live/ui-v1428/calendrier/Comparaison-calendrier.html compare les écrans du CRM avant et après. Les captures et sauvegardes restent privées.


## Accès à la maquette · 16 décembre 2026

L’original interactif COSTERA_V1_4_28_HANDOFF_DEV/frontend/COSTERA.html est absent de la copie de travail. La recherche dans les fichiers locaux, les archives examinées et l’historique Git du site n’a pas permis de le restaurer. Empreinte SHA-256 relevée lors du comparatif du 14 décembre pour vérifier une éventuelle copie retrouvée — 6f6422bb7deeebfb5663fdcfb83253fd5ecaf188bc6d6c08ddbe3c4dcbab26c0.

Une consultation locale de cinq captures historiques est disponible à la racine du projet dans Costera-Apercu-maquette.html. Le calendrier est un agrandissement du tableau de bord en résolution réduite. La vue montre notamment des filtres par catégorie et un bouton Rappel, différences à vérifier avec le prototype dès sa récupération. Les six vues de la galerie, leur zoom et le lien vers le comparatif du CRM ont été testés sous Chrome en 1 440 et 390 px. Ne pas utiliser cette galerie comme source du prototype ni publier les captures. Aucune modification du CRM ou de la production pour cette recherche.


## Calendrier du tableau de bord et navigation · 16 décembre 2026

Le fichier interactif COSTERA_V1_4_28_HANDOFF_DEV/frontend/COSTERA.html est à nouveau disponible localement (SHA-256 commençant par 6f6422bb7dee). Utiliser cet original pour les comparaisons. Les captures historiques de dépannage ne sont plus nécessaires.

Vues communes aux espaces administrateurs des tenants publiées après sauvegarde privée et contrôle PHP. Empreintes SHA-256 identiques entre recette et production pour includes/aside.php (bb09c975d9ac) et dashboard/dashboard.php (7ebd761e84f7). Icônes de la maquette, modes de navigation, aide selon les droits, profil et logo du tenant. Calendrier du tableau de bord avec commandes par période, catégories déduites des liens et intitulés, liste tactile, rappel dans le formulaire existant, filtres avancés et accès à l’agenda complet. L’agenda autonome et la configuration de messagerie restent inchangés.

Dans recovered-live/ui-v1428/navigation-cal, conserver les sources, scripts de vérification et Comparaison-Costera.html localement. Chrome en recette Atlas et Cèdre, contrôles à 1440 et 390 px, calendrier à 320 px, en-tête jusqu’à 1920 px, navigation et formulaires, essai tactile simulé. Décembre sur cinq semaines et mai 2027 sur six semaines contrôlés sur Atlas. Formulaire de rappel testé sans notifications et soumission interceptée. Aucun événement enregistré, aucune notification envoyée. Le cas avec notification e-mail active et le rendu authentifié en production restent à vérifier. En production, contrôles de fichiers et HTTP 200 des deux pages de connexion.


## Tableau de bord et fenêtres du profil · 16 décembre 2026

La livraison profil-admin succède à navigation-cal. Modèle COSTERA.html conservé intact. Après sauvegarde privée et validation PHP, publication des vues communes aux tenants. Empreintes SHA-256 vérifiées à la relecture des fichiers en production, en recette et dans profil-admin/release (includes/header.php 2e2686e6dd34, includes/aside.php 659b3e6e53f2, dashboard/dashboard.php 1b1f4d14bba2). Repartir de cette livraison ou de sources en ligne vérifiées pour les retouches suivantes.

Bouton bleu de création rapide retiré de la barre des tenants. Actions rapides et nouvel événement conservés dans le tableau de bord. Menus du profil (en haut et dans la barre latérale), notifications, compteur, Todo, annonces et aide contextualisée sur les vues de navigation Costera. Paramètres conserve le lien direct. Le tableau de bord reprend la disposition de la maquette avec données et autorisations réelles, notice d’essai conditionnelle, autres statuts et widgets complémentaires dépliables. Les réglages personnalisés et le logo propre à chaque espace restent applicables.

Contrôles sur Atlas et Cèdre à 1440 et 390 px avec émulation tactile, contrôles de largeur de 320 à 1920 px, fenêtres, fermeture clavier, raccourcis, personnalisation, filtres, agenda et retour au profil depuis les factures. Comparatif local de 38 captures dans recovered-live/ui-v1428/profil-admin/Comparaison-dashboard.html. Aucun envoi, démarrage de compteur, changement de langue, suppression ni déconnexion testé de bout en bout. Pages de connexion en production vérifiées HTTP 200. Rendu authentifié contrôlé en recette uniquement.


## Analyse des quatre fenêtres de navigation · 16 décembre 2026

Maquette COSTERA.html (SHA-256 6f6422bb7dee) testée hors ligne en 1440 et 390 px. Notifications, Compteur des tâches, Mes Todo et Exprimez-vous s’ouvrent sur 342 px et se ferment par la croix, Échap et clic extérieur. Le quatrième bouton ouvre le formulaire d’annonce. Fermer efface le brouillon dans la maquette et Publier simule uniquement l’envoi. Le CRM charge les départements réels, vise tous les départements par défaut et propose le fil d’actualité à la place de l’avis technique. Toute vérification de la diffusion réelle reste à faire en environnement isolé.

Comparaison locale dans recovered-live/ui-v1428/profil-admin/Comparaison-4-fenetres.html, essais de référence dans audit-4.cjs et audit-4.json. Les captures CRM proviennent de la recette précédente. Analyse seule, aucune annonce envoyée, aucun changement applicatif ni déploiement.


## Reprise par un développeur · 23 décembre 2026

Le guide de reprise distingue le dépôt de la vitrine, la copie CRM de recette à obtenir et la maquette de référence. Le paquet local de transmission inclut le skill et ses références, son script public et les empreintes de contrôle. Exclure systématiquement le répertoire privé et les documents d’accès. Sur un nouveau poste, prévoir des droits nominatifs et un environnement de recette isolé.

Les empreintes locales de COSTERA.html et des trois vues de profil-admin/release correspondent aux références du 16 décembre. Cette préparation documentaire ne valide ni le serveur actuel ni les accès. Aucun déploiement ni envoi à un tiers.
