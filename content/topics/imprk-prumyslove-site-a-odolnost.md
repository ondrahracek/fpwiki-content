---
title: "Odolnost průmyslových sítí"
course: imprk
type: topic
tags: [imprk, redundance]
sources: []
created: 2026-12-11
updated: 2026-12-12
---
# Odolnost průmyslových sítí

Výpadek komunikace v továrně může zastavit část výroby, i když jsou samotné stroje v pořádku. Odolná síť proto potřebuje vhodné kabely a zařízení, náhradní cesty i plán, jak provoz obnovit. Samotné zdvojení prvku ještě nestačí: obě větve mohou záviset na jednom napájecím přívodu.

![[imprk-prumyslove-site-a-odolnost.mp4|Výukové video · 3 min 18 s]]

## Dostupnost a odolnost

**Dostupnost** vyjadřuje, zda lze službu použít, když ji potřebujeme. Ovlivňuje ji četnost poruch i doba opravy. U jednoduchého modelu opravovaného zařízení se používá vztah $A = MTBF/(MTBF + MTTR)$:

- **MTBF** (*Mean Time Between Failures*) je střední doba mezi poruchami.
- **MTTR** (*Mean Time To Repair*) je střední doba opravy.

Delší doba mezi poruchami a kratší oprava v tomto modelu zvyšují dostupnost. Výsledek ale automaticky nepopisuje celou službu: ta závisí na všech potřebných zařízeních a jejich propojení.

**Odolnost** znamená umět narušení předvídat, zvládnout a po něm obnovit provoz. Pomáhají dvě navazující oblasti:

- **Konstrukční odolnost** řeší provedení a zapojení: krytý konektor, odolný switch nebo náhradní trasu.
- **Provozní odolnost** zahrnuje i lidi, odpovědnosti, komunikaci, řízení incidentu a obnovu.

Náhradní trasa sama nemusí v krizi pomoci, pokud ji nikdo neudržuje a přepnutí nebylo vyzkoušeno.

**MCN** (*Mission Critical Networks*, sítě pro kritické úlohy) se navrhují tak, aby při poruše zachovaly potřebnou funkci nebo ji rychle obnovily. Požadavky se stanovují podle konkrétní aplikace: jinou dobu přerušení snese dohled a jinou řízení procesu. Odolnost proti poruše neznamená, že je systém odolný proti každé možné události.

![[imprk-tri-druhy-redundance.png|Redundance spojů, zařízení a napájení odpovídají na tři samostatné otázky]]

## Redundantní systémy a SPOF

**Redundance** je přidání náhradní cesty, zařízení nebo kapacity, která umožní pokračovat v provozu při poruše nebo údržbě. Náhradní část musí být schopná potřebnou funkci skutečně převzít. Přepnutí může nějakou dobu trvat; jeho průběh je třeba ověřit při zkouškách.

**SPOF** (*single point of failure*, jediný bod selhání) je součást, jejíž selhání zastaví sledovanou funkci. Jediný switch mezi řídicí stanicí a výrobní linkou může být SPOF. Dva switche riziko jeho poruchy omezí, pokud mají nezávislé cesty a napájení. Jestliže však oba napájí jediný přívod, zůstává společný bod selhání právě tam. Posuzuje se proto celá cesta včetně kabelů, zdrojů, konfigurace a společného prostředí.

Redundance provozních prvků není záloha dat: může pomoci pokračovat po poruše zařízení, ale sama nevrátí omylem smazaná či poškozená data. Obnovu dat řeší [[imprk-uloziste-zalohy-a-obnova|zálohování a obnova]].

## Redundance topologie

Topologie popisuje propojení zařízení. Představme si přerušený kabel mezi dvěma uzly:

- V **linii** se zařízení za poruchou mohou od zbytku sítě odpojit.
- V **kruhu** existuje alternativní trasa opačným směrem. Mechanismus řízení sítě může provoz převést na zbývající cestu.

![[imprk-redundance-site.png|Kruh poskytuje náhradní cestu při přerušení spoje]]

