# Morsetrainer

Webapp om morsecode te leren volgens de Koch-methode met Farnsworth-spatiëring, gericht op directe tekenherkenning. Signaal via geluid, een signaallamp (licht) of trillen (Android).

Onderdelen:

- **Leren · Tekens**: Koch-volgorde (LCWO), start met K en M. Adaptief: zwakke en trage tekens komen vaker. Een nieuw teken komt erbij als elk teken de laatste 10 keer ≥ 90% goed is en de mediane reactietijd onder het doel ligt (standaard 1000 ms).
- **Leren · Groepen**: 5 groepen van 5 tekens overnemen; 90% is het Koch-criterium.
- **Passief**: letter tonen/uitspreken, dan het signaal (naar Georgia Tech, Seim e.a. 2016).
- **Seinen**: seinsleutel op het scherm of spatiebalk, met adaptieve decoder.
- **Methode**: onderbouwing en bronnen.

## Op het iPhone-beginscherm

De app is een PWA (`manifest.webmanifest`, `sw.js`, iconen in `icons/`). Host de map `morse/` op HTTPS (bijvoorbeeld GitHub Pages), open de link in Safari en kies Deel → Zet op beginscherm. Daarna werkt hij offline.

Safari op iPhone ondersteunt geen trillen voor websites; gebruik daar licht.

## Lokaal draaien

```sh
cd morse && python3 -m http.server 8000
```

Open daarna http://localhost:8000 in de browser.

Voortgang staat in `localStorage` van de browser. Gebruik Instellingen → Kopieer back-up om hem te bewaren.
