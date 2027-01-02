# Vlaštovka

Mobilní 2D arkáda, ve které se učíš z vlastních PDF. Papírová vlaštovka uhýbá inkoustu, tužkám a pravítkům a prolétá správnými odpověďmi. Každý let je krátká lekce.

## Co umí

- Nahrání jednoho nebo více PDF (i naskenovaných, nejvýš 60 stran skenu na soubor) a TXT
- Otázky, odpovědi a vysvětlení, které z podkladů vytvoří Claude
- Otázky s možnostmi i otevřené otázky, na které hráč odpovídá vlastními slovy a Claude posuzuje význam
- Otázky v jazyce PDF, česky, anglicky, nebo anglicky s vysvětlením v češtině
- Obchod, kde se za nalétané body kupuje nový vzhled: ptáci, doplňky, stopy za letem a krajiny
- Statistiky za týden, měsíc i celkem s koláčovým a sloupcovým grafem
- Žebříček kamarádů: výsledky si hráči posílají odkazem, výsledky se nikam nenahrávají
- Rozhraní v češtině a angličtině
- Častější opakování toho, co hráč neumí, a procvičení samotných chyb

## Spuštění

Celá hra je v souboru `index.html`, vedle něj jsou jen ikony a `manifest.json`. Nic se nesestavuje.

- **Jako artefakt v Claude:** funguje vše. Stránka potřebuje schopnosti `sample` (s obrázky), `db`, `user` a `ui`.
- **Mimo Claude:** otázky z PDF tvoří a psané odpovědi hodnotí AI přes malý server na Netlify s denním a měsíčním limitem. Když limit dojde, jdou otázky vložit ručně.

Otázky jde i vložit ručně: hra dá hotové zadání pro libovolnou AI, její odpověď se zkopíruje zpátky. Stejně se dají posílat balíčky mezi hráči.

## Ikona na ploše

Otevři hru na webu (GitHub Pages) a přidej ji na plochu: na iPhonu v Safari přes Sdílet a Přidat na plochu, na Androidu v Chromu přes nabídku a Přidat na plochu.

## Kde jsou uložená data

Na webu se balíčky, body, nákupy, statistiky i žebříček ukládají jen v prohlížeči daného zařízení. Smazáním dat prohlížeče zmizí.

## Ovládání

| Akce | Mobil | Klávesnice |
| --- | --- | --- |
| Let | tažení prstem nahoru a dolů | šipky nebo W a S |
| Výběr odpovědi | navedení nebo ťuknutí | 1, 2, 3 |
| Odeslání psané odpovědi | tlačítko Odeslat | Enter |
| Pauza | tlačítko vpravo nahoře | P nebo Esc |

## Použité knihovny

[PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174 se načítá z cdnjs, písma Grandstander a Figtree z Google Fonts.
