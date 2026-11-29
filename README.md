# Wheelie Life

Ett webbläsarspel där man bygger sin elkick i butiken och sedan kör på
bakhjulet så långt man kan medan kvällen blir natt.

## Spela

- **Butiken:** välj elkick, spelläge och bana. Fler modeller låses upp ju
  längre man har kört totalt. Under *Anpassa* väljer man lack, detaljfärg,
  fälgar, fjädrar, underglow, förarens jacka, däck och dämpare.
- **Spellägen:** *Klassisk* (2D, från sidan), *Wheelie* (samma utmaning i 3D,
  kameran snett bakifrån) och *Hoppbana* (3D, hoppa över ramper och landa i
  samma vinkel som backen).
- **Banor:** Stad, Skogsstig, Öken, Fjällpass, Strand och Vinterland.
- **Kontroller:** Gas med ↑, W, → eller mellanslag, Broms med ↓, S eller ←.
  På pekskärm finns knappar för Gas och Broms. I butiken byter ← och → modell,
  och efter en åkning startar Enter eller mellanslag en ny. Esc lämnar 3D-läget.
- Rekord, total sträcka, upplåsningar och val sparas i webbläsaren
  (`localStorage`, nycklar som börjar med `elkick-wheelie-`).

## Köra lokalt

Hela spelet ligger i `index.html`, inget byggsteg. Filen är drygt 2 MB eftersom
en HDR-ljusmiljö (CC0, Poly Haven "Venice Sunset") för 3D-lägena är inbäddad som
base64. Servera mappen:

```sh
python3 -m http.server 8000   # http://localhost:8000
```

Några resurser hämtas från nätet: typsnitten Barlow och Barlow Condensed från
Google Fonts, och three.js r128 (med `RGBELoader`) från cdnjs och jsDelivr
först när ett 3D-läge väljs. 2D-läget fungerar utan dem.

## Publicering

`.github/workflows/pages.yml` kopierar `index.html`, `manifest.webmanifest`,
`sw.js` och `icons/` till `_site/` och publicerar den på GitHub Pages vid push
till `main`, eller när den körs för hand (*workflow_dispatch*). Nya filer som
ska publiceras måste läggas till i steget *Prepare site*. Spelet hamnar under
`https://<användare>.github.io/wheelie-life/`. Aktivera en gång under
*Settings → Pages → Source: GitHub Actions*.

## Filer

- `index.html`: hela spelet (2D, 3D, butiken, ljud)
- `icons/`, `manifest.webmanifest`, `sw.js`: det som gör spelet installerbart

## Installerbar webbapp

Spelet går att installera på hemskärmen och startar då i helskärm. Ikonen ligger
i `icons/` (SVG, maskerbar variant och PNG), och `manifest.webmanifest`
beskriver appen. Service workern `sw.js` hämtar alltid från nätet först och
faller tillbaka på cachen utan nät, så spelet startar offline efter första
besöket. Den förcachar sidan, manifestet och ikonerna, men bara egna filer:
typsnitten och three.js cachas inte av den. Höj cachenamnet (`CACHE` i `sw.js`)
när förcachelistan ändras.
