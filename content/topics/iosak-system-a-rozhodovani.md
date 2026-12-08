---
title: "Systém, model a manažerské rozhodování"
course: iosak
type: topic
tags: [iosak, rozhodovani]
sources: []
created: 2026-12-06
updated: 2026-12-08
---

# Systém, model a manažerské rozhodování

Firma se musí rozhodnout, kolik náhradních součástí koupit. Každá součást stojí 40. Pokud při poruše jedna chybí, stojí její výpadek 600. Čtyři součásti pokryjí i nejhorší scénář v příkladu, ale možná žádnou nepoužijeme. **Jak se rozhodneme, když budoucí počet poruch neznáme?**

## Varianty, stavy a kritéria

Počet nakoupených dílů si volí firma. To je **varianta**. Počet poruch se ukáže až později. To je **stav okolí**. Když porovnáváme varianty podle nákladů, jsou náklady naším **kritériem**.

| Co před rozhodnutím víme | Situace | Co můžeme spočítat |
|---|---|---|
| Víme, kolik poruch nastane. | Jistota | Přečteme náklad každého nákupu pro tento stav. |
| Známe nebo odhadneme pravděpodobnosti. | Riziko | Spočítáme průměrný náklad, vážený pravděpodobnostmi poruch. |
| Známe možné scénáře, ale nemáme jejich pravděpodobnosti. | Nejistota v užším smyslu | Můžeme omezit nejhorší účet nebo částku, o kterou bychom zbytečně přeplatili. |

Tady nás zajímá jeden nákup před daným obdobím. To je **statická úloha**. Kdyby nákup pokračoval a dnešní zásoba se přenášela do dalšího měsíce, sledovali bychom návaznost v čase v **dynamické úloze**. Rozhodnutí o nákupu je **dobře strukturované**, pokud máme známé možnosti, náklady a pravidla. U **špatně strukturované** úlohy se třeba teprve musíme dohodnout, jestli je důležitější cena, kvalita nebo rychlost.

## Příklad: kolik připravit náhradních součástí

Každý sloupec znamená jiný nákup, od nuly do čtyř dílů. Do nákladů počítáme nakoupené díly a výpadky, na které nezbyl díl. Koupíme-li jeden díl a nastanou dvě poruchy, zaplatíme $40+600=640$.

| Počet poruch | S1: 0 | S2: 1 | S3: 2 | S4: 3 | S5: 4 |
|---|---:|---:|---:|---:|---:|
| 0 | 0 | 40 | 80 | 120 | 160 |
| 1 | 600 | 40 | 80 | 120 | 160 |
| 2 | 1 200 | 640 | 80 | 120 | 160 |
| 3 | 1 800 | 1 240 | 680 | 120 | 160 |
| 4 | 2 400 | 1 840 | 1 280 | 720 | 160 |

![[iosak-rozhodovaci-matice.png|Nákladová tabulka se zvýrazněnými nejlepšími a nejhoršími náklady jednotlivých variant.]]

### Waldovo kritérium

**Kolik nejvýš zaplatíme při každém nákupu?** Začneme vlevo u S1. Nemáme žádný díl, takže při čtyřech poruchách zaplatíme čtyři výpadky, celkem 2 400. Stejným způsobem najdeme nejvyšší náklad v dalších sloupcích.

| Varianta | Nejvyšší náklad |
|---|---:|
| S1 | 2 400 |
| S2 | 1 840 |
| S3 | 1 280 |
| S4 | 720 |
| S5 | 160 |

Z těchto nejhorších účtů vybereme nejnižší. Podle **Waldova kritéria** tedy firma zvolí **S5**, pokud chce, aby se účet za žádného z uvažovaných stavů nedostal nad 160. Pravděpodobnosti poruch k tomu nepotřebuje.

> [!example] Změň podmínku
> Co by v příkladu s náhradními díly vybral Wald, kdyby mohly nastat nejvýše dvě poruchy?
>
> **Řešení:** Započteme jen první tři řádky. Jejich maxima po sloupcích jsou 1 200, 640, 80, 120 a 160. Vyhrává S3 s nejhorším nákladem 80. Počítáme stejným pravidlem pro menší množinu možných stavů.

### Bayesovo kritérium

V devíti případech z deseti žádná porucha nenastane. Který nákup bude mít nejnižší náklady v průměru?

Začneme vlevo u **S1, nákupu nula dílů**. Každý možný účet vynásobíme pravděpodobností daného počtu poruch. Při jedné poruše je to $600\cdot0{,}05=30$. Projdeme všech pět řádků shora dolů.

| Poruchy | Náklad u S1 | Pravděpodobnost | Příspěvek k průměru |
|---|---:|---:|---:|
| 0 | 0 | 90 % | 0 |
| 1 | 600 | 5 % | 30 |
| 2 | 1 200 | 3 % | 36 |
| 3 | 1 800 | 1 % | 18 |
| 4 | 2 400 | 1 % | 24 |
| **Součet** | | **100 %** | **108** |

