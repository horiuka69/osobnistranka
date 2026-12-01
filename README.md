# Osobní stránka – Horia Marin

Jednoduchá osobní stránka v HTML a CSS se sekcemi O mně, Projekty, Dovednosti a Kontakt.

- Nasazená stránka: https://horiuka69.github.io/osobnistranka/
- Zpráva o přístupnosti: [ACCESSIBILITY.md](ACCESSIBILITY.md)

## Media rules

| Pravidlo | Větev | Co se mění a proč |
| --- | --- | --- |
| Šířka okna (`min-width`) | `feature/sirka` | Základ je pro nejmenší displej, od 40em jde navigace do řádku a karty do 2 sloupců, od 60em jsou 3 karty vedle sebe a lepivá hlavička, od 80em se rozšíří kontejner, aby se stránka nikde neposouvala do strany. |
| Tmavý režim (`prefers-color-scheme`) | `feature/tmavy-rezim` | Při tmavém režimu se přepnou proměnné v `:root` na tmavé barvy a `color-scheme: light dark` v CSS i `<meta>` přizpůsobí posuvníky. |
| Vyšší kontrast (`prefers-contrast`) | `feature/vyssi-kontrast` | Přepne text a pozadí na černobílý kontrast 21 : 1 (WCAG AAA), podtrhne odkazy, zesílí okraje a vypne přechod za textem. |
| Omezený pohyb (`prefers-reduced-motion`) | `feature/omezeny-pohyb` | Vypne animaci karet, přechody odkazů i karet, jejich posun při najetí a plynulé rolování pro uživatele citlivé na pohyb. |
| Průhlednost (`prefers-reduced-transparency`) | `feature/pruhlednost` | Poloprůhledné pozadí hlavičky, karet a tabulky nahradí plnou barvou a vypne `backdrop-filter`, aby pozadí nerušilo text. |
| Vynucené barvy (`forced-colors`) | `feature/vynucene-barvy` | Zruší stíny a přidá viditelné okraje a fokus pomocí `border` a `outline` v systémových barvách (`CanvasText`, `Highlight`). |
| Kombinace (tmavý režim + vyšší kontrast) | `feature/vyssi-kontrast` | Když je zapnutý tmavý režim i vyšší kontrast zároveň, použije bílý text na černém pozadí a světle modré odkazy, aby vyšší kontrast nepřepsal tmavé schéma na světlé. |
