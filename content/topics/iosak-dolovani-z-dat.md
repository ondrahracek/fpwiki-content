---
title: "Dolování z dat a práce s textem"
course: iosak
type: topic
tags: [iosak, datamining]
sources: []
created: 2026-12-06
updated: 2026-12-08
---

# Dolování z dat a práce s textem

V obchodě se sešly tisíce recenzí. Chceme zjistit, jestli se opakují stížnosti na zpožděné balíky. **Jak dostat věty jako „balík dorazil pozdě“ a „balíky dorazily pozdě“ do podoby, v níž se dají porovnat?**

## Co chceme z recenzí zjistit

| Co nás zajímá | Jakou úlohu řešíme |
|---|---|
| Patří tahle recenze mezi stížnosti na doručení? | **Klasifikace** přiřazuje předem známou kategorii. |
| O čem recenzenti píší nejčastěji? | **Analýza témat** hledá opakující se skupiny slov, které můžeme vyložit jako témata. |
| Jak zákazník doručení hodnotí? | **Analýza sentimentu** odhaduje vyznění textu. |

Hledání opakovaných vzorů v datech se říká **dolování z dat** (*data mining*). Při výběru dat se ptáme, koho skutečně zachycují. Recenze z jednoho obchodu mohou dobře popsat jeho zákazníky. Pokud chceme něco tvrdit o všech zákaznících, potřebujeme vědět, koho sběr vynechal.

## Jak připravit text

Slova „balík“ a „balíky“ chceme při počítání zahrnout do stejného sloupce. Obrázek ukazuje cestu od jedné recenze ke dvěma četnostem.

![[iosak-text-k-tokenum.png|Recenze „Balík dorazil. Balíky dorazily.“ se rozdělí na tokeny, převede na balík, dorazit, balík, dorazit a nakonec na dvě četnosti po dvou.]]

**Tokenizace** text rozdělí na slova nebo jiné jednotky. Tečky můžou vzniknout jako samostatné tokeny. Pro počítání slov je vynecháme a velká písmena převedeme na malá. Tvary slov sjednotíme neboli **normalizujeme**. **Lematizace** použije slovníkové tvary jako „balík“ a „dorazit“. **Stemming** může vrátit kmen, který samostatně jako slovo neexistuje.

**Stop slova** vynecháváme podle účelu. Při počítání věcných slov můžeme z „Balík je poškozený“ vynechat „je“. Pro sentiment je důležité třeba anglické „not“ v „not good“.

## Od tokenů k číslům

V tabulce je každá recenze jeden **dokument** a má vlastní řádek. Ve druhé recenzi se navíc objeví „pozdě“, proto potřebujeme třetí sloupec. V první recenzi toto slovo chybí, takže v jejím řádku stojí nula.

| Dokument po normalizaci | Četnost: balík | Četnost: dorazit | Četnost: pozdě |
|---|---:|---:|---:|
| balík, dorazit, balík, dorazit | 2 | 2 | 0 |
| balík, dorazit, pozdě | 1 | 1 | 1 |

Samotné četnosti slov ztrácejí pořadí. Když hledáme sousední slova, můžeme počítat také **bigramy**, dvojice sousedních tokenů, nebo **trigramy**, trojice. Z věty „balík dorazil pozdě“ vzniknou bigramy „balík dorazil“ a „dorazil pozdě“.

## Co můžeme z textu zjistit

Představ si, že chceme třídit nové recenze podle toho, zda si stěžují na doručení. Část recenzí nejdřív označí člověk.

1. **Vyber a rozděl recenze.** Vzorek má zachytit i méně časté typy stížností. Označené recenze rozděl na trénovací část a část pro ověření.
2. **Připrav vstup.** Slovník a případný výběr menšího počtu slov odvoď z trénovacích recenzí. Stejné sloupce potom použij i pro odloženou část.
3. **Natrénuj a ověř model.** Model sestav na trénovacích recenzích. Na odložených zjisti, kolikrát a v čem se spletl. Jak chyby číst, ukazují [[iosak-klasifikacni-stromy|klasifikační stromy a matice záměn]].
4. **Zkontroluj výsledek po nasazení.** Po změně způsobu doručení mohou zákazníci používat jiná slova. Z dalšího vzorku zjisti, jestli model stížnosti stále zachytí.

### Vyzkoušej si

Zapiš bigramy věty „zásilka dnes dorazila“.

**Řešení:** „zásilka dnes“ a „dnes dorazila“. „Zásilka dorazila“ přeskočí prostřední slovo, proto při tomto rozdělení mezi bigramy nepatří.

## Související stránky

- [[iosak-klasifikacni-stromy|Klasifikace a rozhodovací stromy]] – jak model přiřadí text do třídy a jak ověřit jeho chyby.
- [[iosak-temata-a-sentiment|Analýza témat a sentimentu]] – co se o obsahu a vyznění textu dozvíme po zpracování.
- [[iosak|Operační a systémová analýza]] – přehled předmětu.
