---
title: "IoT, průmyslová data a jejich bezpečnost"
course: imprk
type: topic
tags: [imprk, iot, blockchain]
sources: []
created: 2026-12-11
updated: 2026-12-12
---
# IoT, průmyslová data a jejich bezpečnost

Motor se během směny postupně zahřívá. Čidlo posílá měření do aplikace pro údržbu a obsluha z průběhu pozná, že je čas motor zkontrolovat. Rozhodnutí závisí na čidle, spojení i tom, zda je údaj správný a dorazí včas.

![[imprk-iot-a-prumyslova-data.mp4|Výukové video · 3 min 3 s]]

## IoT a průmyslové IoT

- **IoT** (*Internet of Things*) — internet věcí. Fyzická zařízení mohou měřit okolí, zpracovávat a předávat údaje nebo podle povelu něco udělat. Senzor, brána a aplikace mohou spolupracovat v uzavřené síti.
- **IIoT** (*Industrial Internet of Things*) — průmyslový internet věcí. Stejný princip ve výrobě, energetice nebo dopravě. Když se výsledek používá k řízení stroje, chyba nebo zpoždění může zastavit výrobu nebo ohrozit lidi a zařízení.

Jedno zařízení může spojit měření, výpočet, komunikaci, ovládání, uživatelské rozhraní i ochranu. Jiné plní jedinou úlohu. V průmyslu proto kromě důvěrnosti a integrity hlídáme dostupnost, předvídatelnou odezvu a bezpečný stav při poruše. Fyzické dopady mohou mít i chyby spotřebních zařízení.

## Síť věcí a cesta dat

![[imprk-iot-a-prumyslova-data.png|Příklad ochrany měření v zařízení, při přenosu a při zpracování v aplikaci]]

**NoT** (*Network of Things*, síť věcí) popisuje části propojeného systému a jejich spolupráci. U motoru lze sledovat cestu jednoho měření:

1. **Senzor** změří teplotu. Podle identity a umístění víme, ze kterého motoru údaj pochází.
2. **Koncentrátor nebo brána** sbírá zprávy. Brána může překládat mezi technologiemi, předzpracovat data nebo řídit povolená spojení.
3. **Komunikační kanál** doručí údaj po kabelu nebo bezdrátově.
4. **Externí služba nebo prostředek** (*eUtility*, *external utility*) poskytne potřebnou funkci, třeba uloží měření do databáze.
5. **Rozhodovací prvek** (*decision trigger*) porovná údaj s pravidlem nebo jej vyhodnotí modelem. Může upozornit obsluhu a v odpovídajícím návrhu také spustit akci.

**Spolehlivost** řeší, jestli cesta splní svou funkci například při výpadku napájení brány. **Bezpečnost** řeší také neoprávněnou změnu zprávy. V obou případech může aplikace zobrazit nesprávný stav. Při návrhu proto sledujeme záložní cesty i společná místa selhání, například napájení dvou bran.

## Bezpečnost IoT od zařízení po data

Samotné zamčení skříně s čidlem nezabrání tomu, aby někdo změnil údaje v cloudu. **Celostní ochrana IoT** spojuje opatření v šesti oblastech, které si můžeme ukázat na měření teploty motoru.

