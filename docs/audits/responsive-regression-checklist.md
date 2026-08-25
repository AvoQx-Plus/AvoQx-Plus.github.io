# Responsive, Link, and Public-Asset Regression Checklist — AvoQx Plus

**Site tested:** https://avoqx-plus.github.io/
**Related issue:** Closes #5
**Tester:** Pasindu
**Reviewer:** Januda

## Objective

A repeatable regression checklist covering responsive layout, navigation, links, and public assets (favicon, manifest, robots.txt, sitemap, 404 page) for the AvoQx Plus website.

## Test Matrix

| Viewport | Target Width | Device Used | Header/Nav | Text/Overflow | Buttons & Links | Console Errors |
|---|---|---|---|---|---|---|
| Mobile S | ~360px (tested at 320px) | Mobile S preset | ✅ Pass | ✅ Pass | ✅ Pass | ✅ None |
| Mobile M | ~390px | iPhone 12 Pro (390px exact) | ✅ Pass | ✅ Pass | ✅ Pass | ✅ None |
| Tablet | ~768px | iPad Mini (768px exact) | ✅ Pass | ✅ Pass | ✅ Pass | ✅ None |
| Desktop | ~1440px | Full browser window | ✅ Pass | ✅ Pass | ✅ Pass | ✅ None |

## Header & Navigation Behavior

- **Mobile / Tablet (360–768px):** Hamburger menu (☰) icon used. Menu opens correctly, all items visible (About, Capabilities, VerifiAI, Team, Roadmap, Start a conversation). No overflow.
- **Desktop (1440px):** Full horizontal navigation bar displayed (no hamburger). All items clearly visible and clickable.

## Text Readability & Overflow

- No text cut-off or horizontal overflow observed at any of the four tested viewports.
- Font sizes scale appropriately between mobile and desktop layouts.

## Buttons, Internal Anchors & External Links

| Element | Behavior | Result |
|---|---|---|
| Nav links (About, Capabilities, VerifiAI, Team, Roadmap) | Smooth scroll to in-page sections | ✅ Pass |
| "Start a conversation" button | Scrolls to Contact section | ✅ Pass |
| "Explore VerifiAI" button | Scrolls to VerifiAI project section | ✅ Pass |
| "View development path" button | Scrolls to Development Timeline section | ✅ Pass |
| Footer links (About, Projects, Team, Contact) | Working, scroll to correct sections | ✅ Pass |
| Footer "GitHub organisation" (external) | Navigates to github.com/AvoQx-Plus | ✅ Pass |
| Footer "Website source" (external) | Working | ✅ Pass |
| Contact section "Visit AvoQx Plus on GitHub" | Navigates to github.com/AvoQx-Plus | ✅ Pass |
| 404 page "Return to the portfolio" button | Navigates back to home page | ✅ Pass |

**Every listed internal navigation link was checked. No broken internal links found.**

## Images, Favicon, Manifest, Robots, Sitemap, 404 Page

| Asset | URL | Result |
|---|---|---|
| Images (site-wide) | — | ✅ No broken images found across any tested viewport |
| Favicon | `/favicon.ico` | ❌ Returns 404 (see Defect #1) |
| Manifest | `/manifest.json` | ❌ Returns 404 (see Defect #2) |
| Robots.txt | `/robots.txt` | ✅ Loads correctly, valid content, references sitemap |
| Sitemap | `/sitemap.xml` | ✅ Loads correctly, valid XML, lists homepage URL |
| 404 Page | Any non-existent route | ✅ Custom branded 404 page ("Signal Not Found") with working "Return to the portfolio" button |

## Browser Console Errors

No console errors or warnings were observed on the home page across any of the four tested viewports (320px, 390px, 768px, 1440px).

## Confirmed Defects

### Defect #1 — favicon.ico returns 404
- **Viewport:** All (asset-level issue, not viewport-specific)
- **Expected behavior:** `https://avoqx-plus.github.io/favicon.ico` should load a valid icon file.
- **Actual behavior:** Navigating directly to the URL returns a 404 Not Found page.
- **Evidence:** Screenshot `01-favicon-404.png` (sanitized, no private data)
- **Note:** The browser tab still displays an "A" icon, suggesting the site references a favicon via a different path/format (e.g. an SVG or PNG linked in the HTML `<head>`) rather than the conventional `/favicon.ico`.

### Defect #2 — manifest.json returns 404
- **Viewport:** All (asset-level issue, not viewport-specific)
- **Expected behavior:** `https://avoqx-plus.github.io/manifest.json` should return valid PWA manifest JSON.
- **Actual behavior:** Navigating directly to the URL returns a 404 Not Found page.
- **Evidence:** Screenshot `02-manifest-404.png` (sanitized, no private data)

## Suggestions

None identified during this test cycle.

## Test Environment

- Browser: Chrome (DevTools responsive device emulation)
- Date tested: 25 August 2026
- Method: Chrome DevTools device toolbar with device presets closest to target widths (Mobile S/320px, iPhone 12 Pro/390px, iPad Mini/768px) and full browser window for 1440px desktop testing.

## Reproducible Steps (for both defects)

1. Navigate to `https://avoqx-plus.github.io/favicon.ico` (or `/manifest.json`)
2. Observe the custom 404 page is returned instead of the expected asset
3. Confirmed on desktop viewport; asset paths are not viewport-dependent so this affects all screen sizes