Kruh je třeba správně navrhnout a nastavit: neřízená smyčka by mohla síť zahltit. Doba obnovy musí vyhovovat aplikaci. Používají se proto protokoly pro správu redundantních cest nebo kruhové topologie.

Při zkoušce nestačí přerušit jeden kabel. Posuzuje se také porucha uzlu, společná kabelová trasa a kapacita cesty, která zůstane v provozu.

### Propojení dvou kruhů

Novou výrobní halu připojíme k páteřnímu kruhu vlastním výrobním kruhem. Podívejme se, co se stane, když vypadne horní přepínač výrobního kruhu.

**Oba spoje končí ve stejném přepínači.** I když vedou dva kabely, porucha společného přepínače odpojí výrobní kruh od páteře. Uvnitř každého kruhu se zbývající uzly stále mohou domluvit po zachované trase.

![[imprk-kruhy-jeden-prepinac.png|Hlavní i záložní spoj z páteřního kruhu končí na stejném přepínači výrobního kruhu. Jeho porucha odpojí oba mezikruhové spoje.]]

**Každý spoj končí v jiném přepínači v obou kruzích.** Při stejné poruše přestane fungovat horní spoj. Správně nastavená síť přepne komunikaci na dolní spoj přes zbývající dvojici přepínačů.

![[imprk-kruhy-dva-prepinace.png|Při poruše horního přepínače výrobního kruhu zůstává mezi kruhy dolní spoj přes dva funkční přepínače.]]

Takové propojení kruhů se označuje *ring coupling*. Při návrhu se ověřuje, že záložní cesta má potřebnou kapacitu, přepnutí nevytvoří neřízenou smyčku a obě cesty nemají společné místo selhání, například napájecí rozvaděč.

### Protokoly pro redundantní cesty

Mechanismy se liší způsobem obnovy:

- **RSTP** (*Rapid Spanning Tree Protocol*, rychlý protokol rozprostírajícího stromu) a kruhový **MRP** (*Media Redundancy Protocol*, protokol redundance média) obnovují použitelnou topologii po poruše.
- **HSR** (*High-availability Seamless Redundancy*, bezvýpadková redundance s vysokou dostupností) posílá dvě kopie rámce opačnými směry v kruhu.
- **PRP** (*Parallel Redundancy Protocol*, protokol paralelní redundance) posílá kopie po dvou nezávislých sítích.

![[imprk-hsr-a-prp.png|HSR vede dvě kopie rámce po opačných stranách jednoho kruhu. PRP vede dvě kopie po oddělených sítích A a B ke stejnému příjemci.]]

U HSR a PRP příjemce zpracuje první doručenou kopii a druhou zahodí. U pokryté poruchy se tak nečeká na přepnutí trasy. Přenos po zbývající trase má stále vlastní zpoždění.

## Redundance zařízení

Když selže switch nebo řadič, jeho funkci může převzít druhá jednotka. Při návrhu se ověřuje, zda mají jednotky nezávislé připojení a jak předání funguje.

Stejnou otázku řešíme při plánované údržbě: lze jednu jednotku odstavit jen tehdy, pokud zbývající sestava zvládne požadovanou zátěž.

V optickém řetězci může konkrétní zapojení využít **optický bypass**, který při výpadku napájení zprovozní přímou optickou cestu kolem postiženého prvku. Tím lze udržet spojení dál po řetězci. Přerušený kabel mimo toto přemostění vyžaduje jinou cestu.

## Redundance napájení

Dvě datové cesty nepomohou, pokud oba switche přestanou fungovat při výpadku stejného přívodu. Dva vstupy zařízení lze připojit k odděleným zdrojům a napájecím cestám. Návrh sleduje celou cestu ke zdroji energie včetně společných rozvaděčů.

UPS (*uninterruptible power supply*, nepřerušitelný zdroj napájení) dodává energii při výpadku vstupu po omezenou dobu. Může překlenout dobu do spuštění generátoru nebo umožnit bezpečné odstavení. Musí mít dostatečný výkon pro připojený odběr a baterie dostatek energie pro požadovanou dobu; tyto dvě vlastnosti nejsou totéž. Generátor navíc závisí na spuštění, palivu a údržbě.

