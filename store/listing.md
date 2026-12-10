# AMO listing – Lightfox

Copy these into the fields on addons.mozilla.org (Developer Hub → Edit Product Page).

| Field | Value |
| --- | --- |
| Name | `Lightfox – Page Audits` |
| Add-on URL (slug) | `lightfox-audit` (`lightfox` is taken by an old theme) |
| Categories | Web Development |
| Homepage | https://github.com/akaDeyve/lightfox |
| Support site | https://github.com/akaDeyve/lightfox/issues |
| License | MIT |
| Privacy policy | not needed: no data is collected or sent (`data_collection_permissions: none`) |
| Source code | required (minified bundles), see [reviewer-notes.md](reviewer-notes.md) |
| Experimental | yes, while the version is an early alpha (AMO shows an "experimental" badge) |

## English (en-US)

### Summary (max. 250 characters)

Audit the current page right in Firefox: performance, accessibility (axe-core) and best
practices, each with a 0–100 score and expandable findings. Measured on a fresh, uncached
reload in your real browser.

### Description

Lightfox brings Lighthouse-style page audits to Firefox. Click the toolbar button: Lightfox
reloads the page without cache, measures that fresh load in your real Firefox and shows a score
from 0 to 100 per category, plus the findings behind it.

**Performance:** time to first byte, Largest Contentful Paint, load time, transferred bytes,
number of resources, DOM size

**Accessibility:** axe-core rules for WCAG 2.0–2.2 A/AA and best practices, with impact, the
affected elements and links to the rule documentation

**Best practices:** HTTPS, mixed content, meta viewport, standards mode, charset, obsolete HTML,
rel=noopener, modern image formats, image aspect ratios, HTTP/2+

• Overall score: performance 40 %, accessibility 40 %, best practices 20 %
• JSON export of the full report
• English and German interface, light and dark theme

**Early alpha:** the core works, rough edges remain. Feedback and bug reports are welcome on
GitHub.

**Privacy:** no data collection, no network requests of its own. Scripts are injected into a
page only when you start an audit.

Open source (MIT): https://github.com/akaDeyve/lightfox

## Deutsch (de)

### Zusammenfassung (max. 250 Zeichen)

Audit der aktuellen Seite direkt in Firefox: Performance, Barrierefreiheit (axe-core) und
Best Practices, je mit Score 0–100 und aufklappbaren Befunden. Gemessen bei einem frischen
Neuladen ohne Cache in deinem echten Browser.

### Beschreibung

Lightfox bringt Seiten-Audits im Stil von Lighthouse nach Firefox. Ein Klick auf das
Toolbar-Icon: Lightfox lädt die Seite ohne Cache neu, misst diesen frischen Ladevorgang in
deinem echten Firefox und zeigt pro Kategorie einen Score von 0 bis 100 samt der Befunde
dahinter.

**Performance:** Time to First Byte, Largest Contentful Paint, Ladezeit, übertragene Bytes,
Anzahl Ressourcen, DOM-Größe

**Barrierefreiheit:** axe-core-Regeln für WCAG 2.0–2.2 A/AA und Best Practices, mit
Schweregrad, betroffenen Elementen und Links zur Regel-Doku

**Best Practices:** HTTPS, Mixed Content, Meta-Viewport, Standards-Modus, Zeichensatz, veraltetes
HTML, rel=noopener, moderne Bildformate, Bild-Seitenverhältnisse, HTTP/2+

• Gesamtscore: Performance 40 %, Barrierefreiheit 40 %, Best Practices 20 %
• JSON-Export des kompletten Reports
• Oberfläche auf Deutsch und Englisch, helles und dunkles Theme

**Early Alpha:** Der Kern funktioniert, raue Kanten gibt es noch. Feedback und Bug-Reports gern
auf GitHub.

**Datenschutz:** keine Datenerhebung, keine eigenen Netzwerkanfragen. Skripte werden nur in eine
Seite injiziert, wenn du ein Audit startest.

Open Source (MIT): https://github.com/akaDeyve/lightfox

## Screenshots

AMO shows screenshots at 1280×800 (min. 1000×750).

1. Popup with scores on a real page (`docs/screenshot.png` is the popup alone; for AMO take
   one with the page visible behind it)
2. Expanded accessibility findings
3. Dark theme
