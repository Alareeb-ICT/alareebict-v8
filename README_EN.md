# AlareebICT — V8 developer handoff

## Delivery objective

Deploy this V8 interface to a separate staging URL, let the project owner review it, implement feedback, then prepare and release to the official website only after approval. This is the same V8 design and content, organized into editable files. No production domain, DNS or company hosting has been changed by this delivery.

`preview.alareebict.com` is a suggested staging hostname, not a provisioned address. The development team chooses and configures the actual environment.

## Run and deploy for review

The deployable document root is `public/`. It contains plain HTML, CSS, classic JavaScript and local images. There is no package installation, build command, backend, database or external JavaScript runtime dependency.

For local review, if Python 3 is available, run from the package root:

```bash
python3 -m http.server 8080 --bind 127.0.0.1 --directory public
```

Open `http://127.0.0.1:8080/`. This is a local preview command, not a production hosting recommendation.

Publish the contents of `public/` to your staging document root. Do not deploy the handoff documentation. Keep all asset directories intact. Relative asset references also support a subdirectory, provided its URL ends with `/`.

`data.js` must load before `app.js`; both are deferred classic scripts. Do not change either to a module without adapting the shared lexical bindings. JavaScript is required to render the interface. There are no dynamic imports or `fetch` calls.

## Editable files

| File | Purpose |
|---|---|
| `public/index.html` | Document shell, initial metadata, staging indexing directive |
| `public/assets/css/styles.css` | Exact V8 styles with original background images extracted to files |
| `public/assets/js/data.js` | Reviewed Arabic/English copy, case studies, product data and local asset paths |
| `public/assets/js/app.js` | Rendering, routing, interactions, contact and booking links |
| `public/assets/images/` | 30 original images/logos; bytes preserved from V8 |
| `ROUTES.csv` | 42 localized review routes |
| `ASSET_MANIFEST.json` | Asset hashes and source HTML hash |
| `TEAM_MESSAGE_EN.txt` | Ready-to-send English message to Rifat and Abdulmajeed covering the test URL, review, approval and later production move |

### Content constants

- `ASSETS`: asset references and service/case/platform identifiers.
- `COPY`: primary bilingual page and service content.
- `CASECOPY`: bilingual client case studies.
- `UI`: bilingual interface text and accessible names.
- `PRODUCTCOPY`: bilingual platform descriptions.
- `FACEBOOK_URL`: user-confirmed Facebook destination.

`BOOK`, `PHONE`, X and LinkedIn destinations are in `app.js`. Review changes to contact details with the project owner.

## Current functionality and limits

There are 21 views per language: six main pages, four service detail pages, nine client experiences and two platform detail pages. Routes use fragments such as `#/ar/`, `#/en/services` and `#/ar/contact`. No server rewrites are needed for these staging routes.

The interface supports Arabic RTL, English LTR, language switching on the current view and a mobile menu. Language preference is stored in localStorage when allowed. The interest selector shows a related service; it does not submit a lead, pass interest to the booking site or create a booking. Its selection is kept in memory until a reload.

Booking buttons open `https://www.alareebict.com/appointment/4`. Phone links use `tel:+966556546652`. There is no new booking backend, CRM connection, lead-submission form, CMS or admin panel in this package. No analytics tags are included. Existing platform and social destinations remain external links.

Preserve the approved Arabic company name, “الأريب الدولية لتقنية المعلومات”, and exact English brand “AlareebICT”. The location is “الخبر، المنطقة الشرقية” / “Al Khobar, Eastern Province”. Preserve the four services, approved 2027 identity and original client logos, including both cooperative/OSOUL Poultry logos. Client naming uses “Scrub Valley”.

## Staging configuration

The staging HTML includes `noindex, nofollow`. The team should restrict the review environment through hosting access controls when review-only access is needed. A noindex directive controls search indexing; it does not prevent people with the URL from visiting. Never implement a real access password in client-side JavaScript.

If a publicly accessible staging page relies on noindex, do not simultaneously block crawler access with a blanket robots.txt rule: the crawler must be able to read noindex. No blocking robots.txt file is included. See [1] and [2].

## Review and approved production transition

1. Review all routes in both languages, mobile and desktop layout, long headings, original logos, navigation, language switching, social links and booking destinations.
2. Resolve feedback and identify the exact approved code revision.
3. Assess the current official site's stack and existing services. No CMS/framework/hosting assumption has been made in this package.
4. Preserve the current appointment endpoint `/appointment/4` or implement an approved replacement before switching the official website. A blanket replacement with static files could remove that existing service.
5. Resolve existing absolute links to the official root, `/n-lryb` and `/njht-lryb`. Keep valid endpoints or update links/redirects deliberately.
6. For the production marketing website, implement suitable real page URLs, language metadata and per-page SEO. The prototype's hash routing is useful for staging, but Google recommends History API routes rather than fragments for separate page content. See [3]. Missing views currently show an in-app error screen, not an HTTP 404 response; production routing should supply suitable statuses.
7. Review the staging noindex meta tag and any server-side X-Robots-Tag rule; remove review-only indexing blocks from approved public production pages. Apply production access and indexing policy deliberately.
8. Retain the previous production release for rollback. Release only after the owner's approval and verify key pages and the existing booking service on the official URL.

## Provenance

Prepared from the delivered V8 HTML on 2026-12-08. Extraction validation confirms unchanged application logic, bilingual data, original image bytes and CSS after reversing file references. JavaScript syntax checks passed. The staging metadata is the only intentional document-level behavior change. Source and image hashes are in `ASSET_MANIFEST.json`.

## Primary references

[1] https://developers.google.com/search/docs/crawling-indexing/block-indexing

[2] https://developers.google.com/search/docs/crawling-indexing/control-what-you-share

[3] https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
