# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 / 100 (Desktop) | 100 / 100 (Desktop) |
| WAVE (Errors a Contrast Errors) | 0 Errors, 0 Contrast Errors, 0 Alerts | 0 Errors, 0 Contrast Errors, 0 Alerts |
| Test klávesnicí | Skip-link funguje, fokus je viditelný | Vše stejné |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Samostatné odkazy v kartách projektů a kontaktech měly výšku klikací plochy pod 24 px | Ruční kontrola pravidel WCAG 2.2 | `HASH_1` | 2.5.8 |
| Anglické názvy projektů a her neměly atribut `lang="en"` | Test čtečkou obrazovky a ruční kontrola HTML | `HASH_2` | 3.1.2 |
| Odkaz na GitHub v kontaktech měl nejednoznačný text `x2sushy` | Ruční kontrola srozumitelnosti odkazů | `HASH_3` | 2.4.4 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Přepnutí do tmavého barevného schématu s čitelným kontrastem | Ano |
| prefers-contrast: more | Černý text na bílém pozadí, silnější okraje | Ano |
| prefers-reduced-motion: reduce | Vypnutí plynulého rolování a zkrácení CSS přechodů | Ano |
| prefers-reduced-transparency: reduce | Nic se nezměnilo, jelikož nemá žádné průhledné nebo rozmazané oblasti | Ano |
| forced-colors: active | Použití systémových barev, zachování viditelných okrajů a fokusu | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky v `index.html` mají popisný atribut `alt`. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádný předtočený zvukový ani video obsah. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předtočené video se zvukovou stopou. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předtočené video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není žádný živý audio/video přenos. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné předtočené video. |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantické značky, hierarchie nadpisů `h1`–`h3` a tabulka s `caption`, `thead`, `th scope="col"` a `th scope="row"`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v DOM plně odpovídá vizuálnímu pořadí čtení na mobilu i desktopu. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny a odkazy v textu nespoléhají pouze na tvar, barvu, velikost ani polohu na obrazovce. |
| 1.3.4 | Orientation | AA | Splněno | Rozvržení využívá responzivní CSS Grid a neomezuje zobrazení na výšku ani na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce nejsou žádné vstupní formulářové prvky. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou odlišeny nejen barvou, ale i umístěním v tlačítkách/kontextu. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu vůči pozadí přesahuje 4,5 : 1 ve světlém i tmavém režimu (ověřeno nástroji Lighthouse a WAVE). |
| 1.4.4 | Resize Text | AA | Nesplněno | Při zvětšení textu na 200 % dochází ke přetékání obsahu. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text je zapsán přímo v HTML; obrázky obsahují pouze fotografie koček a náhledy her. |
| 1.4.10 | Reflow | AA | Splněno | Při šířce `320 px` (ekvivalent 400% zoom) se obsah přeskupí do jednoho sloupce bez vodorovného posuvníku. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ohraničení karet, tlačítek navigace, buněk tabulky i indikátor fokusu mají kontrast alespoň 3 : 1. |
| 1.4.12 | Text Spacing | AA | Splněno | Rozvržení v CSS Grid i karty se přizpůsobí úpravě `line-height: 1.5`, `letter-spacing: 0.12em` a `word-spacing: 0.16em` bez oříznutí textu. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce se při najetí myší ani při fokusu nezobrazuje žádný dodatečný překryvný obsah. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy v navigaci, kartách projektů i kontaktech jsou plně ovladatelné klávesnicí. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při procházení stránky klávesami fokus nikde neuvízne. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá žádné vlastní jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce není žádný časový limit pro čtení ani interakci. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na stránce není žádný automaticky běžící, blikající ani posouvající se obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádné blikající prvky. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku `body` je odkaz `<a class="skip-link" href="#obsah">Přejít na obsah</a>` pro přeskočení navigace. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný titulek. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu klávesou `Tab` postupuje logicky od skip-linku přes navigaci po sekce hlavního obsahu. |
| 2.4.4 | Link Purpose (In Context) | A | Nesplněno | Odkaz na GitHub nemá plně jasný popisek. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkovou prezentaci (single-page), nikoli web složený z více samostatných stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Všechny sekce i projekty mají jasné a popisné nadpisy. |
| 2.4.7 | Focus Visible | AA | Splněno | V `css/style.css` je definován výrazný rámeček `:focus-visible`. |
| 2.4.11 | Focus Not Obscured (Minimum) | AA | Splněno | Stránka nepoužívá žádné fixní lišty, které by mohly zakrýt prvek s fokusem. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje žádná vícedotyková gesta ani tahy po dráze. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Všechny odkazy se aktivují až při uvolnění tlačítka myši/dotyku. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text všech odkazů se plně shoduje s jejich přístupným názvem. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nevyužívá ovládání pohybem ani nakláněním zařízení. |
| 2.5.7 | Dragging Movements | AA | Nevztahuje se | Na stránce není žádná funkce založená na přetahování prvků. |
| 2.5.8 | Target Size (Minimum) | AA | Nesplněno | Samostatné odkazy v kartách a kontaktech nemají klikací plochu alespoň `24 × 24 px`. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový element `<html>` má nastavený atribut `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Nesplněno | Cizojazyčné názvy projektů a technologií v textu nejsou označeny atributem `lang="en"`. |
| 3.2.1 | On Focus | A | Splněno | Zaměření jakéhokoli odkazu klávesou `Tab` nezpůsobí přesměrování ani neočekávanou změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné formulářové prvky měnící nastavení nebo kontext. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Jde o jednostránkový web s jedinou hlavní navigací v hlavičce. |
| 3.2.4 | Consistent Identification | AA | Splněno | Odkazy na repozitáře projektů na GitHubu jsou pojmenovány jednotným formátem `GitHub - Název`. |
| 3.2.6 | Consistent Help | A | Splněno | Kontaktní údaje jsou umístěny na stálém místě v sekci `Kontakt` v dolní části stránky. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje žádné formuláře ani vstupní pole. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje žádné formuláře vyžadující uživatelský vstup. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje žádné formuláře s validací vstupu. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neumožňuje odesílání právních, finančních ani uživatelských dat. |
| 3.3.7 | Redundant Entry | A | Nevztahuje se | Stránka neobsahuje vícekrokový proces se zadáváním údajů. |
| 3.3.8 | Accessible Authentication (Minimum) | AA | Nevztahuje se | Stránka neobsahuje přihlašovací proces ani ověřování uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Všechny odkazy, tabulka, nadpisy i orientační body používají nativní sémantické HTML prvky se správným názvem a rolí. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka dynamicky negeneruje žádné stavové zprávy ani oznámení bez změny fokusu. |