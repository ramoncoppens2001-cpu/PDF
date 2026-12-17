# Preview: PDF-app voor Windows

Preview is een PDF-programma in de stijl van Preview op de Mac, gemaakt als **één los HTML-bestand** (`index.html`). Je opent het door erop te dubbelklikken in Edge of Chrome op Windows. Het werkt zonder internet, en PDF's verlaten de computer nooit.

Wat de app kan:
- **Foto's naar PDF:** JPG, PNG, WebP, GIF en BMP openen, slepen of toevoegen; als eigen pagina (Fotomaat) of op een witte A4/A3, 1, 2 of 4 per pagina.
- **Pagina's beheren:** verslepen, draaien, verwijderen, dupliceren en samenvoegen (zijbalk + galerij).
- **Aantekeningen:** markeren, tekenen, tekstvakken, notities en handtekeningen.
- **Opmeten:** lengte en oppervlakte op schaal.
- **Watermerken:** op één document, of in bulk op tientallen PDF's tegelijk.
- **Map opschonen:** een map kiezen, alle PDF's erin langslopen, lege pagina's (automatisch herkend) en andere pagina's weghalen en de bestanden in de map vervangen.

## Samenwerken met de eigenaar

- De eigenaar is geen programmeur. Antwoord in het **Nederlands**, in gewone taal, zonder vakjargon.
- Vertel na een wijziging kort wat er veranderd is en hoe hij het kan uitproberen. Hij kan `index.html` gewoon opnieuw openen (of verversen) om het te proberen.
- Stel bij twijfel over wat hij bedoelt één korte vraag. Bouw niet iets groots op een gok.

## Gouden regels

1. **Er is geen build.** `index.html` is de app en wordt direct bewerkt (zoals `../pdf-combine`). Het bevat drie regels van samen ~3 MB met ingebouwde bibliotheken als base64 (`<script type="text/plain" id="lib-pdfjs">`, `lib-pdfjs-worker`, `lib-pdflib`). **Lees of bewerk die regels nooit**: zoek met Grep en lees met offset/limit eromheen. Oudere notities over `src/`, `build.mjs` en `Preview.html` kloppen niet: die bestanden hebben nooit in deze repo gestaan.
2. **Eén bestand, offline.** Geen CDN's, geen webfonts, geen `fetch` naar internet, geen frameworks, bundlers of nieuwe runtime-afhankelijkheden. Alles wat de app nodig heeft, zit in `index.html`.
3. **Privacy.** Geen uploads, analytics of telemetrie. Bestanden worden alleen lokaal gelezen en bewaard.
4. **Geen kwaliteitsverlies bij bewaren.** Rasteriseer nooit pagina's en comprimeer afbeeldingen nooit opnieuw (ook niet bij foto's naar PDF: een JPG gaat byte-voor-byte de PDF in). Bladwijzers, invulvelden, lagen en metadata van het origineel moeten behouden blijven (zie "Bewaren" hieronder).
5. **Moet werken via `file://`** in Edge en Chrome op Windows. Firefox mag terugvallen op gewone downloads.
6. **Stijl:** Savills-huisstijl zoals de andere tools (`../mappen`, `../comparables`): navy `#25273A`, geel `#FFDF00`, crème `#EEE8E3`, logo in de kopbalk, gele hoofdknop (`.pill`) met navy tekst. Selectiekleur `--accent` is navy in licht en geel in donker; tekst erop altijd `var(--op-accent)`, nooit `#fff`. Alle tekst in het Nederlands, systeemlettertypen, lichte en donkere modus via de CSS-variabelen (Nederlandse namen) in `:root`. Kleuren óp het papier (inkt, markeerstift, watermerk) staan vast in de code en volgen het thema niet. Knoppen zijn werkwoorden ("Bewaar", "Plaats", "Verwijder").
7. **Hernoem geen opslagsleutels** in `localStorage`. Anders raakt de gebruiker opgeslagen gegevens kwijt. `blad.signatures` is een oude naam en blijft zo.
   - `blad.signatures`: opgeslagen handtekeningen
   - `preview.wm`: laatst gebruikte watermerk
   - `preview.unit`: meeteenheid
   - `preview.foto`: laatste keuze in het venster Foto's naar PDF