1. **Hardware.** Skříň s čidlem chráníme před fyzickým zásahem. Už při výběru zařízení zvažujeme, jak půjde v hale bezpečně umístit a provozovat. To je součást *security by design*, zabezpečení od návrhu.
2. **Zařízení.** Evidujeme vlastníka, umístění a účel. Při připojení ověřujeme identitu čidla. Každé má vlastní přístupové údaje a používá jen potřebné funkce. Sdílené tovární heslo změníme před připojením.
3. **Software.** Opravujeme známé zranitelnosti ve firmwaru a dalším softwaru. Ověříme dobu podpory od výrobce a aktualizaci nejdřív vyzkoušíme mimo běžící výrobu nebo v režimu určeném k testování. U zařízení bez podpory zvažujeme oddělenou ochranu nebo výměnu.
4. **Aplikace.** Operátor smí číst měření, správce může měnit nastavení. Chráněná rozhraní aplikace ověřují identitu a kontrolují, jaké údaje a operace daný účet potřebuje.
5. **Cloud.** U cloudové služby chráníme účty a nastavení, aktualizujeme části v naší správě a sledujeme události. S poskytovatelem máme určené odpovědnosti. Bezpečnost cloudové služby probírá ISO/IEC 27017.
6. **Data.** Řídíme přístup k měřením, správu klíčů, dobu uchování a obnovu. Sbíráme jen potřebné údaje. Třeba pohyb stroje může nepřímo prozradit přítomnost obsluhy. Ochranu osobně identifikovatelných údajů, které pro zákazníka zpracovává poskytovatel veřejného cloudu, řeší ISO/IEC 27018. [[imprk-cloud-a-ochrana-dat#bezpečnost-cloudové-služby-a-ochrana-osobních-údajů|Rozdíl mezi oběma normami]]

**Přenos ochranu propojuje.** Síť čidel oddělíme, omezíme povolené směry komunikace a podle možností šifrujeme spojení a ověřujeme protistranu. Při zavedení filtru sledujeme, jak ovlivní dostupnost a odezvu.

Když už čidlo při výrobě nic neměří a nepotřebuje ho ani bezpečnostní funkce, **vypneme ho nebo odpojíme od sítě**. Zmenšíme tím počet dostupných zařízení, která lze napadnout. Při definitivním vyřazení ho také odebereme ze správy, zneplatníme jeho přístupové údaje a bezpečně odstraníme uložená data.

Změny v průmyslu naplánuj tak, aby stroj mohl v případě problému přejít do bezpečného stavu. Porucha čidla, podvržené měření i nedostupná aplikace mohou obsluhu připravit o správnou informaci. Kompromitované zařízení se navíc může stát součástí **botnetu**, skupiny zneužitých zařízení, která společně zahltí i cizí službu.

## Velká data a analytika

Měření teploty dává větší smysl s údajem, **odkud a z jakého času je**. To jsou **metadata**. Pokud závod přidá mnoho čidel, obraz a provozní záznamy, naráží na objem, rychlost příchodu i různorodost dat. **Big Data**, velká data, jsou data, se kterými si běžné postupy kvůli těmto vlastnostem přestávají stačit poradit.

| Druh analytiky | Otázka u přehřívajícího se motoru |
|---|---|
| **Deskriptivní** | Co se stalo? Kdy teplota stoupla a jaké byly prostoje? |
| **Prediktivní** | Co se může stát? Jak se teplota pravděpodobně vyvine? |
| **Preskriptivní** | Co lze udělat? Vyplatí se zpomalit výrobu nebo naplánovat odstávku při daných omezeních? |

Data se nejdřív shromáždí a připraví. Model se vytvoří, ověří, nasadí a sleduje při změně provozu. Předpověď je odhad a doporučení závisí na cíli i kvalitě modelu. **V reálném čase** znamená, že výsledek dorazí do lhůty, ve které je ještě užitečný.

Ochrana zahrnuje čidla, přenos, infrastrukturu, úložiště, analytické nástroje i přístup k výsledkům. Doplňují se oprávnění, šifrování, záznam činností a zálohy. **Privacy by design** znamená navrhovat ochranu soukromí už při volbě údajů a účelu. Pomůže omezení sběru, oddělení účelů nebo agregace. Při anonymizaci je potřeba posoudit, zda osobu odhalí spojení s jinými dostupnými údaji.

## Blockchain a důvěra v záznamy

Výrobce a odběratel chtějí společně evidovat, které kontroly díl absolvoval. **Blockchain** je sdílená kniha, v níž se přijaté záznamy ukládají do bloků.

![[imprk-blockchain.png|Blok B nese otisk předchozího bloku A, blok C nese otisk bloku B]]

1. Účastník navrhne záznam. Uzly ho ověří podle pravidel sítě.
2. Přijaté záznamy se uloží do bloku. Blok odkazuje na kryptografický otisk předchozího bloku. Změna staršího obsahu změní jeho otisk a naruší vazbu.
3. Podle **konsensu** uzly přijmou společný stav knihy. Odolnost proti přepisu závisí na zvoleném mechanismu a předpokladech sítě.

Ve veřejné síti se může účastnit širší okruh lidí. V síti s omezenými oprávněními pravidla určují, kdo smí číst, zapisovat a ověřovat. O přijetí bloků lze rozhodovat například podle:

- **Proof of work**, prokázané výpočetní práce. V některých sítích se takto vytvářejí bloky těžbou.
- **Proof of stake**, vloženého podílu, který se používá při výběru ověřovatelů.
- **Proof of authority**, předem určených oprávněných ověřovatelů.

U záznamu o kontrole lze doložit návaznost, ale údaj z chybně kalibrovaného čidla se uloží stejně jako správný. Podpis prokazuje použití klíče. Vztah klíče ke konkrétní osobě se musí ověřit zvlášť. Ztracený či ukradený klíč, chyba aplikace nebo chytré smlouvy a napadené rozhraní mohou systém ohrozit.

**Soukromí.** Záznam ve veřejném řetězci může zůstat dlouho čitelný a spojitelný s člověkem. Citlivý obsah lze držet mimo řetězec s řízeným přístupem a v řetězci uložit jen jeho otisk, pokud to účel dovolí. Soukromí posuzujeme i u samotného otisku a metadat.

**BaaS** (*Blockchain as a Service*), blockchain jako služba, znamená, že část infrastruktury zajišťuje poskytovatel. Prověř správu klíčů a přístupů, ochranu aplikací, zálohování mimo službu i možnost samostatné obnovy. **SLA** (*Service Level Agreement*, dohoda o úrovni služby) popisuje, co poskytovatel v dostupnosti a podpoře smluvně slibuje. Repliky knihy samy nenahradí nezávislou zálohu dat.

Na propojení výroby a jejího digitálního modelu navazuje [[imprk-prumysl-4-0-a-digitalni-vyroba|Průmysl 4.0 a digitální výroba]].

## Reference

- [National Institute of Standards and Technology — Networks of Things](https://csrc.nist.gov/pubs/sp/800/183/final)
- [National Institute of Standards and Technology — Blockchain Technology Overview](https://csrc.nist.gov/pubs/ir/8202/final)
