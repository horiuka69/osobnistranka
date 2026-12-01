# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 (1 varování: `label-content-name-mismatch`) | 100 (0 chyb, 0 varování) |
| WAVE (Errors a Contrast Errors) | 0 Errors, 0 Contrast Errors (1 alert u `aria-label`) | 0 Errors, 0 Contrast Errors |
| W3C validátor (validator.w3.org) | 0 chyb | 0 chyb, 0 varování |
| Test klávesnicí | Lepivá hlavička na 640 px zakryla tlačítko při Shift+Tab | Celá stránka projde Tab / Shift+Tab / Enter, skip link funguje, fokus vždy viditelný |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Odkaz loga měl text „HM“, ale `aria-label` ho neobsahoval | Lighthouse (`label-content-name-mismatch`) | `59612ff` | 2.5.3 |
| Logo na 320 px (23 px) a odkazy v kontaktech (18 px) byly menší než 24×24 px | DevTools (měření rozměrů) | `e486c96` | 2.5.8 |
| Lepivá hlavička na 640 px zakryla zaostřený prvek při posunu zpět | Test klávesnicí (Shift+Tab) | `8fa6caa` | 2.4.11 |
| Skip link splýval v tmavém režimu a okraje karet měly kontrast pod 3 : 1 | DevTools (emulace dark mode) | `39e71c9` | 1.4.11 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Přeply se proměnné v `:root` na tmavé pozadí `#121212`, světlý text `#e8e8e8` a odkazy `#93c5fd`, posuvníky jsou tmavé | Ano |
| prefers-contrast: more | Černobílý text (21 : 1, AAA), odkazy podtržené (`#0000b3`), silnější okraje, přechod pozadí vypnutý; v kombinaci s dark mode bílý text na černé | Ano |
| prefers-reduced-motion: reduce | Animace karet, přechody odkazů a karet, posun při najetí i plynulé rolování jsou vypnuté | Ano |
| prefers-reduced-transparency: reduce | Poloprůhledné pozadí hlavičky, karet a tabulky se změnilo na plnou barvu, `backdrop-filter: none` | Ano |
| forced-colors: active | Karty, hlavička, tabulka a skip link mají viditelné okraje v systémové barvě `CanvasText`, fokus používá `Highlight` | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium 4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Obrázky u projektů mají popisný `alt`, dekorativní profilový obrázek má `alt=""`. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádný zvuk ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádné video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné video. |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantické tagy (`header`, `nav`, `main`, `section`, `article`, `address`, `footer`), nadpisy `h1`–`h3` bez přeskakování, tabulka má `caption`, `thead`, `tbody` a `th` se `scope`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá vizuálnímu pořadí na mobilu i desktopu. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Text se neodkazuje na prvky jen podle barvy, tvaru nebo polohy. |
| 1.3.4 | Orientation | AA | Splněno | Stránka neomezuje orientaci, funguje na výšku i na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje žádné formulářové pole. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené (ne jen barevné), fokus má viditelný rámeček `outline`. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Ve světlém i tmavém režimu je kontrast textu nad 13 : 1 a odkazů nad 6 : 1 (minimum je 4,5 : 1). |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti a mezery jsou v `rem`/`em`, při přiblížení na 200 % nic nezmizí ani se nepřekrývá. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text na stránce je běžný HTML text, ne obrázek textu. |
| 1.4.10 | Reflow | AA | Splněno | Na šířce 320 px (400 % z 1280 px) nemá stránka vodorovný posuvník, tabulka se posouvá jen ve svém obalu. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Rámeček fokusu (5 : 1 světlý, 11,5 : 1 tmavý) i okraje karet a tabulky (4,8 : 1 světlý, 7 : 1 tmavý) jsou nad 3 : 1. |
| 1.4.12 | Text Spacing | AA | Splněno | Otestováno v DevTools se zvětšeným `line-height`, `letter-spacing`, `word-spacing` a mezerou odstavců – nic se neořezává. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Stránka nemá tooltipy ani jiný vyskakovací obsah při najetí nebo zaměření. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy a posuvný obal tabulky jdou ovládat jen klávesnicí (Tab, Shift+Tab, Enter, šipky). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus projde celou stránkou tam i zpět a nikde se nezasekne. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá žádné jednoznakové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka nemá žádné časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Animace karet trvá 0,5 s, neopakuje se a při `prefers-reduced-motion: reduce` se vypne. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Na stránce nic nebliká. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je funkční skip link „Přejít na obsah“ vedoucí na `<main id="obsah" tabindex="-1">`. |
| 2.4.2 | Page Titled | A | Splněno | Dokument má `<title>Horia Marin – osobní stránka</title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu jde logicky shora dolů: skip link, navigace, tabulka, kontakt. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Všechny odkazy dávají smysl samy o sobě (např. „Profil horiuka69 na GitHubu“, „SPŠE Ječná“). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkový web, ne o sadu více stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Každá sekce má výstižný nadpis (`h1`–`h3`), tabulka má `caption` a hlavičky sloupců i řádků. |
| 2.4.7 | Focus Visible | AA | Splněno | `:focus-visible` nastavuje výrazný `outline: 0.1875rem solid var(--focus)`, nikde není `outline: none`. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Hlavička je lepivá až od `60em` a `scroll-padding-top` + `scroll-margin-top: 7rem` zajišťují, že nezakryje prvek se zaostřením. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje vícedotyková ani jiná složitá gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se spouštějí standardně až při puštění tlačítka myši. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text všech odkazů se shoduje s jejich přístupným jménem. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka se neovládá nakláněním ani pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce není žádný prvek ovládaný tažením. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Všechny odkazy v navigaci i kontaktech mají klikací plochu minimálně 24×24 CSS px. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Na elementu `html` je atribut `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Splněno | Stránka je v češtině; technické pojmy a vlastní názvy (HTML, CSS, JavaScript, Git, GitHub, Arduino) mají ve WCAG výjimku. |
| 3.2.1 | On Focus | A | Splněno | Zaměření prvku klávesnicí nevyvolá žádnou neočekávanou změnu. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné formulářové vstupy. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web má jedinou stránku, navigace je stále na stejném místě v hlavičce. |
| 3.2.4 | Consistent Identification | AA | Splněno | Prvky se stejnou funkcí (navigace, karty, odkazy) mají stejný vzhled i označení. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Jednostránkový web bez nápovědy opakující se na více stránkách. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není formulář. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce není formulář. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce není formulář. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neodesílá žádná data ani transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není vícekrokové zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá přihlašování. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity nativní HTML prvky (`a`, `nav`, `table`, `th`), posuvný obal tabulky má `role="region"` a `aria-labelledby`. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka dynamicky nezobrazuje žádné stavové hlášky. |
