# Vlaštovka

Mobilní 2D arkáda, ve které se učíš z vlastních PDF. Papírová vlaštovka uhýbá inkoustu, tužkám a pravítkům a prolétá správnými odpověďmi. Každý let je krátká lekce.

## Co umí

- Nahrání jednoho nebo více PDF (i naskenovaných, nejvýš 60 stran skenu na soubor) a TXT
- Otázky, odpovědi a vysvětlení, které z podkladů vytvoří Claude
- Otázky s možnostmi i otevřené otázky, na které hráč odpovídá vlastními slovy a Claude posuzuje význam
- Otázky v jazyce PDF, česky, anglicky, nebo anglicky s vysvětlením v češtině
- Rozhraní v češtině a angličtině
- Častější opakování toho, co hráč neumí, a procvičení samotných chyb

## Spuštění

Celá hra je v souboru `index.html`, vedle něj jsou jen ikony a `manifest.json`. Nic se nesestavuje.

- **Jako artefakt v Claude:** funguje vše. Stránka potřebuje schopnosti `sample` (s obrázky), `db`, `user` a `ui`.
- **Mimo Claude:** po otevření `index.html` v prohlížeči jdou hrát ukázkové a ručně vložené otázky, psané odpovědi si hráč ohodnotí sám. Automatická tvorba otázek z PDF vyžaduje Claude.

Otázky jde i vložit ručně: hra dá hotové zadání pro libovolnou AI, její odpověď se zkopíruje zpátky. Stejně se dají posílat balíčky mezi hráči.

## Ikona na ploše

Otevři hru na webu (GitHub Pages) a přidej ji na plochu: na iPhonu v Safari přes Sdílet a Přidat na plochu, na Androidu v Chromu přes nabídku a Přidat na plochu.

## Ovládání

| Akce | Mobil | Klávesnice |
| --- | --- | --- |
| Let | tažení prstem nahoru a dolů | šipky nebo W a S |
| Výběr odpovědi | navedení nebo ťuknutí | 1, 2, 3 |
| Odeslání psané odpovědi | tlačítko Odeslat | Enter |
| Pauza | tlačítko vpravo nahoře | P nebo Esc |

## Použité knihovny

[PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174 se načítá z cdnjs, písma Grandstander a Figtree z Google Fonts.
