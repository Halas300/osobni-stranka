# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 95 | 100 |
| WAVE (Errors a Contrast Errors) | 0 Errors, 5 Contrast Errors | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | Procházení klávesou Tab a Shift+Tab ověřeno, :focus-visible viditelné, bez zaseknutí | Procházení klávesnicí ověřeno bez problémů, viditelný fokus na všech interaktivních prvcích |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Nízký kontrast odkazů na světlém pozadí (5 Contrast Errors ve WAVE) | WAVE | `<DOPLŇ_HASH_Z_GIT_LOG>` | 1.4.3 |
| Kontrola a sjednocení kontrastu/interaktivních stavů při emulaci režimů | Emulace v DevTools a ruční kontrola | `<DOPLŇ_HASH_Z_GIT_LOG>` | 1.4.11 |
| Ověření čitelnosti a rozvržení při přiblížení (200 % / 400 %) a práci klávesnicí | Ruční testování v prohlížeči | `<DOPLŇ_HASH_Z_GIT_LOG>` | 1.4.10 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí a světlý text, zachovaná čitelnost a kontrast | Ano |
| prefers-contrast: more | Vysoký kontrast, výrazné okraje a podtržení odkazů bez rušivých efektů | Ano |
| prefers-reduced-motion: reduce | Vypnuté animace, plynulé posuny a hover posuny | Ano |
| prefers-reduced-transparency: reduce | Vypnutý blur/průhlednost a plné neprůhledné podklady | Ano |
| forced-colors: active | Systémové barvy (Canvas, CanvasText, LinkText, Highlight) a viditelný fokus | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Obrázky v HTML mají vyplněný alternativní text `alt` (potvrzeno i ve WAVE). |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce nejsou samostatné zvukové ani obrazové záznamy. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce nejsou předtočená videa se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce nejsou předtočená videa vyžadující zvukový popis nebo alternativu. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce nejsou předtočená videa se zvukovou stopou. |
| 1.3.1 | Info and Relationships | A | Splněno | Použity sémantické značky (`header`, `nav`, `main`, `section`, `article`, `footer`, nadpisy `h1`–`h3`, `table` se `caption`, `th` a `td`). |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v DOM odpovídá logickému čtení shora dolů a zleva doprava. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny a popisky na stránce nezávisí pouze na tvaru, barvě, velikosti nebo poloze. |
| 1.3.4 | Orientation | AA | Splněno | Rozvržení funguje na šířku i na výšku bez omezení orientace obrazovky. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce nejsou vstupní formulářová pole pro osobní údaje uživatele. |
| 1.4.1 | Use of Color | A | Splněno | Barva není jediným prostředkem rozlišení (odkazy mají podtržení/tučnost, struktura je jasná i bez barev). |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu a odkazů upraven v `style.css`, WAVE hlásí 0 Contrast Errors. |
| 1.4.4 | Resize Text | AA | Splněno | Použity relativní jednotky (`rem`, `%`), text se při zvětšení čitelně přizpůsobí. |
| 1.4.5 | Images of Text | AA | Splněno | Texty jsou tvořeny reálným HTML textem, nikoli obrázky textu. |
| 1.4.10 | Reflow | AA | Splněno | Stránka je responzivní (Grid/Flexbox, media dotazy) a při přiblížení se přizpůsobí bez rozbití obsahu. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Rámečky, oddělovače, prvky navigace a `:focus-visible` mají dostatečný kontrast i v režimech kontrastu. |
| 1.4.12 | Text Spacing | AA | Splněno | Řádkování (`line-height: 1.6`) a rozestupy umožňují čitelnost bez ořezávání či překrývání textu. |
| 1.4.13 | Content on Hover or Focus | AA | Splněno | Při najetí nebo zaměření se neobjevuje žádný zavíratelný/blokující plovoucí obsah přes jiný text. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy a interaktivní prvky jsou dostupné a ovladatelné klávesnicí (`Tab`, `Shift+Tab`, `Enter`). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při procházení klávesnicí nikde nevzniká klávesnicová past. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nedefinuje žádné jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou žádné časové limity ani automatické přesměrování. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Dekorativní animace pozadí hlavičky je jemná a v `prefers-reduced-motion: reduce` se vypíná. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Na stránce nedochází k blikání ani zábleskům. |
| 2.4.1 | Bypass Blocks | A | Splněno | Přítomen skip link (`.skip-link`) pro přeskočení navigace přímo na hlavní obsah. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný prvek `<title>` popisující obsah a autora. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá logickému toku stránky od skip linku a navigace přes sekce. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů v navigaci, projektech i kontaktech jasně určují cíl odkazu. |
| 2.4.5 | Multiple Ways | AA | Splněno | Stránku lze procházet přes horní navigaci, kotvy sekcí i přímé posouvání/vyhledání. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy sekcí a karet přehledně popisují obsah jednotlivých částí stránky. |
| 2.4.7 | Focus Visible | AA | Splněno | Styl `:focus-visible` zobrazuje zřetelný rámeček kolem aktuálně zaměřeného prvku. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Zaměřený prvek není trvale překryt fixní hlavičkou ani jiným prvkem. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Ovládání nevyžaduje složitá vícebodová ani tahová gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Běžné odkazy se aktivují standardním kliknutím/uvolněním bez nechtěné okamžité akce. |
| 2.5.3 | Label in Name | A | Splněno | Přístupné jméno prvků odpovídá viditelnému textu popisku. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Funkčnost stránky nezávisí na naklánění ani zatřesení zařízením. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce nejsou žádné prvky ovládané přetahováním (drag-and-drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační odkazy a tlačítka/odkazy mají dostatečnou klikatelnou plochu a rozestupy. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový prvek `<html>` má nastaven atribut `lang="cs"` (potvrzeno i ve WAVE). |
| 3.1.2 | Language of Parts | AA | Splněno | Části v jiném jazyce (např. anglické motto/výrazy) mají označený jazykový atribut `lang`. |
| 3.2.1 | On Focus | A | Splněno | Samotné zaměření prvku nezpůsobuje neočekávanou změnu kontextu ani odeslání. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou vstupní prvky formulářů měnící kontext při zadávání. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Hlavní navigace je na stránce jednotná a na stejném místě. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné prvky (např. odkazy na repozitáře/kontakty) jsou pojmenovány konzistentně. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka nemá dedikovaný mechanismus nápovědy či zákaznické podpory. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje formulář s validací vstupů a chybovými hlášeními. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje formulářová pole vyžadující popisky nebo instrukce k vyplnění. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formuláře, kde by se navrhovaly opravy chybných vstupů. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí právní, finanční ani datové transakce či mazání dat. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není vícestupňový proces ani formulář s opakovaným zadáváním údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá přihlašování ani ověřování identity uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Standardní HTML prvky a případné ARIA atributy (`aria-label` u navigace) mají správnou roli a jméno. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce nevznikají dynamické stavové zprávy vyžadující oznamování přes `role="status"` / `aria-live`. |