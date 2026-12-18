# Woordzoeker

Zoek Nederlandse en Engelse woorden en Wikipedia-titels waarin een zoekterm voorkomt.

Open de tool op <https://mc-emperor.github.io/woordzoeker/>.

## Zo werkt het

De pagina is één HTML-bestand zonder server.

- De woordenlijsten staan in `woordzoeker-data.js` en worden in de browser doorzocht.
- Wikipedia NL en EN worden live doorzocht via de zoek-API van Wikipedia, met een regex op de titel.

De regex-zoekopdracht van Wikipedia geeft maximaal 10.000 pagina's die de zoekterm bevatten. De filters op lengte en leestekens werken pas daarna.

De zoekopdracht vindt pagina's, ook via een van hun redirects. Daarom haalt de pagina per gevonden pagina alle redirect-titels op en test ze allemaal. Zo is "Komijnzaad", een redirect naar "Komijn", een eigen treffer.

Met alleen "Begin" aan, of een zoekterm die met `^` begint, haalt de pagina ook de lijst op van alle titels met dat begin. Die lijst is compleet, maar hoofdlettergevoelig na de eerste letter. De pagina probeert daarom ook de variant met elk woord met een hoofdletter.

Wikimedia staat vanuit een browser 200 verzoeken per minuut toe. De pagina stuurt er maximaal 2 tegelijk en wacht bij een HTTP 429 de tijd af die Wikipedia opgeeft.

## Lokaal gebruiken

Open `index.html` in je browser. Er is geen build-stap.

## Bronnen en licenties

- Nederlandse woorden: [OpenTaal](https://www.opentaal.org/), onder de BSD-licentie of CC BY 3.0.
- Engelse woorden: [dwyl/english-words](https://github.com/dwyl/english-words), onder de Unlicense.
- Volgorde op gebruik: [hermitdave/FrequencyWords](https://github.com/hermitdave/FrequencyWords), onder CC BY-SA 4.0.
- Titels: [Wikipedia](https://www.wikipedia.org/), onder CC BY-SA 4.0.
