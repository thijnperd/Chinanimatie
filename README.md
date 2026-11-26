# Van Keizerrijk tot Wereldmacht — China 1842–2011

**Live:** https://thijnperd.github.io/Chinanimatie/

Een interactieve, zelfstandige HTML-visualisatie bij het geschiedenisverslag *"Modern China"* van Yannis Raijmakers & Thijn Köhne (SG Were Di). De kaart toont hoe de politieke macht in China verschoof tussen keizerrijk, republiek, bezetter en partij, en hoe dat samenhing met China's afhankelijkheid van en latere invloed op de buitenwereld.

## Bestand

- `index.html` — het volledige interactieve overzicht (open direct in een browser, geen server of installatie nodig).

## Wat het doet

- **Kaart van China**, opgebouwd uit de echte huidige provinciegrenzen en gegroepeerd in zeven regio's: Xinjiang, Tibet, Binnen-Mongolië, Mantsjoerije, China Proper, Taiwan en Hongkong.
- **23 tijdsperiodes** (1842–2011) die elk de regio's een andere kleur geven, passend bij het heersende regime van dat moment (Qing-dynastie, vroege republiek, Guomindang, Japanse bezetting/Mantsjoekwo, CCP/Volksrepubliek, hervormingsperiode).
- **Arceringen** voor bezet gebied (Japanse bezetting van China Proper) en marionettenstaten (Mantsjoekwo).
- **Vlaggencluster** linksboven op de kaart, die per periode toont welke machten/regimes een rol spelen.
- **Stedenmarkers** (Beijing, Nanjing, Shanghai, Guangzhou, Shenzhen, Jiangxi-basis, Yan'an, Mukden) die oplichten wanneer ze relevant zijn voor de gekozen periode.
- **Infopaneel** rechts met jaartal, regime, leider en een korte samenvatting plus kernfeiten per periode.
- **Tijdlijn onderaan** met een sleepbare balk, vorige/volgende-knoppen en een afspeelknop die automatisch door alle periodes loopt.

## Gebruik

1. Open `index.html` in elke moderne browser (Chrome, Firefox, Safari, Edge) of bekijk de [live versie](https://thijnperd.github.io/Chinanimatie/).
2. Sleep de tijdlijn onderaan, klik op een jaartal, of gebruik de ‹ › knoppen om door de periodes te navigeren.
3. Klik op **▶ Afspelen** om automatisch door de hele geschiedenis te lopen (elke periode duurt ca. 2,6 seconden).
4. De legenda onderaan de pagina legt de kleurcodering uit.

## Technische opzet

- Puur HTML/CSS/JavaScript, geen build-stap of externe dependencies nodig (op de Google Fonts-link na).
- De kaart is een losstaande SVG: de regio's zijn `<path>`-elementen op basis van vereenvoudigde, geprojecteerde provinciegrenzen; kleuren worden per periode via JavaScript toegepast (`style.fill`).
- Alle historische data (jaartallen, gebeurtenissen, kleuren, actieve steden) staat in de `ERAS`-array in het script-gedeelte — hierin kun je periodes toevoegen, aanpassen of verwijderen.

## Bronvermelding

- Historische feiten: zie de bibliografie van het onderliggende verslag "Modern China (1842–2011)".
- Kaartgeometrie: gebaseerd op publieke provinciegrenzen van China; vereenvoudigd en samengevoegd tot zeven regio's voor dit overzicht. De kaart toont hedendaagse grenzen en is bedoeld om machtsverhoudingen te illustreren, niet als exacte historische grenskaart.

## Beperkingen

- Xinjiang, Tibet en Binnen-Mongolië volgen in dit overzicht steeds de kleur van het nationale bestuur; regionale autonomiebewegingen worden niet apart uitgewerkt (zie ook de noot onder de legenda in de visualisatie zelf).
- De kaart gebruikt huidige provinciegrenzen als basis; historische grenzen weken op punten af van de huidige indeling.

Gemaakt door Yannis Raijmakers & Thijn Köhne. More tools at [thijnperd.github.io](https://thijnperd.github.io/).
