<p align="center">
  <img src="public/icons/icon.svg" width="120" alt="Lightfox logo: a fox with a lightbulb">
</p>

<h1 align="center">Lightfox</h1>

<p align="center"><b>English</b> · <a href="README.de.md">Deutsch</a></p>

## Tech stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Firefox 142+](https://img.shields.io/badge/Firefox-142%2B-FF7139?logo=firefoxbrowser&logoColor=white)
![Manifest V3](https://img.shields.io/badge/manifest-v3-blue)
![esbuild](https://img.shields.io/badge/esbuild-FFCF00?logo=esbuild&logoColor=black)
![axe-core](https://img.shields.io/badge/axe--core-4-663399)
![web-vitals](https://img.shields.io/badge/web--vitals-6-0CCE6B)

## Version

**0.1.1** (early alpha) · [Changelog](CHANGELOG.md)

## Description

Lighthouse-style audits, native to Firefox. One click reloads the page without cache, measures the
fresh load and shows scores (0–100) for performance, accessibility and best practices, with
expandable findings and JSON export. The UI is available in English and German.

**Privacy:** no data collection and no network requests besides the page reload.

Build and start: `npm install`, then `npm start` opens Firefox with the extension.

License: [MIT](LICENSE)

## Screenshots

<p align="center">
  <img src="docs/screenshot.png" width="400" alt="Lightfox popup with an audit of new.drupal.org: overall 95">
  <br><sub>Audit of the Drupal CMS page</sub>
</p>

## Code structure

```mermaid
flowchart LR
    popup["src/popup/<br/>main.ts · render.ts"] -->|GET_REPORT| bg["src/background/main.ts<br/>reload, injection, cache"]
    bg --> scoring["scoring.ts<br/>+ audit-config.ts"]
    bg -->|inject| content["src/content/main.ts"]
    content --> perf["perf.ts<br/>web-vitals"]
    content --> axe["axe-runner.ts<br/>axe-core"]
    content --> bp["best-practices.ts"]
    shared["src/shared/<br/>types · i18n · format"] -.-> popup
    shared -.-> bg
    shared -.-> content
```
