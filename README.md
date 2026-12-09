# Phosphor

Handgebautes Hugo-Theme in Phosphor-Aesthetik: Loetlack-Dunkelgruen, Phosphor-Amber als Signaturfarbe, Monospace-Beschriftung wie auf Frontplatten, Serif-Fliesstext wie in alten Hardware-Handbuechern, Doppellinien, Typenschild-Footer, dezentes Punktraster.

Ohne JavaScript, ohne Webfonts, ein einzelnes CSS-File, druckbar als Datenblatt.

Im Einsatz auf: https://jakobgab.github.io/

## Installation

```powershell
cd dein-blog
git submodule add https://github.com/Jakobgab/phosphor.git themes/phosphor
```

hugo.toml:

```toml
theme = "phosphor"

[params]
  author = "Jakob Gabriel"
  footer_note = "REV A"
  description = "Jakob Gabriel, Hardware- und Embedded-Projekte"

[[menus.main]]
  name = "Blog"
  pageRef = "/posts"
  weight = 10

[[menus.main]]
  name = "Projekte"
  pageRef = "/projekte"
  weight = 20

[[menus.main]]
  name = "Ueber"
  pageRef = "/about"
  weight = 30
```

## Content-Struktur

- content/_index.md: Intro auf der Startseite
- content/posts/*.md: Blog-Eintraege (Feld tags fuer [Klammer]-Tags, verlinkt auf /tags/<tag>/)
- content/projekte/*.md: Projekte als Geraete-Eintraege
- content/about.md: Ueber-mich-Seite
- Archetypes: hugo new posts/<slug>.md und hugo new projekte/<slug>.md liefern passende Frontmatter-Gerueste

Frontmatter-Beispiel fuer ein Projekt:

```yaml
---
title: Mac SE/30 Pi-Umbau
description: Defekter Compact Mac wird zum Pi-Rechner, die originale 9-Zoll-Roehre bleibt.
status: AKTIV
repo: https://github.com/Jakobgab/...
---
```

Frontmatter-Zusaetze fuer mehrteilige Posts und Link-Previews:

```yaml
series: Raspintosh   # zeigt SERIE + Teil unter der Meta-Zeile
part: 1              # optionale Teil-Nummer
image: /img/raspintosh/cover.jpg   # og:image fuer Reddit/Foren-Preview
```

## Medien & Konventionen

Bild mit Bildunterschrift (rohes HTML im Markdown):

```html
<figure>
  <img src="/img/<projekt>/bild.jpg" alt="Beschreibung">
  <figcaption>Text. Foto: <a href="...">Quelle</a></figcaption>
</figure>
```

Warnhinweis (z.B. CRT-Hochspannung):

```html
<aside class="warn">
  Vor dem Oeffnen die Anode entladen.
</aside>
```

Video (selbst gehostet, bewusst kein YouTube-Embed):

```html
<video src="/img/<projekt>/clip.mp4" controls preload="metadata"></video>
```

Syntax-Highlighting (Chroma): bewusst 1-Bit monochrom, keine Token-Farben.

Fussnoten: Goldmark-Fussnoten-Syntax (`Text[^1]` / `[^1]: ...`), Styling liegt im Theme.

Bilder-Strategie: static/img/ ist simpel, aber ohne Bildverarbeitung (keine Thumbnails/srcset). Fuer Bildverarbeitung: Page Bundles (content/posts/<post>/index.md + Bilder daneben) und resources.Get + resize.

## Farbparadigma

| Rolle | Farbe |
|---|---|
| Hintergrund (Loetlack) | #0e1512 |
| Flaeche erhoeht | #141d19 |
| Text (warmes Off-White) | #e9e2d2 |
| Text gedimmt | #97907e |
| Linien | #2c3731 |
| Phosphor-Amber | #ffb000 |
| Kupfer | #c98a5b |

## Status

Rev B: Medien & Konventionen ergaenzt (figure/figcaption, video, warn-box, fussnoten, chroma-wrapper, og-meta, archetypes, pager, tag-links).

Rev A: Grundgeruest. Wird laufend ausgebaut.
