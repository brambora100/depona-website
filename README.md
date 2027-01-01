# DE.PO.NA Praha

Responzivní web pro pražskou firmu zabývající se kontejnerovou dopravou, odpady a prodejem kameniva. Návštěvník si může projít služby, porovnat ceny a otevřít dokumenty firmy.

![Úvodní stránka DE.PO.NA na počítači](docs/1380.png)

**Školní a portfoliová ukázka** · HTML a CSS · Bez instalace a bez serveru

## Jak si web prohlédnout

Stáhněte a rozbalte celý projekt. Otevřete [index.html](index.html) v prohlížeči. Pro načtení původního písma a části fotografií je potřeba internet.

[Zobrazit mobilní náhled](docs/390.png)

## Kde co upravit

| Soubor | Obsah |
| --- | --- |
| [index.html](index.html) | Úvod, přehled nabídky a odkazy na další stránky |
| [sluzby.html](sluzby.html) | Doprava, kontejnery a vozový park |
| [o-nas.html](o-nas.html) | Informace o společnosti |
| [cenik.html](cenik.html) | Ceník služeb a materiálů |
| [rozhodnuti.html](rozhodnuti.html) | Dokumenty a rozhodnutí v PDF |
| [kontakt.html](kontakt.html) | Kontaktní údaje a neaktivní ukázka formuláře |
| [assets/css](assets/css) | Sdílené styly a samostatný soubor pro každou stránku |
| [assets/images](assets/images) | Lokální fotografie nákladního auta |

## Co se změnilo oproti původní verzi

Původní Cloudflare Worker generoval stránky i obsluhoval poptávky. Tato verze odděluje obsah, styly, fotografie a dokumenty. Relativní odkazy fungují také v podadresáři GitHub Pages.

Kontaktní pole jsou zakázaná. Stránka neobsahuje odesílací formulář, Turnstile ani kód pro posílání e-mailů. Odkazy na telefon, e-mail a externí stránky zůstaly aktivní. Ceny a dokumenty zachycují stav dodaných podkladů.

## Kontrola před změnou

V kořeni projektu spusťte `node --test`. Testy prověří místní odkazy a ověří, že demo neobsahuje aktivní formulář ani skripty.
