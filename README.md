# Woordzoeker

Zoek Nederlandse en Engelse woorden en Wikipedia-titels waarin een stukje tekst voorkomt.

Open de tool op <https://mc-emperor.github.io/woordzoeker/>.

## Zo werkt het

De pagina is één HTML-bestand zonder server.

- De woordenlijsten staan in `woordzoeker-data.js` en worden in de browser doorzocht.
- Wikipedia NL en EN worden live doorzocht via de zoek-API van Wikipedia, met een regex op de titel.

De Wikipedia-API geeft per zoekopdracht maximaal 500 titels terug. De filters op positie, lengte en leestekens werken pas daarna. Een filter als "Begint met" kan dus minder titels tonen dan er bestaan.

## Lokaal gebruiken

Open `index.html` in je browser. Er is geen build-stap.

## Bronnen en licenties

- Nederlandse woorden: [OpenTaal](https://www.opentaal.org/), onder de BSD-licentie of CC BY 3.0.
- Engelse woorden: [dwyl/english-words](https://github.com/dwyl/english-words), onder de Unlicense.
- Volgorde op gebruik: [hermitdave/FrequencyWords](https://github.com/hermitdave/FrequencyWords), onder CC BY-SA 4.0.
- Titels: [Wikipedia](https://www.wikipedia.org/), onder CC BY-SA 4.0.
