# Spelletjes voor Jasper

Een verzameling zelfgemaakte spelletjes voor Jasper.

## Spelletjes

### 🧁 Jaspers Taartenbakkerij — [`taartenbakkerij/`](taartenbakkerij/index.html)

Er blijven klanten (diertjes) binnenkomen die een taart bestellen. De gewenste taart staat
als tekening in hun tekstballon, dus lezen is niet nodig. Per klant:

1. **Deeg maken** – kies een smaak en sleep (of tik) elk ingrediënt naar de kom. Elk heeft
   een eigen animatie: de melkkan giet een straal, het ei wordt tegen de rand kapot getikt en
   opengebroken, suiker, bloem en cacao vallen uit een kommetje/zak/blik en blijven als bergje
   liggen, de boter glijdt van het bordje, vanille druppelt en fruit plonst erin.
   Roer daarna met je vinger rondjes tot alles gemengd is. Giet het deeg in de bakvorm door de
   kom ernaartoe te slepen, en schuif de vorm zelf in de oven. De baktijd stel je in met een som:
   de uitkomst is het aantal minuten.
2. **Hoogte** – 1, 2 of 3 lagen.
3. **Crème** – kies een kleur en kleur het lichte vlak op de taart in met je vinger.
   Bij 90% ingekleurd telt het als klaar en wordt de rest automatisch bedekt.
4. **Versiering** – kies hagelslag, aardbeien, kersen, sterren of kaarsjes en **schud de tablet**
   om ze op de taart te strooien. Lukt schudden niet (of op de computer)? Wrijf snel heen en weer
   met de vinger, of druk op de spatiebalk.
5. Geef de taart aan de klant: hoe beter hij lijkt op de bestelling, hoe meer sterren en muntjes.

- Keuzes met een 🔒 gaan pas open na een **optelsom** (uitkomst hoogstens 20), elke keer opnieuw.
- Bij elke som staan bolletjes om te tellen. Fout geantwoord? Geen straf: de kaart schudt even.
- 🔊 De klanten en sommen worden voorgelezen. De stem is standaard Nederlands.
  Met de knop 🗣 wissel je tussen NL en EN.
  Tip voor iPad: download een betere stem via *Instellingen → Toegankelijkheid →
  Gesproken materiaal → Stemmen* (kies een "Verbeterd"- of "Premium"-stem).
- Muntjes en verkochte taarten blijven bewaard op het toestel.

### Als app installeren (PWA)

Het spel is een PWA: met `manifest.webmanifest` en een service worker (`sw.js`) kun je het
installeren en ook offline spelen. Daarvoor moet het wel via **https** (of `localhost`)
geserveerd worden, bijvoorbeeld met GitHub Pages. Daarna:

- **iPad (Safari):** Deel-knop → *Zet op beginscherm*.
- **Android / Chrome / Edge:** de 📲-knop in het spel, of *App installeren* in het browsermenu.

Lokaal testen op de computer:

```powershell
python -m http.server 8000
```

en open dan <http://localhost:8000/taartenbakkerij/>.

Na een wijziging aan het spel: verhoog `VERSION` in `taartenbakkerij/sw.js`, zodat
geïnstalleerde apps de nieuwe versie ophalen.