Součet je **očekávaný náklad** u S1. Pokračujeme zleva doprava. U S2 platíme 40 už bez poruchy, takže první příspěvek je $40\cdot0{,}90=36$. Sečteme všech pět příspěvků a postup zopakujeme u S3 až S5.

| Varianta | Očekávaný náklad |
|---|---:|
| S1 | 108 |
| S2 | 88 |
| S3 | 98 |
| S4 | 126 |
| S5 | 160 |

Podle **Bayesova kritéria** vychází **S2** s nejnižším očekávaným nákladem 88. Je to průměr při opakování, jednotlivé účty se řídí skutečným počtem poruch.

### Jak spočítat Laplace, Hurwicz a Savage

- **Laplace.** Všem pěti stavům dáme stejnou váhu. V prvním sloupci S1 vyjde $(0+600+1200+1800+2400)/5=1200$. Porovnáme průměry všech sloupců a vybereme nejnižší.
- **Hurwicz.** V každém sloupci vezmeme nejlepší a nejhorší náklad. U S1 jsou to 0 a 2 400. Při stejných vahách vychází 1 200. V zadání si ověř, jestli uvedená váha patří nejlepší, nebo nejhorší hodnotě.
- **Savage.** Spočítáme, o kolik bychom přeplatili proti nejlepší volbě, kdybychom počet poruch znali předem. V řádku pro jednu poruchu je nejlevnější koupit jeden díl za 40. Odečtením 40 od každého účtu v tomto řádku dostaneme **560, 0, 40, 80, 120**. To jsou hodnoty **lítosti**. Stejně zpracujeme další řádky. Potom v každém sloupci najdeme největší lítost a z těchto maxim vybereme nejmenší. Vyjde S5 s hodnotou 160.

U tabulky zisků znamená větší číslo lepší výsledek. Wald tedy vezme nejvyšší z nejmenších zisků jednotlivých variant, Bayes nejvyšší očekávaný zisk. Lítost je rozdíl mezi nejlepším ziskem pro daný stav a ziskem zvolené varianty.

### Srovnání rozhodovacích pravidel

| Kritérium | Co počítáme u nákladů | Výsledek v příkladu |
|---|---|---|
| Optimistické | Nejnižší náklad každé varianty, potom nejmenší z nich | S1, minimum 0 |
| Waldovo | Nejvyšší náklad každé varianty, potom nejmenší z nich | S5, maximum 160 |
| Laplaceovo | Prostý průměr nákladů každé varianty, tedy stejná váha všech stavů | S5, průměr 160 |
| Hurwiczovo | Vážený průměr nejlepšího a nejhoršího nákladu | Při stejných vahách S5, hodnota 160 |
| Savageovo | Největší rozdíl proti nejlepší volbě v daném stavu, potom nejmenší z těchto rozdílů | S5, největší lítost 160 |
| Bayesovo | Průměr nákladů vážený pravděpodobnostmi stavů | S2, očekávaný náklad 88 |

## Příklad: strom manažerských variant

Firma volí, jestli klávesnice vyrobí nebo koupí. Objem prodeje v době volby nezná. Předpokládejme pravděpodobnosti 0,2 pro nízký, 0,5 pro střední a 0,3 pro vysoký prodej.

![[iosak-strom-variant.png|Strom vede od volby způsobu dodávky přes možné úrovně prodeje k výslednému zisku. Očekávaný zisk vychází nejvyšší pro zahraniční nákup.]]

1. **Najdi, kde rozhodujeme a kde jen čekáme na výsledek.** Na začátku firma vybírá způsob dodávky. O tom, jaký bude prodej, potom rozhodne trh.
2. **Spočítej každou volbu od konců větví zpět.** Začni vlastní výrobou. Na koncích větví jsou zisky −15, 10 a 55 tisíc Kč. Po vynásobení příslušnými pravděpodobnostmi sečteš $-3+5+16{,}5=18{,}5$ tisíce Kč. Stejně spočítej obě nákupní varianty.
3. **Vrať se k místu volby.** Z porovnaných průměrů vyber nejvyšší. V tomto příkladu je to zahraniční dodavatel. Vlastní výroba má sice nejvyšší možný jednotlivý zisk 55 tisíc Kč, ale jen při vysokém prodeji.

Částky v tabulce jsou v tisících korun.

| Volba | Nízký prodej | Střední prodej | Vysoký prodej | Očekávaný zisk |
|---|---:|---:|---:|---:|
| Vlastní výroba | −15 | 10 | 55 | 18,5 |
| Zahraniční dodavatel | 10 | 30 | 25 | 24,5 |
| Domácí dodavatel | 5 | 20 | 40 | 23 |

Tento strom pomáhá porovnávat důsledky rozhodnutí. [[iosak-klasifikacni-stromy|Klasifikační strom]] například zařadí dodavatele do rizikové třídy podle údajů o něm.

## Systém a model

