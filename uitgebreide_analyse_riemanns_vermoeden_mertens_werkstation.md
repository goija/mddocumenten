# Uitgebreide Analyse: *Riemanns Vermoeden & Mertens-conjectuur — Werkstation*

**Geanalyseerd bestand:** `riemann_mertens_explorer.html`  
**Type applicatie:** Zelfstandige single-file HTML5/CSS3/Vanilla JavaScript-applicatie (0 externe afhankelijkheden)  
**Kernfocus:** Interactieve getaltheorie ($\mu(n)$, $M(x)$, $1/\zeta(s)$, Redheffer-matrix $R_n$, $\pi(x)$) gecombineerd met een lokale bestandsauditmodule (CSV/TXT).

---

## 1. Managementsamenvatting

De applicatie is een uitzonderlijk compleet en doordacht lokaal wiskundig werkstation. De code combineert vijf numeriek-wiskundige modules met een lokale audit-inspecteur in één enkel, volledig offline werkend bestand. De wiskundige implementaties (zoals de zeef voor $\mu(n)$, het exacte Bareiss-algoritme met `BigInt` voor $\det(R_n)$ en de partiële sommatie-identiteit voor $1/\zeta(s)$) zijn inhoudelijk sterk en numeriek betrouwbaar.

Tegelijkertijd bracht de code-inspectie **enkele concrete bugs en randgevallen (edge cases)** aan het licht — waaronder een dubbele HTML-ID in Module 3 waardoor een statische waarde blijft staan, een mogelijke HTML-corruptie bij het gelijktijdig zoeken en markeren in Module 6, en een ontbrekende klik-/toetsenbordkoppeling in Module 1.

