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
- content/posts/*.md: Blog-Eintraege (Feld tags fuer [Klammer]-Tags)
- content/projekte/*.md: Projekte als Geraete-Eintraege
- content/about.md: Ueber-mich-Seite

Frontmatter-Beispiel fuer ein Projekt:

```yaml
---
title: Mac SE/30 Pi-Umbau
description: Defekter Compact Mac wird zum Pi-Rechner, die originale 9-Zoll-Roehre bleibt.
status: AKTIV
repo: https://github.com/Jakobgab/...
---
```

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

Rev A: Grundgeruest. Wird laufend ausgebaut.
