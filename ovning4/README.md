# SmartParking Admin Dashboard

Övning 4 i frontend-utveckling: en responsiv instrumentpanel för garagepersonal, byggd i två varianter, med Bootstrap 5 och med Tailwind CSS.

## Funktioner

- Sidomeny på desktop som flyttas till toppen på mobilen
- Tre statistikkort: intäkter idag, aktuell beläggning och felanmälda rutor
- Responsiv tabell med de fem senaste parkeringarna och statusbadges
- Lista över felanmälningar med en bekräftelsemodal (endast gränssnitt, inga data ändras)

## Bootstrap

### Byggd med

- HTML5 med semantiska element (`header`, `nav`, `main`, `footer`)
- Bootstrap 5.3.3 via CDN

### Skärmbilder

#### Instrumentpanelen

![Översikt över instrumentpanelen, Bootstrap](../screenshots/ovning4result.png)

#### Bekräftelsemodalen

![Modal som ber om bekräftelse på reparationen, Bootstrap](../screenshots/ovning4modal.png)

#### Lighthouse

![Resultat från Lighthouse-testet, Bootstrap](../screenshots/ovning4lighthouse.png)

#### Vy i mobilen

![Mobilvy, Bootstrap](../screenshots/ovning4mobile.png)

## Tailwind CSS

### Byggd med

- HTML5 med semantiska element (`header`, `nav`, `main`, `footer`)
- Tailwind CSS v4 via CDN
- Det inbyggda elementet `<dialog>` för bekräftelsemodalen

### Skärmbilder

#### Instrumentpanelen

![Översikt över instrumentpanelen, Tailwind](../screenshots/ovning4tailwindresult.png)

#### Bekräftelsemodalen

![Modal som ber om bekräftelse på reparationen, Tailwind](../screenshots/ovning4tailwindmodal.png)

#### Lighthouse

![Resultat från Lighthouse-testet, Tailwind](../screenshots/ovning4tailwindlighthouse.png)

#### Vy i mobilen

![Mobilvy, Tailwind](../screenshots/ovning4tailwindmobile.png)

## Så kör du projektet

Öppna HTML-filen för den variant du vill se i en webbläsare. Internetanslutning krävs för att Bootstrap eller Tailwind ska laddas.
