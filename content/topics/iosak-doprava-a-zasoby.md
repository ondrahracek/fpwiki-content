---
title: "Dopravní úloha a řízení zásob"
course: iosak
type: topic
tags: [iosak, optimalizace]
sources: []
created: 2026-12-06
updated: 2026-12-11
---

# Dopravní úloha a řízení zásob

Dva sklady mají rozvézt zboží dvěma odběratelům. Každá trasa stojí jinak a každý sklad má omezené zásoby. **Dopravní úloha** určí, kolik jednotek poslat po které trase, aby se pokryla poptávka při co nejnižším nákladu.

![[iosak-doprava-a-zasoby.mp4|Výukové video · 5 min 42 s]]

## Dopravní tabulka

Dva dodavatelé mohou dohromady poslat 50 kusů. Celková poptávka obou odběratelů je také 50 kusů. Uvnitř tabulky jsou sazby za přepravu jednoho kusu.

| | Odběratel 1 | Odběratel 2 | Nabídka |
|---|---:|---:|---:|
| Dodavatel A | 2 | 5 | 20 |
| Dodavatel B | 4 | 1 | 30 |
| Poptávka | 25 | 25 | 50 |

Nabídka je stejná jako poptávka, takže úloha je **vyrovnaná**.

## Vogelova aproximační metoda

### Rozvoz od dvou dodavatelů

**Která levná trasa by nám nejvíc chyběla, kdybychom ji nevyužili?** Pro prvního odběratele by přechod ze sazby 2 na 4 znamenal připlatit 2 za kus. Pro druhého by přechod z 1 na 5 zdražil kus o 4. Vogelova metoda podobně porovná dvě nejlevnější volby pro každý sklad.

![[iosak-vogelova-tabulka.png|Největší rozdíl mezi dvěma nejlevnějšími trasami je v druhém sloupci. Začínáme rozvozem z B druhému odběrateli.]]

1. **Porovnej nejlepší a druhou nejlepší sazbu.** Rozdílu říkáme **diference**. V řádcích A a B vyjde 3 a 3, ve sloupcích 2 a 4.
2. **Začni tam, kde ztráta levné volby nejvíc bolí.** Největší diference je 4 u druhého odběratele. Nejlevněji mu dodá B. Pošleme mu 25 kusů, tedy celou jeho poptávku. Z třiceti kusů v B zbude pět.
3. **Doplň chybějící dodávky.** Druhý odběratel je obsloužený. Prvnímu dodáme 20 kusů z A a zbývajících 5 z B. Když v tabulce zůstane víc voleb, diference přepočítáme jen z dosud dostupných tras a postup opakujeme.

Rozvoz stojí $25\cdot1+20\cdot2+5\cdot4=85$. Vogelova metoda takto hledá **počáteční přípustný plán**. Jestli je nejlevnější, ověříme zvlášť.

V této malé tabulce jde zkouška udělat přímo. Pošleme-li jeden kus z A druhému odběrateli místo prvnímu, musí B přesunout jeden kus opačně, aby oba odběratelé zůstali zásobení. A si připlatí $5-2=3$ a B dalších $4-1=3$. Každý jiný přípustný plán se od našeho liší takovým přesunem, takže 85 je minimum.

### Metoda severozápadního rohu

Začneme vlevo nahoře a pošleme tolik, kolik dovolí nabídka i poptávka. Po vyčerpání nabídky přejdeme do dalšího řádku, po naplnění poptávky do dalšího sloupce.

**Co se stane, když jen prohodíme sloupce odběratelů?** Vlevo nahoře teď stojí trasa z A k druhému odběrateli se sazbou 5. A mu pošle všech 20 kusů. B doplní pět a zbývajících 25 pošle prvnímu odběrateli.

V původním pořadí vychází náklad 85. Po prohození sloupců vyjde $20\cdot5+5\cdot1+25\cdot4=205$. Vogel v obou případech dá 85, protože vybírá podle sazeb.

### Když nejvyšší diference vyjde dvakrát

Představ si místo původních sazeb řádek A s hodnotami 1 a 4 a řádek B s hodnotami 6 a 9. Oba sloupce mají diferenci 5. Pokud se při shodě rozhoduje podle levnější dostupné sazby, vybereme 1. Při další shodě může rozhodnout předem zvolené pořadí.

