# David Kopáček – osobní stránka

Osobní stránka s responzivním rozvržením a přístupností podle standardu WCAG 2.2 (úroveň A a AA).

## Nasazená verze

Web je dostupný na GitHub Pages: **https://x2sushy.github.io/<nazev-repozitare>/**

## Použitá media rules

| Media rule | Podmínka | Co mění na stránce |
| --- | --- | --- |
| Šířka okna | `min-width: 40em`, `60em`, `80em` | Přepíná mobilní jednosloupcové rozložení na dvousloupcovou galerii, širší tabulky a karty bez posuvníku. |
| Tmavý režim | `prefers-color-scheme: dark` | Přepíná proměnné barevného schématu na tmavé pozadí a světlý text s dostatečným kontrastem. |
| Vyšší kontrast | `prefers-contrast: more` | Zvyšuje kontrast barev, zesiluje rámečky, podtrhává odkazy a odstraňuje pozadí za textem. |
| Omezený pohyb | `prefers-reduced-motion: reduce` | Vypíná plynulé rolování a zkracuje animace i CSS přechody na minimum. |
| Průhlednost | `prefers-reduced-transparency: reduce` | Nahrazuje případná poloprůhledná pozadí a `backdrop-filter` plnou neprůhlednou barvou. |
| Vynucené barvy | `forced-colors: active` | Používá systémové barvy a zachovává viditelné okraje a fokus. |
| Kombinace režimů | `(prefers-color-scheme: dark) and (prefers-contrast: more)` | Zajišťuje vysoký kontrast při zapnutí obou režimů současně. |
