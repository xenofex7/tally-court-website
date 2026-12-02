# Design - Tally Court Website

> Folgt der globalen Baseline: `~/Development/claude-stuff/design/baseline.md`.
> Dieses File listet nur die **Abweichungen** und die Tally-Court-spezifische **Voice**. Alles andere kommt aus der Baseline.
> Quelle der Wahrheit für Werte bleibt `style.css` (`:root`). Stand 02.12.2026, aus dem bestehenden Code abgeleitet.
> Öffentlich: GitHub Pages liefert das ganze Repo aus, auch diese Datei. Das Repo ist ohnehin öffentlich (MIT).

## Projekt-Charakter

Kleine englische Produkt-Landingpage zur App Tally Court, einem Zähler für Racket- und Rallye-Sportarten auf Apple Watch und iPhone. Vier Seiten: Landing, Privacy, Support, 404 (die beiden Rechtsseiten verlangt der App Store).

Der Auftritt ist **dunkel** und nimmt das Icon als Leitmotiv: zwei Hälften, links Blau, rechts Grün - die zwei Tap-Zonen der App. Genau dieser Split liegt als weiches Glühen hinter dem Hero und hinter dem Privacy-Band. Akzent-Verlauf Blau → Cyan → Grün in Headline-Wörtern. Kein Build-Schritt, gehostet auf GitHub Pages.

## Abweichungen von der Baseline