Podívej se na expedici jako na celek. Přijde objednávka, sklad vychystá zboží, balírna ho zabalí a vznikne zásilka. Tomuto celku říkáme **systém**. Prvky jsou například sklad, balírna a lidé, kteří v nich pracují. Vazby určují, komu kdo předá zboží nebo informaci. Objednávka může být vstup ze systému prodeje a zásilka výstup k zákazníkovi.

Chceme-li zjistit, co expedici zdržuje, zaznamenáme třeba čekání, čas vychystávání a balení. Z vybraných údajů sestavíme **model**. Pro výpočet ceny zásilky bychom o téže expedici potřebovali jiné údaje, například hmotnost zboží nebo ceník. Model proto posuzujeme podle otázky, kterou má zodpovědět.

- **Analýza** zkoumá, kde a proč vzniká zpoždění. **Syntéza** poskládá poznatky z jednotlivých pracovišť, abychom pochopili celkový čas expedice.
- **Chování systému** říká, jak se po změně vstupů změní jeho stav a výstupy. Pokud sklad při trvalém růstu poptávky sám upraví pravidlo objednávání podle nových údajů, jde o **adaptivní systém**.
- Při **systémovém přístupu** sledujeme změnu i za hranicí jednoho pracoviště. Zrychlení vychystávání může jen přesunout čekající zakázky před balírnu.

## Jak se model používá

1. **Polož měřitelnou otázku.** Kolik času mezi příchodem objednávky a odesláním zabere čekání?
2. **Popiš, co je pro ni důležité.** Změř časy, kapacity a pořadí prací. Přepiš je do tabulky, rovnic nebo programu.
3. **Prověř výpočet i předpoklady.** Vyzkoušej případ, který umíš spočítat ručně. Pak porovnej výsledek s průběhem skutečné expedice.
4. **Vylož výsledek pro rozhodnutí.** Pokud podle modelu většina čekání vzniká v balírně, porovnej úpravu její kapacity s jinými variantami.

## Typy údajů v modelu

| Typ | Co vyjadřuje | Příklad |
|---|---|---|
| Nominální | Kategorie bez přirozeného pořadí | Druh výrobku |
| Ordinální | Kategorie s pořadím, ale bez zaručených stejně velkých rozdílů | Nízká, střední a vysoká závažnost |
| Kvantitativní | Číselné množství nebo měření | Počet kusů nebo délka trvání |

Kvantitativní údaj může být diskrétní, například počet kusů, nebo spojitý, například délka. U intervalové stupnice mají stejné rozdíly stejný význam, ale nula je smluvní. Příkladem je teplota ve stupních Celsia. Ve skladu můžeme zprůměrovat počty kusů. Kód druhu zboží slouží jen jako štítek kategorie.

## Manažerské funkce a role

| Pohled | Členění | Příklad |
|---|---|---|
| **Fayol – funkce správy** | Plánování, organizování, přikazování, koordinování a kontrola | Stanovit cíl a sladit práci útvarů. |
| **Sekvenční a průběžné funkce** | Na plánování, organizování, práci s lidmi, vedení a kontrolu průběžně navazuje analýza situace, rozhodování a realizace. | Vedoucí musí posoudit situaci při sestavování plánu i při kontrole odchylky. |
| **Mintzberg – mezilidské role** | Představitel, vedoucí a spojovací článek | Zastoupit organizaci při slavnostním jednání. |
| **Mintzberg – informační role** | Monitor, šiřitel informací a mluvčí | Informovat veřejnost o výsledku projektu jako mluvčí. |
| **Mintzberg – rozhodovací role** | Podnikatel, řešitel poruch, přidělovatel zdrojů a vyjednavač | Rozdělit rozpočet mezi týmy. |

Mluvčí pracuje s informacemi. Představitel plní reprezentační úlohu. Obě role mohou vystupovat navenek, ale liší se účelem jednání.

## Pravidla, simulace a citlivost na počáteční stav

- **Expertní systém.** Sklad může použít pravidlo „když se při příjmu najde poškozený obal, vyžádej kontrolu obsahu“. Systém na známá fakta použije připravené pravidlo a navrhne závěr.
- **Simulace.** Než sklad vymění objednávkové pravidlo, zkusíme v modelu obě pravidla při stejném průběhu poptávky. Sledujeme třeba chybějící zboží a objem držených zásob.
- **Deterministický chaos.** Ve vhodném modelu mohou dva téměř stejné počáteční stavy časem vést k velmi odlišnému průběhu, i když se vývoj řídí pevnými pravidly. K posouzení potřebujeme sledovat citlivost na počáteční stav, samotný nepravidelný graf nestačí.

## Související stránky

- [[iosak-linearni-programovani|Lineární programování, simplex a Řešitel]]
- [[iosak-predikce-casovych-rad|Predikce časových řad]]
- [[iosak-dolovani-z-dat|Dolování z dat a práce s textem]]
- [[iosak-klasifikacni-stromy|Klasifikace a rozhodovací stromy]]
