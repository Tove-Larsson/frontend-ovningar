# Övning 3: Det digitala parkeringsgaraget

Frontend-utveckling (HTML5, CSS3, WCAG och SEO).

SmartParking Live är en digital live-karta över ett parkeringsgarage. Uppgiften var att städa upp en befintlig sida så att den följer moderna standarder för semantik, SEO och tillgänglighet.

## Slutresultat

![Parkeringsgarage – SmartParking Live](../screenshots/ovning3.png)

## Filer

- `ovning3.html`: sidans struktur
- `ovning3.css`: stilar

## Vad som gjordes

### Semantisk HTML5

De anonyma `<div>`-boxarna byttes mot semantiska element: `<header>`, `<nav>`, `<main>`, `<section>` och `<footer>`.

### SEO

- Unik `<title>` som börjar med ordet "Parkeringsgarage"
- `<meta name="description">` som sammanfattar applikationen
- Logisk rubrikhierarki (`<h1>` följt av `<h2>`, utan att hoppa över någon nivå)

### Tillgänglighet (WCAG och ARIA)

- Parkeringsrutorna är `<button>`-element, så de går att nå med Tab utan JavaScript
- Tydlig fokusindikering med `:focus-visible` och en kraftig kontrasterande outline
- `aria-label` på varje ruta som anger status, till exempel "Parkeringsruta 1: Upptagen"
- Bil-emojin är dold för skärmläsare med `aria-hidden="true"`
- Färgkontrasten i informationsrutan åtgärdades så att den uppfyller kravet på 4,5:1
- Menylänkarna fick större klickyta

## Lighthouse

Sidan testades med Lighthouse (Desktop) och nådde 100 poäng i allt.

![Parkeringsgarage – SmartParking Live](../screenshots/lighthouse.png)