## Projectstructuur

```
index.html   ← de hele app: CSS + HTML (boven), 3 regels bibliotheken (base64), daarna alle JavaScript
CLAUDE.md
```

Ingebouwd: pdf.js 5.6.205 (legacy-build, weergave), de pdf.js-worker en pdf-lib 1.17.1 (bewaren, watermerken, foto's).

## Testen

Er is geen testmap in de repo. Test in de browser, op **375 en 1280 px**, licht en donker. Werkwijze die goed werkt:
Edge headless via het DevTools-protocol (Python + `websocket-client`), `file:///…/index.html` openen, bestanden inladen met
`DOM.setFileInputFiles` op `#openInput` / `#addInput`, `window.showSaveFilePicker` uitzetten zodat Bewaar een download wordt
(`Browser.setDownloadBehavior`), en de bewaarde PDF controleren met `pypdf`. Testfoto's maak je met Pillow (ook een JPG met
EXIF-orientatie 6 om de draaiing te testen).

## Hoe de JavaScript in `index.html` in elkaar zit

Het bestand is groot. Lees het niet in één keer. Zoek de sectiekoppen met Grep op `/\* ----------` en lees daarna alleen het deel dat je nodig hebt. Maak gerichte bewerkingen.

| Sectie | Wat er staat |
|---|---|
| libraries | pakt de base64-bibliotheken uit naar blob-URL's en start de pdf.js-worker |
| basics, undo, small UI helpers | `state`, `commit()`/`undo()`/`redo()`, `toast()`, `showMenu()` |
| opening files | `openFiles()` (PDF's én foto's), `loadBytes()`, `newProject()`, `resetAll()` |
| foto's naar PDF | `leesFotos()`, `exifRichting()`, `fotoIndeling()`, `fotosNaarPdf()`, keuzevenster `vraagFotoInstelling()` |
| annotation geometry & drawing | `drawAnnots()`, `annotBox()`, watermerk-tekenen, meet-tekenen |
| main viewer, zoom | paginaweergave, scherpte-logica, zoomen |
| thumbnail lists | zijbalk en galerij (`createList`), selectie, slepen om te ordenen |
| page actions | draaien, verwijderen, dupliceren, contextmenu |
| annotation editing | gereedschappen, muis/pen-afhandeling, meten en kalibreren, tekstvakken, notities, kleuren |
| signatures | handtekeningvenster (tekenen / typen / afbeelding) |
| scale | schaalverhouding-venster en `applyScale()` |
| watermark … | gedeeld instellingenformulier, watermerk op het open document, bulk-watermerk, ZIP-schrijver |
| map opschonen | venster `#mapDlg`: map kiezen, `isLeeg()`, lijst en paginategels, vergroting, `bewaarItem()` / `bewaarAlle()` |
| saving | `buildPdf()`, `assemblePages()`, `pruneRemoved()`, `dupPage()`, `drawAnnotsPdf()`, `save()` |
| chrome, keyboard | knoppen in- en uitschakelen, titel, slepen en neerzetten, sneltoetsen |

### Kernbegrippen

- **Status**
  - `state.docs`: de geopende bronbestanden, als `{ name, bytes, pdf, proxies }`.
  - `state.pages`: de pagina's in hun huidige volgorde, als `{ id, doc, index, rot, annots[], scale? }`. Een pagina verwijst naar haar bron. Bronbestanden worden pas bij het bewaren gecombineerd.
  - `state.wm`: het watermerk.
