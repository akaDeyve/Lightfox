<p align="center">
  <img src="public/icons/icon.svg" width="120" alt="Lightfox-Logo: ein Fuchs mit Glühbirne">
</p>

<h1 align="center">Lightfox</h1>

<p align="center"><a href="README.md">English</a> · <b>Deutsch</b></p>

## Techstack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Firefox 142+](https://img.shields.io/badge/Firefox-142%2B-FF7139?logo=firefoxbrowser&logoColor=white)
![Manifest V3](https://img.shields.io/badge/manifest-v3-blue)
![esbuild](https://img.shields.io/badge/esbuild-FFCF00?logo=esbuild&logoColor=black)
![axe-core](https://img.shields.io/badge/axe--core-4-663399)
![web-vitals](https://img.shields.io/badge/web--vitals-6-0CCE6B)

## Version

**0.1.1** (early alpha) · [Changelog](CHANGELOG.md)

## Beschreibung

Audits im Stil von Lighthouse, direkt in Firefox. Ein Klick lädt die Seite ohne Cache neu, misst den
frischen Ladevorgang und zeigt Scores (0–100) für Performance, Barrierefreiheit und Best Practices,
mit aufklappbaren Befunden und JSON-Export. Die Oberfläche gibt es auf Deutsch und Englisch.

**Datenschutz:** keine Datenerhebung und keine Netzwerkanfragen außer dem Neuladen der Seite.

Bauen und starten: `npm install`, danach öffnet `npm start` Firefox mit der Extension.

Lizenz: [MIT](LICENSE)

## Screenshots

<p align="center">
  <img src="docs/screenshot.png" width="400" alt="Lightfox-Popup mit einem Audit von new.drupal.org: Gesamt 95">
  <br><sub>Audit der Drupal-CMS-Seite (englische Ansicht)</sub>
</p>

## Codestruktur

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