Velkou UPS lze sestavit z více **výkonových modulů**. Každý modul je jednotka, která dodává část potřebného elektrického výkonu. Dva moduly zapojené paralelně mohou napájet stejný odběr společně. Při výpadku sítě berou energii z baterií a dál napájejí připojená zařízení.

### Kolik modulů udrží datový sál v provozu?

Představme si datový sál, jehož zařízení potřebují dohromady **2 MW**. Máme k dispozici moduly, z nichž každý dodá nejvýše **1 MW**. Dva funkční moduly tedy stačí pro celý sál. **N** označuje výkon potřebný pro celý odběr. Tady je to 2 MW, tedy výkon dvou modulů.

Co se stane, když jeden modul přestane fungovat? Můžeme mít modul navíc ve společné sestavě, nebo vytvořit dvě samostatné **napájecí větve**. Každá větev je vlastní cesta od zdroje k sálu. V zápisu **2 + 2** jsou dva moduly v první větvi a dva ve druhé.

| Zapojení | Počet modulů | Jakou poruchu zvládne |
|---|---|---|
| N+0 | 2 | Při poruše jednoho modulu zbývá jen 1 MW. |
| N+1 | 3 | Při poruše jednoho modulu dva zbývající stále dodají 2 MW. |
| 2N | 2 + 2 | Když vypadne celá větev, druhá dodá 2 MW. |
| 2(N+1) | 3 + 3 | Po výpadku celé větve a jednoho modulu ve druhé stále zbývají dva moduly pro celý sál. |

Zápis **2(N+1)** ukazuje, že v každé ze dvou větví je jeden modul navíc. Pro toto konkrétní zapojení se používá také označení **2N+1**.

Paralelní moduly mohou sdílet řízení nebo sběrnici. Záloha modulu tedy chrání proti jeho výpadku, zatímco porucha společné sběrnice může vyřadit všechny moduly v dané větvi. U oddělených větví záleží na nezávislosti celé napájecí cesty.

**Distribuovaná redundance** rozděluje zálohu mezi více větví. U řešení se společnou zálohou může systém zvaný *catcher* převzít zátěž některého z primárních systémů. Rozsah zálohy se ověřuje podle skutečného zapojení a dostupné kapacity.

## Příklady návrhu

V čistírně odpadních vod propojujeme samostatné technologické objekty. Nabízejí se dvě uspořádání:

- **Hvězda** soustřeďuje komunikaci do centrálního bodu. Jeho porucha ohrozí připojené větve.
- **Kruh** přidává alternativní trasu. Při rozšíření je nutné ověřit, zda nové propojení nezavádí další jediný bod selhání.

V některých areálech může kruh potřebovat méně kabeláže než samostatné trasy do středu. Záleží na umístění uzlů a použitelných trasách. Odolnost se ověřuje podle skutečného provedení a přepnutí.

Ve slévárně může síť vznikat postupně za provozu. Páteřní uzly lze propojit optickým kruhem a podružné rozvaděče připojit k příslušným uzlům. Návrh musí počítat s prachem, mechanickou ochranou kabelů, napájením a dohledem. Bezdrátové pokrytí mobilních pracovišť se posuzuje podle podmínek haly.

Je třeba také řídit komunikaci mezi průmyslovou a podnikovou sítí. Rozpočet odděluje projekt, komponenty, instalaci a konfiguraci. Lze tak posoudit, zda nabídka zahrnuje i práci potřebnou k bezpečnému uvedení spolupracujících zařízení do provozu.

Souvislost síťové infrastruktury s řízením procesu vysvětluje [[imprk-scada|SCADA a řízení]], podpůrné systémy a dostupnost služeb pak [[imprk-datova-centra|datová centra]].

## Reference

- [IEC 62439-3: průmyslové sítě s PRP a HSR](https://webstore.iec.ch/en/publication/64423)
- [Schneider Electric: konfigurace systémů UPS](https://www.se.com/nl/en/download/document/SPD_SADE-5TPL8X_EN/)
- [Eaton: modulární UPS a paralelní zapojení](https://www.eaton.com/content/dam/eaton/markets/buildings/eaton-critical-power-guide-brochure-br153154en.pdf#page=11)