| Aspect | Beoordeling | Samenvatting |
| :--- | :--- | :--- |
| **Architectuur** | Sterk | Volledig zelfstandig (geen CDN's/iframes), nette scheiding van data, status en rendering binnen een IIFE. |
| **Wiskundige correctheid** | Zeer goed | Exacte berekeningen voor $\mu(n)$, $M(n)$ en $\det(R_n)$; kleine afkapfout in $R(x)$ bij grotere $x$. |
| **UI / UX & Toegankelijkheid** | Goed | Consistente "Start UIT"-filosofie voor visuele lagen, instelbare tekstgrootte (`19px` standaard), duidelijke hiërarchie. |
| **Codekwaliteit & Bugs** | Aandacht nodig | Enkele specifieke bugs gevonden (o.a. dubbele `id="rh-mertens-val"`, regex-highlight conflict in Module 6). |

---

## 2. Architectuur & Ontwerpprincipes

### 2.1 Single-File & Lokale Privacy
* **Geen externe afhankelijkheden:** Alle wiskunde, grafieken (HTML5 `<canvas>`) en bestandsparsing (`FileReader`) draaien lokaal in de browser. Dit maakt het bestand ideaal voor offline gebruik en garandeert dat geïmporteerde CWI-rapporten in Module 6 de computer niet verlaten.
* **Kapseling:** Alle JavaScript is netjes opgesloten in een IIFE (`(function () { "use strict"; ... })()`), waardoor de globale `window`-namespace schoon blijft.
* **Centraal statusobject (`state`):** Alle parameters, schakelaars en hover-toestanden van de 6 modules worden overzichtelijk beheerd vanuit één centraal `state`-object.

### 2.2 Visueel Ontwerp & "Start UIT"-principe
* **Typografie en kleurgebruik:** De basislettergrootte staat standaard op **A+ (`19px`)** met vier schaalstappen (`15px`, `17px`, `19px`, `22px`) en hoog contrast (donkere inkt op wit/lichtgrijs met Zeeuws meekrabrood `#A31C1C` als primair accent).
* **Cognitieve rust ("Start UIT"):** Alle optionele visuele lagen (kleurcodering, priemmarkering, grenslijnen $\pm\sqrt{x}$, nulpunten, filters en automatische tekstmarkering) staan bij het laden strikt op `false` (`aria-pressed="false"`). De gebruiker kiest bewust welke complexiteit wordt toegevoegd.
* **Modulaire werkruimte:** Elk van de 6 panelen is inklapbaar en herordenbaar via zowel drag-and-drop (via de hendel `⋮⋮`) als toegankelijke knoppen (`↑` en `↓`).

---

## 3. Wiskundige & Numerieke Analyse per Module

### 3.1 Voorberekening (`precomputeAll`, tot $N = 5000$)
* **Zeef met kleinste priemfactor (`spf`):** Berekent in $O(N \log \log N)$ tijd alle priemgetallen, $\mu(n)$, $M(n)$ en $\pi(n)$ tot $N = 5000$. De recursie $\mu(n) = 0$ als $p \mid (n/p)$ en anders $-\mu(n/p)$ is exact.
* **Logaritmische integraal $\text{li}(y)$:** Maakt gebruik van de Ramanujan–Soldner-reeks:
  $$\text{li}(y) = \gamma + \ln|\ln y| + \sum_{m=1}^{60} \frac{(\ln y)^m}{m \cdot m!}$$
  Voor $y \in (1, 5000]$ is $\ln y \le 8{,}52$, waardoor de reeks ruim binnen 60 termen tot op machineprecisie ($\approx 10^{-14}$) convergeert.
* **Subtiel aandachtspunt bij Riemanns $R(x)$:**  
  In `precomputeAll()` wordt de som
  $$R(x) = \sum_{k=1}^{30} \frac{\mu(k)}{k} \text{li}\left(x^{1/k}\right)$$
  afgebroken bij $k = 30$ (of wanneer $x^{1/k} \le 1{,}0005$). Voor $x = 5000$ geldt echter $5000^{1/30} \approx 1{,}328$, wat nog ruim boven $1{,}0005$ ligt. De afgebroken staart voor $k > 30$ geeft bij $x = 5000$ een kleine visueel onzichtbare, maar numeriek meetbare afwijking (orde $10^{-2}$). Door de bovengrens van $k$ dynamisch te laten doorlopen (bijv. tot `k <= 80` of tot `root <= 1.0005` gecombineerd met `Math.abs(term) < 1e-9`) wordt $R(x)$ nog nauwkeuriger.

### 3.2 Module 1: 5×11-Matrix Explorer ($\mu(n)$ en $M(n)$)
* Verdeelt de natuurlijke getallen in blokken van $5 \times 11 = 55$ getallen (totaal $90$ volledige blokken tot $n = 4950$).
* Koppelt elke cel direct aan de huidige complexe waarde $s = \sigma + it$ uit Module 2 door live de term $\mu(n)/n^s$ te tonen.
* Verifieert per blok de rij-sommen van $\mu(n)$ en de cumulatieve eindwaarde (voor Blok 1: $M(55) = -2$).

### 3.3 Module 2: Directe Koppeling met $1/\zeta(s)$ & Argand-spiraal
* Illustreert exact de partiële sommatie-identiteit:
  $$S_N(s) = \sum_{n=1}^{N} \frac{\mu(n)}{n^s} \equiv \underbrace{\sum_{n=1}^{N} M(n)\left(n^{-s} - (n+1)^{-s}\right)}_{I_N(s)} + \underbrace{M(N)(N+1)^{-s}}_{B_N(s)}$$
* Omdat $s \int_{n}^{n+1} x^{-s-1}\,dx = n^{-s} - (n+1)^{-s}$ exact geldt, toont de applicatie rekenkundig aan dat $|S_N(s) - (I_N(s) + B_N(s))|$ op afrondingsniveau ($\sim 10^{-16}$) nul is.
* Het Argand-diagram behoudt een **1:1 beeldverhouding** (gelijke schaal op de reële en imaginaire as), wat essentieel is zodat de eenheidscirkel $|z|=1$ ook werkelijk een cirkel blijft en niet vervormt tot een ellips.

### 3.4 Module 3: Redheffer-matrix $R_n$ & Bareiss-determinant
* De determinant $\det(R_n)$ wordt berekend met het **breukvrije Bareiss-algoritme op basis van `BigInt`**.
* **Groot voordeel:** Waar standaard Gauss-eliminatie met `Float64` bij grotere matrices afrondingsfouten introduceert, levert `BigInt` een 100% exacte gehele waarde op die direct getoetst wordt aan $M(n)$.
* De tijdscomplexiteit $O(n^3)$ bedraagt voor het maximum $n = 55$ circa $1{,}66 \times 10^5$ operaties, wat in moderne browsers binnen enkele milliseconden draait.

### 3.5 Modules 4 & 5: $M(x)$ en $\pi(x)$ op Canvas
* Beide grafieken gebruiken `devicePixelRatio` (begrensd op `2`) voor haarscherpe lijnen op Retina/HiDPI-schermen.
* De priemtelfunctie $\pi(x)$ wordt correct getekend als een echte **trapfunctie** (horizontaal tot $n$, daarna verticaal omhoog bij een priemgetal), niet als een foutieve schuine verbindingslijn.

### 3.6 Module 6: Lokale CWI-Audit & Tekst-Importmodule
* Ondersteunt drag-and-drop en handmatige bestandsselectie voor zowel `cwi_riemann_audit.csv` als meerdere `.txt`-extracten.
* Bevat een eigen CSV-parser die correct rekening houdt met aanhalingstekens en komma's binnen velden (`parseCsvLine`), plus sorteerbare kolommen en een voorbeeldmodus.

---

## 4. Gevonden Bugs, Edge Cases & Code-aandachtspunten

Hieronder staan de concrete fouten en kwetsbaarheden die tijdens de diepte-inspectie van de broncode zijn aangetroffen, gerangschikt op ernst.

### 4.1 Kritieke / Zichtbare Bugs

1. **Dubbele `id="rh-mertens-val"` in Module 3 (Redheffer-statusbalk)**  
   In de HTML van Paneel 3 staat het blok voor *Mertensfunctie M(n)* per ongeluk twee keer achter elkaar:
   * Eerste blok: `<span class="inspector-value" id="rh-mertens-val">&minus;3</span>`
   * Tweede blok: `<span class="inspector-value" id="rh-mertens-val">&minus;2</span>`  
   **Gevolg:** `document.getElementById("rh-mertens-val")` werkt uitsluitend het *eerste* element bij. Het tweede blok blijft voor altijd vaststaan op `−2`, zelfs wanneer de gebruiker de slider verplaatst. Dit is bovendien ongeldige HTML.

2. **HTML-corruptie bij gecombineerd zoeken + auto-markering in Module 6 (`highlightLine`)**  
   In `highlightLine(rawLine, searchRe, autoHighlight)` wordt eerst de automatische markering toegepast:
   `<mark class="hl-riemann">$1</mark>`  
   Daarna wordt `html.replace(searchRe, '<mark class="hl-search">$&</mark>')` uitgevoerd op de *reeds van HTML voorziene string*.  
   **Gevolg:** Als de gebruiker "Markeer Riemann/Mertens/Möbius-termen automatisch" op **AAN** zet en vervolgens zoekt op bijvoorbeeld `riemann`, `mark`, `class` of `hl`, dan matcht de zoek-regex **binnen de HTML-tag zelf** (`<mark class="hl-<mark class="hl-search">riemann</mark>">`), waardoor de opmaak van de tekst-inspecteur kapot gaat.

### 4.2 Functionele & UX-aandachtspunten

3. **Module 1: "Klik of zweef" werkt alleen bij `mouseover`, niet bij `click` of toetsenbord**  
   De subtitel belooft *"Klik of zweef over een cel"*, maar de event listener op `matrix55El` luistert alleen naar `mouseover`. Op een touchscreen (tablet/telefoon) of bij toetsenbordnavigatie (`Tab`) reageert klikken/focussen niet betrouwbaar op een cel. Toevoegen van `click` en `focusin` lost dit volledig op.

4. **Module 2: Preset-precisie van $t$ verdwijnt bij aanpassen van slider $N$**  
   Wanneer de gebruiker op de preset *"1e Riemann-nulpunt (0,5 + 14,1347i)"* klikt, wordt `state.zeta.t` exact op `14.1347` gezet. De HTML-slider `zeta-t` heeft echter `step="0.01"`, waardoor de sliderwaarde intern wordt afgerond naar `14.13`. Zodra de gebruiker daarna de slider voor bovengrens $N$ aanraakt, leest `syncZetaSliders()` de afgeronde waarde `14.13` terug uit `zT.value`, waardoor de exacte nulpunt-preset stilletjes verschuift.

5. **Module 3: DOM-belasting bij $n = 55$ tijdens snel slepen**  
   Bij $n = 55$ bouwt `renderRedhefferMatrix()` maar liefst $(55+1)^2 = 3136$ DOM-`<div>`-elementen opnieuw op bij elke `input`-gebeurtenis van de slider. Hoewel een `DocumentFragment` wordt gebruikt, kan snel slepen op oudere apparaten licht haperen. Een lichte debounce/rAF-throttling of het tekenen van de grotere matrices op `<canvas>` maakt dit zijdezacht.

### 4.3 Kleine Code-hygiënepunten

6. **Verouderd HTML-commentaar & initiële fallback-waarden:**
   * Het commentaar boven `<main>` spreekt nog over `(5 HERORDENBARE & INKLAPBARE PANELEN)`, terwijl er inmiddels 6 panelen zijn.
   * In Module 2 en 3 staan in de ruwe HTML nog oude standaardteksten (`M(55) = -2`, `39 / 121`) voordat JavaScript ze overschrijft voor `n = 19`.
7. **Ongebruikte variabelen in Module 6:**  
   In `handleCwiFiles()` worden `csvCount` en `txtCount` geïncrementeeerd maar nergens uitgelezen.
8. **Verouderde kopieermethode (`document.execCommand("copy")`):**  
   `copyTextSafe` gebruikt uitsluitend het verouderde `document.execCommand("copy")`. Het is robuuster om eerst `navigator.clipboard.writeText(text)` te proberen (indien beschikbaar in een veilige context) en `execCommand` als fallback te behouden voor lokale `file://`-bestanden.

---

## 5. Prestaties, Responsiviteit & Toegankelijkheid

* **Sterke punten:**
  * Gebruik van `aria-labelledby`, `aria-live="polite"`, `aria-pressed` en `role="grid"` zorgt voor een solide toegankelijkheidsbasis.
  * Canvases hertekenen automatisch bij `resize` (met een nette debounce van `80ms`) en bij het uitklappen of verplaatsen van panelen.
  * Touch-events (`touchstart`, `touchmove` met `{ passive: true }`) zijn netjes toegevoegd op alle drie de canvases voor mobiele inspectie.
* **Verbeterkans:**
  * De sleephendel (`drag-handle`) schakelt `draggable="true"` in bij `mousedown` en uit bij `mouseup`. Als een gebruiker op de hendel klikt en de muisknop loslaat *buiten* de hendel (zonder te slepen), kan `draggable="true"` blijven hangen. Omdat `↑` en `↓` knoppen aanwezig zijn, is herordenen wel altijd gegarandeerd bruikbaar.

---

## 6. Concrete Aanbevelingen (Prioriteitenmatrix)

| Prioriteit | Module | Actie | Impact |
| :--- | :--- | :--- | :--- |
| **Hoog** | Module 3 | Verwijder het dubbele `<div class="inspector-item">` blok met dubbele `id="rh-mertens-val"`. | Lost een directe visuele en DOM-bug op. |
| **Hoog** | Module 6 | Herstructureer `highlightLine()` zodat tekst eerst wordt opgesplitst in tokens (of gemarkeerd op de ruwe string met indexbereiken) vóórdat `<mark>`-tags worden ingevoegd. | Voorkomt kapotte HTML bij gecombineerd zoeken en auto-markeren. |
| **Middel** | Module 1 | Voeg `click`- en `focusin`-listeners toe naast `mouseover` op `#matrix-5x11-table`. | Maakt de 5×11-matrix volledig bruikbaar op touchscreens en met toetsenbord. |
| **Middel** | Module 2 | Verhoog de resolutie van `zeta-t` naar `step="0.0001"` of bewaar de exacte `t` zolang alleen `N` of `sigma` wijzigt. | Voorkomt dat Riemann-nulpunten verschuiven bij het wijzigen van $N$. |
| **Laag** | Algemeen | Vergroot de somlimiet van $R(x)$ van $k=30$ naar $k=80$ (met vroege break), ruim `csvCount`/`txtCount` op en voeg `navigator.clipboard` met fallback toe. | Verhoogt numerieke precisie en code-hygiëne. |