Některá zadání hledají mezi shodnými řadami buňku, jejíž sazba je nejnižší v jejím řádku i sloupci. V tomto postupu jí říkají **sedlový bod**. Je-li takových buněk víc, může zadání předepsat největší součet diference řádku a sloupce. Řiď se konvencí úlohy.

### Chybějící zboží a zakázaná trasa

Při poptávce 50 kusů a nabídce 45 přidáme **fiktivního dodavatele** s pěti kusy. Co vyjde jako jeho dodávka, v praxi zůstane nepokryté. Pokud je naopak nabídka vyšší, přebytek zapisujeme k **fiktivnímu odběrateli**. Sazba může vyjadřovat náklad za nedodání či přebytek.

Na zakázanou trasu žádné zboží poslat nesmíme. Velmi vysoké sazbě v takové buňce se říká **prohibitivní sazba**. Pokud ji používáme místo přímého zákazu, zkontrolujeme, že výsledný rozvoz touto trasou opravdu nic neposílá.

## Zásoby a velikost objednávky

Ročně prodáme 1 200 kusů. Za každou objednávku zaplatíme 50 Kč bez ohledu na její velikost. Držet jeden kus celý rok stojí 3 Kč. **Velká objednávka šetří počet nákupů, malá objednávka šetří místo a peníze ve skladu.** Kde se náklady potkají?

V základním modelu **ekonomické velikosti objednávky (EOQ)** je poptávka známá a rovnoměrná, doplnění zásob okamžité a zboží nechybí. Optimální velikost vychází z roční poptávky $D$, nákladu na jednu objednávku $K$ a nákladu na roční držení jednoho kusu $h$. Všechny tři hodnoty jsou kladné.

$$
q^*=\sqrt{\frac{2KD}{h}}=\sqrt{\frac{2\cdot50\cdot1200}{3}}=200\ \text{kusů}.
$$

Co nákup po 200 kusech znamená pro sklad?

![[iosak-zasobovaci-cyklus.png|Zásoba po dodávce vyskočí na 200 kusů a za dva měsíce klesne k nule. Během cyklu je v průměru na 100 kusech.]]

- **Kolikrát objednáme?** Celoroční poptávka 1 200 dělená 200 kusy na dodávku dá šest objednávek. Za objednávání dáme $6\cdot50=300$ Kč.
- **Kolik držíme ve skladu?** Zásoba rovnoměrně klesá od 200 k nule, takže je v průměru 100 kusů. Skladování stojí $100\cdot3=300$ Kč ročně.
- **Kdy přijde další dodávka?** Jeden cyklus představuje šestinu roku, tedy dva měsíce. Za objednávání a držení dohromady zaplatíme **600 Kč ročně**.

### Výpočet velikosti a délky cyklu

| Co hledáme u objednávky $q$ kusů | Výpočet |
|---|---|
| Počet objednávek za rok | $D/q$ |
| Délka cyklu v letech | $q/D$ |
| Průměrná zásoba | $q/2$ |

Jestli je poptávka $Q$ za období délky $T$, cyklus má délku $Tq/Q$. Při optimální velikosti jsou minimální náklady na objednávání a držení $\sqrt{2KDh}$. Cena nákupu je při stejné poptávce a stálé ceně za kus pro všechny velikosti dávky stejná.

Když se podmínky mezi objednávkami nemění, pracujeme se **statickým modelem**. Pokud například v létě nastává vyšší poptávka a potřebujeme ji zohlednit v čase, volíme **dynamický model**. Podle úlohy můžeme plánovat jednu položku v jednom skladu nebo více položek a skladů.

## Procvičení

Poptávka je 800 kusů ročně. Objednávka stojí 40 Kč a držení kusu 4 Kč za rok. **Kolik kusů objednat, pokud se objednává jen v celých číslech?**

Vzorec dá $\sqrt{16000}\approx126{,}5$ kusu. Porovnej roční náklady obou sousedních celých množství. Rozepiš je jako náklad na objednávky $(800/q)\cdot40$ a náklad na držení $(q/2)\cdot4$. Po zaokrouhlení vyjdou obě varianty na 505,97 Kč, ale před zaokrouhlením je nepatrně levnější **126 kusů**.

## Související stránky

- [[operacni-vyzkum|Operační výzkum a snižování rizika]]
- [[iosak|Operační a systémová analýza]]

## Reference

- [Virginia Tech – objednací a skladovací náklady v modelu EOQ](https://ext.vt.edu/content/pubs_ext_vt_edu/en/420/420-148/420-148.html)