- **Foto's:** `openFiles()` leest foto's eerst (`createImageBitmap`, rechtop gezet door de browser), vraagt in `#fotoDlg` hoe ze op de pagina moeten (`fotoInst`: `formaat` a4/a3/foto, `richting` auto/staand/liggend, `rand` geen/smal/normaal, `per` 1/2/4), en maakt er met pdf-lib meteen een gewone PDF van (`fotosNaarPdf`). Die wordt via `loadBytes()` een normaal document, dus alles daarna werkt vanzelf.
  - JPG: `embedJpg` met de originele bytes; de EXIF-draaiing (`exifRichting`, 1–8) gaat als transformatiematrix in `tekenFotoPdf`. PNG: `embedPng` (verliesvrij). WebP/GIF/BMP: via canvas verliesvrij naar PNG. HEIC kan de browser niet lezen: melding.
  - `fotoIndeling()` kiest bij "Automatisch" de richting en het raster waarbij de foto's het grootst worden. Fotomaat: lange zijde = 841,89 pt (A4), verhouding van de foto.
  - Foto's worden op naam gesorteerd (IMG_2 vóór IMG_10). Het venster telt mee in de sneltoets-controle (`fotoDlg.open`).
- **Coördinaten:** aantekeningen worden opgeslagen in **PDF-punten van de onverdraaide pagina** (via `vp.convertToPdfPoint`), nooit in schermpixels. Daardoor kloppen ze bij elke zoom en draaiing. Aantekeningtypes: `hl`, `pen`, `text`, `note`, `sig`, `measure`.
- **Herstel (undo):** roep `commit()` aan vóór elke wijziging. Een snapshot is de JSON van `{ pages, wm }`. Nieuwe status die hersteld moet kunnen worden, hoort ook in `snapshot()`/`restore()`.
- **Scherpte:** elke pagina heeft een basis-canvas `.pc` met een pixelbudget (`PX_BUDGET`). Is de pagina bij hoge zoom groter dan dat budget, dan tekent `renderDetail()` alleen het zichtbare deel op volle resolutie (`.pcd`).
  - Het aantekening-canvas `.ovc` beslaat bij grote pagina's ook alleen het zichtbare gebied (`pv.orect`).
  - De muis wordt opgevangen door de laag `.ov`. Gebruik altijd `pt(e, pv)` voor posities.
  - Teken nooit een canvas op volle paginagrootte bij hoge zoom.
- **Bewaren:** `buildPdf()` laadt het originele bestand van het hoofddocument en herschikt alleen de pagina's (`assemblePages`). Zo blijven bladwijzers, formulieren, lagen en metadata behouden.
  - Pagina's uit andere PDF's komen erin via `copyPages`.
  - Dubbele pagina's worden lichte kopieën via `dupPage` (zelfde afbeeldingen, geen dubbele bestandsgrootte).
  - `pruneRemoved` haalt verwijderde pagina's echt uit het bestand, en de bladwijzers die ernaar wezen.
  - Mislukt dit, dan valt de app terug op `assemblePagesFresh`.
  - Daarna tekenen `drawWatermarkPdf` en `drawAnnotsPdf` het watermerk en de aantekeningen per pagina als vectoren. Notities worden echte PDF-notities (`/Text`-annotaties).
- **Meten:** `page.scale = { f }`, waarbij `f` het aantal meters per PDF-punt is. Bij een schaalverhouding staat er ook `ratio` in, bij kalibratie `cal: true`. `PT_M` is het aantal meters per punt op papier.
- **Map opschonen:** een los venster (`#mapDlg`, status in `ops`) dat niets met `state` deelt. `showDirectoryPicker({ mode: 'readwrite' })` levert de PDF's direct in de map (geen submappen); zonder die functie (Firefox) een map-invoerveld en bewaren als download/ZIP.
  - Per PDF: `{ naam, handle, status, aantal, leeg: Set, weg: Set, weggehaald }` (paginanummers vanaf 0). Alle PDF's worden op de achtergrond bekeken (`scanAlles`); `isLeeg()` tekent elke pagina klein en telt pixels die duidelijk donkerder zijn dan het papier, zonder de buitenste 8% (schaduw, perforatie, paginanummer). Drempel 0,03%: een los woord als "Bijlage A" telt als inhoud. Lege pagina's staan meteen op "weg".
  - Bewaren (`bewaarItem`): originele bytes opnieuw lezen (gewijzigd sinds het bekijken? dan niet bewaren), `removePage` + `pruneRemoved`, en via `createWritable` het bestand in de map vervangen. Niet alle pagina's mogen weg.
  - Openen: knop in de kopbalk, link op het startscherm, sneltoets F, of `index.html#map`. In het venster: klik = weg/terug, Enter = vergroot, Ctrl S = bewaar en volgende, Esc sluit eerst de vergroting.
