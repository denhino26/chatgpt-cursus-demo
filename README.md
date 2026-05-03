# Eenvoudig ChatGPT gebruiken — Demo website

Een complete cursus-landingspagina (Nederlands) voor ouderen die willen leren werken met ChatGPT. Inclusief bestelpagina, demo-betaalflow met automatische PDF-download, en juridische pagina's.

## Bestanden

| Bestand | Wat het is |
|---|---|
| `index.html` | Hoofdpagina met hero, prijzen, reviews en FAQ |
| `betalen.html` | Bestelpagina met formulier (naam + e-mail 2x) |
| `bedankt.html` | Succespagina na "betaling" — downloadt automatisch de PDF |
| `privacy.html` | AVG-conforme privacyverklaring |
| `voorwaarden.html` | Algemene voorwaarden conform Nederlandse consumentenwetgeving |
| `style.css` | Alle opmaak |
| `hero.jpg` | Header-afbeelding (Canva) |
| `cursus-basis.pdf` | De BASIS-cursus die wordt gedownload na "aankoop" |
| `cursus-extra.pdf` | De EXTRA-cursus die wordt gedownload na "aankoop" |

De Node.js `serve.js` is alleen voor lokaal testen en is **niet nodig** op GitHub Pages.

## Lokaal testen

Dubbelklik op `index.html` om in uw browser te openen, of start de lokale server:

```bash
node serve.js
```
Open dan http://localhost:3333

## Op GitHub Pages plaatsen

1. Maak een nieuwe repository aan op github.com (kies een naam zoals `chatgpt-cursus-demo`).
2. Push deze map naar GitHub:
   ```bash
   git init
   git add .
   git commit -m "Eerste versie van de demo-website"
   git branch -M main
   git remote add origin https://github.com/UW-USERNAME/chatgpt-cursus-demo.git
   git push -u origin main
   ```
3. Ga op github.com naar uw repository → **Settings** → **Pages**.
4. Bij "Branch" kies `main` en map `/ (root)`. Klik op **Save**.
5. Wacht 1-2 minuten en uw site staat live op:
   `https://UW-USERNAME.github.io/chatgpt-cursus-demo/`

## Demo-flow

1. Bezoeker komt op `index.html`
2. Klikt op "Ja, ik begin voor €10" → gaat naar `betalen.html`
3. Vult naam + e-mail (2x) in → klikt "Ga naar betalen"
4. Komt op `bedankt.html` → PDF wordt automatisch gedownload

> **Let op:** Er is geen echte betaalprovider gekoppeld. Dit is een demo. Voor productie moet u Mollie/Stripe/PayPal koppelen in `betalen.html` (zie de comment op de regel met `bedankt.html`).
