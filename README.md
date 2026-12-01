# Osobní stránka – Jiří Halásek

Osobní webová prezentace postavená na sémantickém HTML5, přístupnosti (WCAG 2.2 AA) a responzivním CSS.

## Media rules

| Pravidlo | Co se mění a proč |
| :--- | :--- |
| Šířka okna (`@media (min-width: ...em)`) | Rozvržení přechází z jednosloupcového zobrazení na mobilu do dvousloupcového na širších obrazovkách a upravuje navigaci, aby stránka fungovala bez vodorovného posuvníku na všech velikostech displeje. |
| Tmavý režim (`@media (prefers-color-scheme: dark)`) | Proměnné v `:root` a související plochy přepínají na tmavé tóny při zachování dostatečného kontrastu, aby se stránka příjemně četla i v tmavém prostředí. |
| Vyšší kontrast (`@media (prefers-contrast: more)`) | Odstraňují se přechody a obrázky na pozadí, zvýrazňují se ohraničení a podtržení odkazů a nastavuje se maximální kontrast pro lepší čitelnost při zvýšených nárocích na kontrast. |
| Omezený pohyb (`@media (prefers-reduced-motion: reduce)`) | Vypínají se animace, plynulé přechody a posuny na hoveru i plynulé rolování, aby nedocházelo k nežádoucímu pohybu u uživatelů s citlivostí na animace. |
| Průhlednost (`@media (prefers-reduced-transparency: reduce)`) | Poloprůhledná pozadí a rozostření (`backdrop-filter`) se nahrazují plnými neprůhlednými barvami kvůli lepší čitelnosti při omezení průhlednosti. |
| Vynucené barvy (`@media (forced-colors: active)`) | Karty, odkazy, okraje i fokus se opírají o systémové barvy a zřetelné ohraničení (`border` a `outline`), aby ovládací prvky a struktura zůstaly jasně viditelné v režimu vysokého kontrastu systému. |
| Kombinace podmínek (`and`) | Spojení tmavého režimu a vyššího kontrastu zajišťuje ostrý kontrast a čisté pozadí bez efektů i ve chvíli, kdy má uživatel aktivní obě tyto preference najednou. |