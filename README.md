# Riskuj 🇨🇿

Kvízová hra inspirovaná pořadem **Máme rádi Česko-desková hra** pro 2–6 týmů. Aplikace běží kompletně offline v prohlížeči – žádný server, žádná instalace.

## Spuštění

Stáhněte `index.html` a otevřete ho v prohlížeči (dvojklik).

## Funkce

- 📂 Načítání otázek z **Excel (.xlsx)** nebo **CSV** souboru
- 👥 **2–6 týmů** s vlastními názvy
- 🗂️ Až **6 kategorií** – barevná mřížka s body
- 🖼️ Podpora **obrázků** u otázek (URL nebo lokální cesta)
- 🎯 Ruční správa skóre pomocí **+/−** tlačítek
- 🎨 Tmavý design optimalizovaný pro **promítání**

## Formát souboru s otázkami

| Sloupec | Popis | Příklad |
|---|---|---|
| Kategorie | Název kategorie (max 6) | `Zeměpis` |
| Otázka | Text otázky | `Hlavní město ČR?` |
| Odpověď | Správná odpověď | `Praha` |
| Body | Bodová hodnota | `100` |
| Obrázek | URL nebo cesta (nepovinné) | `https://...` |

Vzorový soubor `vzor_otazky.csv` obsahuje 30 otázek v 6 kategoriích.

## Screenshot

![Hlavní obrazovka](screenshot.png)
