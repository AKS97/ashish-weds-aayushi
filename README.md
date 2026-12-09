# Ashish weds Aayushi · Royal Lotus

A third invitation combining the palace entrance and traditional details of the royal version with peach paper, pink lotuses, framed couple photographs and wish lanterns. Both original websites remain in their original locations.

## Open the invitation

Open **Ashish-Aayushi-Royal-Lotus.html** in a browser. It includes the monogram, original decorative artwork, styles, scripts and your supplied **Tainu Leke** soundtrack. No installation or server is needed. Google Fonts loads when online; local font fallbacks work offline.

The music begins when a guest opens the invitation, at 50% volume. The top bar provides pause/play. It pauses while the page is hidden.

The `dist/` folder is the editable website for hosting. Open `dist/index.html` to preview it with its companion files. The standalone HTML and the hosted folder offer the same experience.

## Wedding details

Wedding details are maintained in **dist/config.js**. The couple and resort details come from the royal invitation; the four functions and illustrations follow your 15 November update.

- Couple: **Ashish weds Aayushi**; the opening screen and main hero use **Er. Ashish weds Dr. Aayushi**. City: **Luckhnow**; timezone: **Asia/Kolkata**.
- Groom’s parents: **S/o SMT Beena & SH Lokendra Pal Singh**, displayed below Ashish’s name in the couple section.
- Bride’s parents: **D/o SMT Neeta & SH Anuj Singh**, displayed below Aayushi’s name in the couple section.
- **HALDI HUNGAMA — Hues of Sunshine** — **Monday, 08/02/2027**, **9 AM**, **Liquid (Poolside Banquet)**.
- **THE GREEN GALA — Mehendi Mosaic** — **Monday, 08/02/2027**, **1 PM**, **Liquid (Poolside Banquet)**.
- **GLITTER AND GROVES — Sitaron ki Mehefil** — **Monday, 08/02/2027**, **7:30 PM**, **Golden Colosseum 4**.
- **SHAGANA DI SHAAM** — **Tuesday, 09/02/2027**, **7:00 PM**, **Golden Oak (Front Lawn)**.
- Resort: **Golden Blossom Imperial Resorts**.
- Directions: https://maps.app.goo.gl/TrByfiT13atFGGMi6

The confirmed dates are 8 February 2027 for the first three functions and 9 February 2027 for SHAGANA DI SHAAM. The main wedding countdown is set to 7 PM IST on 9 February 2027. Your supplied venue photograph replaces the illustrated map placeholder and opens the supplied resort pin when clicked. It appears to the left of the venue details on desktop and above the name and directions on phones. Calendar locations include the function room/lawn and resort name.

## Guest controls

- Royal double-door entrance with the supplied monogram. Lord Ganesha stays visible on short phone screens; the opening card scrolls vertically when needed.
- English / हिंदी toggle on the entrance and top bar.
- Live countdown to `2027-02-09T19:00:00+05:30`.
- Function cards show the celebration details and artwork. Directions and the calendar download for all four celebrations are available in the main venue section. No end times are invented.
- Your four supplied illustrations appear alongside their matching event details; the standalone HTML embeds all four. Their paths and the exact event names, subtitles, times and locations are editable in `dist/config.js`.
- Share invitation, copy link and browser print / Save as PDF.
- Wish lanterns rise automatically the first time roughly half of the closing keepsake photo is visible, once per page visit: three on phones (up to 700px wide), five on larger screens, with a gentle stagger. The release button uses the same responsive count and remains available for more wishes; a manual release also counts as the first reveal. Automatic lanterns are skipped for reduced motion. Soft petals and a scroll-following paper plane also respect motion preferences.
- Your supplied keepsake photo replaces the closing illustration above “Release a Wish Lantern”; its full frame is included in both exports.
- The couple section uses your 9 December 2026 bride and groom photographs, framed inside the gold arches. Display framing preserves Ashish’s turban and Aayushi’s red-and-green outfit; the original JPEG files are copied without alteration.
- A URL ending in `#bride` uses bride-side family wording and name order; `#groom` switches back. Navigation retains the active family side.

For both family-side links, the English blessings section reads “With the blessings of our families, a beautiful forever begins...” and the formal invitation reads *Together with our families, we warmly invite you to celebrate the beginning of our forever*. The R.S.V.P. section has been removed from both editions. Your approved Hindi wording is maintained in `dist/config.js` under `translations.hi`; the language control switches paired names, honorifics, parents, family wording, city, resort, event names, subtitles, Monday and function locations. Calendar text follows the selected language. Your supplied groom and bride photographs appear in The Couple section, framed for the page while preserving the original image files. Your supplied keepsake photo appears in the closing section. The gallery and film control stay hidden until those assets are configured.

## Edit and rebuild

Wedding data and media settings: `dist/config.js`. Translations: `dist/i18n.js`. Core behavior: `dist/app.js`. Combined styling: `dist/design.css`. Paper plane, wish lanterns and cursor glow: `dist/extras.js` and `dist/extras.css`.

After editing files in `dist/`, run:

```text
node build-standalone.mjs
```

This refreshes the standalone HTML. It does not change the editable `dist/` files. `compose.mjs` is an archival assembly helper for the initial combination; running it again rebuilds core files from the two originals and overwrites later manual edits to those core files.

## Additional Aayushi-first edition

**Aayushi-Ashish-Royal-Lotus.html** and **aayushi-ashish-royal-lotus-website.zip** are separate exports with Aayushi's name first. The opening screen and hero read **Dr. Aayushi weds Er. Ashish**; other paired names read **Aayushi weds Ashish**. The portrait cards are reordered together with the matching photos, roles and parents. The original Ashish-first exports stay available.

After rebuilding the original source, regenerate this edition from the project folder:

```powershell
node build-bride-first.mjs
node build-standalone.mjs bride-first/dist Aayushi-Ashish-Royal-Lotus.html
./package.ps1 -DeployDirectory bride-first/dist -ArchiveName aayushi-ashish-royal-lotus-website.zip -ReadmeFile bride-first/README.md
```

The generated deployable website is in `bride-first/dist/`. Its default order stays bride-first when reloading a section link. Explicit `#bride` and `#groom` links remain supported.

## Host the website

The website is static. Upload the contents of `dist/` to any static host, including Netlify or GitHub Pages. The downloadable ZIP has those deployable files at its root; extract it before uploading. No build command is needed. Preserve `.nojekyll` on GitHub Pages.

A private Site has been registered, but publication has not completed because the source repository connection stalled. The standalone HTML and ZIP are ready for local use or another static host. The Site ID is preserved in `.openai/hosting.json` for a later publication attempt. For a final social preview, set the verified live HTTPS URL in `dist/config.js` (`siteUrl`) and update the canonical, `og:url` and `og:image` tags in `dist/index.html` before sharing. Use an absolute HTTPS image URL for `assets/social-preview.png`. Social crawlers do not run the page's JavaScript.