- **Watermerk:** `{ text, color, strength, pos: 'diagonal' | 'corner' }`. Het scherm gebruikt `drawWatermark` en de PDF `drawWatermarkPdf`; die twee moeten precies hetzelfde resultaat geven. Het bulk-watermerk laadt elk bestand, tekent en bewaart een kopie; originelen blijven onaangeroerd.

## Valkuilen

- De JavaScript mag de tekst `</script` niet bevatten, want dat sluit de script-tag af.
- `index.html` heeft Windows-regeleinden (CRLF). Houd dat zo.
- **pdf.js moet de legacy-build zijn.** De moderne build gebruikt nieuwe JavaScript-functies die niet in elke browser bestaan (bijv. `getOrInsertComputed`). Upgraden betekent de base64-regels vervangen door `legacy/build/`-bestanden uit `pdfjs-dist` van dezelfde versie; vraag dat eerst aan de eigenaar.
- **Tekst in PDF's:** pdf-lib gebruikt Helvetica (WinAnsi). `winAnsiSafe()` vervangt niet-ondersteunde tekens (bijv. emoji) door `?`. Gewone accenten werken.
- **Layout:** `.app` heeft de gridkolom `minmax(0, 1fr)` nodig en `.main` heeft `min-width: 0` nodig. Anders wordt het venster breder bij ver inzoomen in plaats van horizontaal te scrollen.
- **Smal scherm (≤ 640 px):** het logo verdwijnt en de knoppen worden compacter, anders schuiven ze over elkaar.
- **Toetsenbord:** de sneltoetsen negeren toetsen zolang er een `<dialog>` open is. Voeg een nieuw venster toe aan die controle bovenin de keyboard-handler.
- **pdf-lib `removePage`** werkt de lijst van `getPages()` niet bij (die wordt onthouden). Bepaal welke pagina's blijven vóór je verwijdert, anders ruimt `pruneRemoved` niets op.
- **pdf.js-werker:** alle documenten delen één werker. Een nieuw document openen terwijl een ander nog wordt gesloten (`destroy()`) mislukt. In Map opschonen gaat dat via `openPdf()` / `sluitPdf()`, die op elkaar wachten.
- **Meldingen in een venster:** een `<dialog>` ligt boven alles, ook boven `#toast`. Map opschonen verhuist `#toast` daarom zolang het open is naar het venster.
- **Opslaan:** `showSaveFilePicker` (Edge/Chrome) bewaart daarna met Ctrl+S in hetzelfde bestand. Zonder die functie valt de app terug op een download.

## Sneltoetsen (ter referentie)

- **Gereedschappen:**
  - V: selecteer
  - M: markeer
  - P: teken
  - T: tekst
  - O: notitie
  - R: meet
  - H: handtekening
- **Watermerk en weergave:**
  - W: watermerk
  - B: bulk-watermerk
  - F: map opschonen
  - G: galerij
- **Bestand en bewerken:**
  - Ctrl+O: open (PDF of foto)
  - Ctrl+S: bewaar
  - Ctrl+Shift+S: bewaar als nieuw
  - Ctrl+Z / Ctrl+Y: herstel / opnieuw
  - Delete: verwijder pagina of aantekening
  - Esc: annuleer
- **Zoomen:**
  - Ctrl + / Ctrl −: zoom in / uit
  - Ctrl 0: hele pagina
