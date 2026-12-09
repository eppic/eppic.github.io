---
title: Projekte
summary: Diese Seite hier – meine Projekte, gebaut mit Astro, Tailwind CSS und Motion.
logo: ./logo.svg
screenshots:
  - src: ./screenshots/1.png
    caption: Startseite mit Profil und Projektliste, sortierbar nach Empfohlen, Neueste und A–Z.
  - src: ./screenshots/2.png
    caption: Projektseite mit Beschreibung, Technologien, Team und Screenshots.
  - src: ./screenshots/3.png
    caption: Startseite am Handy im Dark Mode.
  - src: ./screenshots/4.png
    caption: Projektseite am Handy im Dark Mode.
url: https://eppic.github.io
github: https://github.com/eppic/eppic.github.io
other: true
aiGenerated: true
tech:
  - Astro
  - TypeScript
  - Tailwind CSS
  - Motion
date: 2026-10-15
---

Die Seite **Projekte** selbst. Gebaut mit **Astro** als rein statische Seite und automatisch über **GitHub Actions** auf **GitHub Pages** veröffentlicht.

## Funktionen

- **Projekte als Markdown:** Jedes Projekt ist ein eigener Ordner mit `index.md`, Logo und Screenshots. Astro prüft die Daten über ein Schema und erzeugt daraus die Liste und die Projektseiten.
- **Sortierung:** Die Liste lässt sich nach Empfohlen, Neueste und A–Z sortieren, mit einer kleinen Animation beim Umsortieren.
- **Animationen:** Inhalte werden mit **Motion** beim Scrollen sanft eingeblendet. Zwischen den Seiten sorgen View Transitions dafür, dass Logo und Titel in die Projektseite übergehen. Wer reduzierte Bewegung eingestellt hat, bekommt keine Animationen.
- **Dark Mode:** Folgt automatisch der Systemeinstellung.
