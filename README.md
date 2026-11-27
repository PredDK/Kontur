# Kontur

Et vektortegneprogram, der kører i browseren – til logoer, illustrationer, skilte og skærelinjer.
Hele programmet ligger i én fil, `index.html`, og kræver ingen installation.

## Det kan programmet

- **Tegning:** pen med Bézier-kurver, blyant, linje, rektangel, ellipse, polygon/stjerne, tekst (flere linjer, tekst på sti og tekst i form, der ombrydes automatisk)
- **Redigering:** direkte markering af ankerpunkter, runde hjørner (ens eller enkeltvis), saks, saml stier, forenkl sti, rotation, spejling
- **Stifinder:** forén, minus forreste, skæringspunkt, udelad overlap, forskyd sti, streg → kontur, tekst → konturer, beskæringsmaske
- **Billeder:** placér PNG/JPG, brug dem som sporingsskabelon, eller auto-spor dem til vektorer
- **Præcision:** mm/cm/pt/px, tegneområde (A5–A2 m.fl.), linealer, hjælpelinjer, smart snap, målebånd
- **Organisering:** lag og underlag, grupper, justér og fordel, farveprøver, gentag i gitter eller cirkel
- **Filer:** åbner SVG og Amadine-filer (.amdn og .amdc); eksport til SVG (med projektdata, så filen kan genåbnes med alt intakt) og PNG
- **Sprog:** dansk, engelsk, tysk, svensk og norsk – vælges automatisk efter systemets sprog og kan skiftes i Dokument-panelet

## Sådan bruges det

- **På nettet:** når GitHub Pages er slået til, ligger programmet på `https://preddk.github.io/Kontur/`.
  I Edge og Chrome kan det installeres som app (ikonet i adresselinjen), og det virker derefter også uden internet.
- **Lokalt:** hent `index.html` og åbn den i en browser.

Tegninger gemmes automatisk i browseren. Brug *Eksportér → SVG med projektdata* som backup.

## Filer

| Fil | Indhold |
|---|---|
| `index.html` | Hele programmet (HTML, CSS og JavaScript) |
| `manifest.webmanifest`, `sw.js`, `icon*` | Gør programmet installerbart og tilgængeligt offline |

Stifinder-funktionerne og import af SVG-filer fra andre programmer bruger [paper.js](http://paperjs.org/), som hentes fra cdnjs.