### Colors
- **Dunkle Fläche statt weisses Canvas.** `{colors.bg}` (#080d18, tiefes Navy) als Seitenfläche, Karten und Bänder in `{colors.bg-raised}` (#101a2e). Die Baseline-Logik "Rhythmus über Flächen" bleibt, nur invertiert.
- **Marken-Akzente aufgehellt fürs Dunkle:** `{colors.blue}` (#4da3ff) und `{colors.green}` (#34c47c) sind die Dark-Varianten von App-Blau #1a75d2 und App-Grün #29a866; `{colors.cyan}` (#22d3ee) kommt vom Start-Button der App und trägt die Eyebrows.
- **Primär-CTA ist weiss** (`#fff` auf dunkel), nicht schwarz - auf dieser Fläche ist Weiss die Action-Farbe.
- **Sportfarben** nur in den Sport-Pills: die iOS-Systemfarben der App im Dark-Modus (Tennis #0a84ff, Padel #40c8e0, Badminton #30d158, Pickleball #ff9f0a, Table Tennis #ff453a, Squash #bf5af2, Beach Volleyball #64d2ff). Sie sind Daten, keine Markenfarben.
- **Kein Light Mode.** `color-scheme: dark`, feste Werte.

### Typography
- **System-Stack** (`-apple-system, BlinkMacSystemFont, "SF Pro Text", "Segoe UI", Roboto, Helvetica, Arial, sans-serif`), gleich wie die Baseline.
- Grösser und fetter als die Baseline: **h1** `clamp(42px, 6.6vw, 76px)` auf **800**, **h2** `clamp(31px, 4.4vw, 46px)` auf **750**, beide -0.02em. **h3** 19px/650. Body 17px, Zeilenhöhe 1.6.

### Radius
- Gross und iOS-nah: Karten und Bänder 18px bzw. 28px, Screenshots 24px (Phone) und 34px (Watch), Logo 24px, Buttons als Pill.

### Spacing & Layout
- **Container 1120px**, Sektionen 96px Abstand (72px/64px auf schmalen Viewports).
- Zwei **Split-Sektionen** (Text neben Screenshots, einmal gespiegelt) und ein **3-spaltiges Karten-Raster**.

### Elevation
- Keine weichen Grau-Schatten, sondern **Glühen und Tiefe**: radiale Blau/Grün-Verläufe hinter Hero und Privacy-Band, harte dunkle Schlagschatten unter den Screenshots, 1px-Hairline `rgba(255,255,255,0.09)` auf allen Karten.

### Bewusst gegen die Baseline
- **Eyebrows** ("WATCH-FIRST", "SEVEN SPORTS") - die Baseline schliesst sie aus, hier tragen sie die Gliederung der langen Seite.
- **Karten-Raster für Feature-Claims** statt Hairline-Liste; sechs gleichrangige Punkte lesen sich als Raster besser.

## Komponenten

- **Sticky Nav** (`.nav`): Icon + Wortmarke links, Textlinks rechts, halbtransparent mit `backdrop-filter`. Unter 560px fallen die Anker-Links (`#sports`, `#features`) weg.
- **Hero** (`.hero`): Icon, Headline mit Verlaufs-Wort, Lead, zwei Buttons, Meta-Zeile, darunter ein iPhone-Screenshot.
- **Primär-Button** (`.button-primary`): weisse Pill mit Apple-Symbol, Cyan-Schimmer als Schatten. **Sekundär** (`.button-secondary`): transluzente Pill mit Hairline.
- **Split** (`.split`, `.split.reverse`): zwei Spalten, Text und Screenshots, ab 880px einspaltig.
- **Screenshots**: `.phone` (max 300px) und `.watch` (max 196px, zwei nebeneinander, die linke leicht versetzt).
- **Sport-Pills** (`.sport`): Pill mit farbigem Punkt in der Sportfarbe, Label in Textfarbe.
- **Feature-Karten** (`.card`): Verlaufs-Kachel mit Strich-Icon, Titel, zwei bis drei Zeilen Text. Nicht klickbar.
- **Band** (`.band-inner`): abgerundete Fläche mit Doppel-Glühen für das Privacy-Statement, darin `.pill`-Reihe.
- **Rechtsseiten** (`.prose`): 720px Textspalte ohne Karte, gleiche Nav und Footer wie die Landing.
- **E-Mail** wird per `mail.js` zusammengesetzt, damit sie nicht im HTML steht.

## Voice & Tone

- **Englisch, direkt, Du-nah** ("Keep score...", "your Apple Watch").
- **Konkret:** sieben Sportarten mit Namen, Regeln (Sets, Tiebreaks, no-ad, win-by, Cap), "No account, no tracking, no ads".
- **Kurze Behauptungen als Überschrift** ("Built for your wrist.", "Tennis is not the only sport."), Details im Fliesstext darunter.

## Don'ts

- **Kein weiterer Markenakzent** neben Blau, Cyan und Grün. Die Sportfarben bleiben auf die Pills beschränkt.
- **Kein Webfont**, kein Tracking, keine Drittdienste. Die Privacy Policy sagt "no analytics".
- **Kein Light Mode** und keine hellen Flächen - die hellen iPhone-Screenshots sind der einzige helle Bereich.

## Known Gaps

- **Anbieter nicht genannt:** Privacy Policy und Support sagen "we" und nennen nur die E-Mail `hello@nextara.ch`. Bewusst so belassen (02.12.2026).
- **Werte ausserhalb der Tokens:** `#fff`, `#9ad0ff`, `#c3cedd`, `#0b1322`, die rgba-Hairlines und die Sportfarben stehen direkt in `style.css`. Bewusst so belassen, der `:root`-Block bleibt klein.
- **Watch-Screenshots** sind 368x448 (die native Auflösung der App-Store-Vorlage) bei bis zu 196px Anzeige, also unter Retina-Dichte.
- **`design.html`** existiert nicht.

## Tokens (machine-readable)

Nur die **Abweichungen** von der Baseline. Quelle der Wahrheit bleibt `style.css`, dieser Block spiegelt sie für `/audit-design` und `/verify-ui`.

```jsonc
{
  "extends": "baseline",
  "font": {
    "display": "-apple-system, BlinkMacSystemFont, \"SF Pro Text\", \"Segoe UI\", Roboto, Helvetica, Arial, sans-serif",
    "body": "-apple-system, BlinkMacSystemFont, \"SF Pro Text\", \"Segoe UI\", Roboto, Helvetica, Arial, sans-serif"
  },
  "typography": {
    "h1": { "size": "clamp(42px, 6.6vw, 76px)", "weight": 800, "tracking": "-0.02em" },
    "h2": { "size": "clamp(31px, 4.4vw, 46px)", "weight": 750, "tracking": "-0.02em" },
    "h3": { "size": "19px", "weight": 650 },
    "lead": { "size": "clamp(18px, 2.2vw, 21px)" },
    "eyebrow": { "size": "13px", "weight": 600, "tracking": "0.14em", "transform": "uppercase" },
    "body": { "size": "17px", "lineHeight": 1.6, "weight": 400 }
  },
  "colors": {
    "bg": "#080d18", "bg-raised": "#101a2e", "line": "rgba(255,255,255,0.09)",
    "text": "#eaf0f8", "muted": "#9aa8bd",
    "blue": "#4da3ff", "cyan": "#22d3ee", "green": "#34c47c"
  },
  "gradient": {
    "text": "linear-gradient(100deg, #4da3ff 0%, #22d3ee 48%, #34c47c 100%)"
  },
  "radius": { "card": "18px", "band": "28px", "phone": "24px", "watch": "34px", "mark": "24px", "pill": "999px" },
  "container": { "max": "1120px", "prose": "720px" },
  "spacing": { "section": "96px" },
  "requirements": {
    "darkMode": "only",
    "responsive": true,
    "tokensOnly": false,
    "gradients": true
  }
}
```

## Quellen

- Tokens in [`style.css`](style.css), `:root`.
- Seiten: `index.html`, `privacy.html`, `support.html`, `404.html`.
