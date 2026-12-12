---
title: "Průmyslové řízení a jeho bezpečnost"
course: imprk
type: topic
tags: [imprk, rizeni-rizik, kyberneticka-bezpecnost]
sources: []
created: 2026-12-11
updated: 2026-12-12
---
# Průmyslové řízení a jeho bezpečnost

Když v nádrži klesne hladina, snímač pošle měření regulátoru a ten může otevřít přítokový ventil. Operátor sleduje stav a podle potřeby zasáhne. Chybné měření, zpožděný povel nebo výpadek napájení může změnit to, co se skutečně děje s vodou v nádrži.

![[imprk-prumyslove-rizeni-a-bezpecnost.mp4|Výukové video · 3 min 39 s]]

![[imprk-prumyslove-rizeni-a-bezpecnost.png|Snímač hlásí hladinu regulátoru. Regulátor ovládá ventil, který mění přítok do nádrže.]]

## OT a průmyslové řídicí systémy

- **OT — Operational Technology.** Provozní technologie zahrnují stroje a zařízení, která sledují nebo ovlivňují fyzický proces.
- **ICS — Industrial Control System.** Průmyslový řídicí systém je součástí OT. V příkladu s nádrží zpracuje měření hladiny a ovládá přítok.

**U stroje**

- **PLC** (*Programmable Logic Controller*) — programovatelný automat. Podle údaje ze snímače řídí ventil.
- **RTU** (*Remote Terminal Unit*) — vzdálená jednotka. Předává údaje a povely mezi stanovištěm a dispečinkem. Může také řídit zařízení na místě.
- **IED** (*Intelligent Electronic Device*) — inteligentní elektronické zařízení pro měření, řízení nebo ochranu. Třeba relé, které vyšle povel k odpojení při poruše.

**V dispečinku**

- **SCADA** (*Supervisory Control and Data Acquisition*) — dohledové řízení a sběr dat. Systém sbírá měření, hlásí alarmy a předává povely obsluhy.
- **HMI** (*Human–Machine Interface*) — rozhraní člověk–stroj. Na obrazovce operátor vidí hladinu a může zadat povel.
- **Historian** uchovává údaje v čase, aby šlo zjistit, co se s hladinou dělo dřív.

V **DCS** (*Distributed Control System*, distribuovaný řídicí systém) je řízení rozdělené mezi spolupracující jednotky. Celou cestu mezi čidlem a operátorem rozebírá [[imprk-scada|SCADA a řízení]].

Podnikové **ICT** (*Information and Communication Technology*, informační a komunikační technologie) řeší třeba objednávky nebo plánování. Z OT mohou získávat výrobní údaje. Další měření přidávají propojená zařízení průmyslového internetu věcí **IIoT** (*Industrial Internet of Things*). Každé propojení přidává cestu pro data a závislost, kterou je potřeba chránit.

## Priority průmyslového řízení a komerčního ICT

Zpoždění při načtení objednávky se projeví čekáním. Pozdní povel ventilu může ovlivnit hladinu. Co je potřeba chránit nejvíc, závisí na důsledcích poruchy.

| Hledisko | Typické komerční ICT | Typické ICS |
|---|---|---|
| Výkon | Propustnost a přijatelná odezva. | U časově kritické úlohy musí reakce přijít ve stanovené lhůtě. To znamená **reálný čas**. |
| Dostupnost | Krátkou odstávku některých služeb lze naplánovat. | Odstávka může zastavit proces. Obnovu je potřeba koordinovat s provozem. |
| Ochrana | Často hlavně důvěrnost a integrita údajů. | Často hlavně dostupnost a integrita řízení a bezpečnost procesu. |
| Komunikace a životnost | Běžné podnikové protokoly a často rychlejší obměna zařízení. | I specializované či proprietární protokoly. Dlouho provozovaná zařízení omezují změny kvůli kompatibilitě a podpoře výrobce. |

**CIA** jsou tři vlastnosti, které bezpečnost chrání:

- **C — Confidentiality, důvěrnost.** K údajům se dostanou jen oprávnění lidé.
- **I — Integrity, integrita.** Měření hladiny a povel ventilu se cestou nezmění bez oprávnění.
- **A — Availability, dostupnost.** Operátor i regulátor mají potřebná data nebo službu včas k dispozici.

V průmyslu se někdy uvádí pořadí **AIC — Availability, Integrity, Confidentiality**. Začíná dostupností jako připomínkou, že přerušení řízení může zastavit celý proces. Konkrétní pořadí určí dopad poruchy.

Dostupnost pomáhá udržet náhradní **trasa, zařízení nebo napájení**. Dvě větve může vyřadit stejný rozvaděč, pokud jej sdílejí. [[imprk-prumyslove-site-a-odolnost|Odolnost průmyslových sítí]]

## Rizika a obrana do hloubky

- **Safety — provozní a funkční bezpečnost.** Co ochrání lidi, zařízení a okolí, když začne nádrž přetékat?
- **Security — zabezpečení systému.** Co zabrání neoprávněnému povelu, který by otevřel přítok?

**Hrozba** je možná příčina události, třeba chyba údržby nebo cizí zásah. **Zranitelnost** je slabina, například nechráněný přístup k regulátoru. **Riziko** zohledňuje, jak pravděpodobná je událost a co by způsobila.

V **SOC** (*Security Operations Center*, centrum bezpečnostního dohledu) se potkávají tři úlohy:

- **Řízení zranitelností** zjišťuje, které slabiny má naše zařízení.
- **Sledování hrozeb** zjišťuje, jaké nebezpečí přichází zvenčí a které slabiny se v praxi zneužívají.
- **Řízení incidentů** řeší událost, která už nastala. Tým zjišťuje dopad, omezuje šíření a předává zjištění zpět ke správě ochrany.

Pokud je například u zařízení známá bezpečnostní chyba, zjištění o jejím zneužívání pomůže rozhodnout, kterou opravu řešit přednostně. Záznamy z vlastního provozu pomáhají posoudit, jestli už je potřeba řešit incident.

Při řízení rizik pomáhá cyklus **PDCA**:

1. **P — Plan, naplánuj.** Zmapuj důležité procesy, zařízení a jejich závislosti. Podle dopadů vyber opatření.
2. **D — Do, proveď.** Urči, kdo za opatření odpovídá, a zaveď ho.
3. **C — Check, ověř.** Zkontroluj, zda opatření funguje v reálném provozu.
4. **A — Act, uprav.** Podle výsledku opatření zlepši a vrať se k plánu.

**Obrana do hloubky** spojuje ochrany, které působí na různých místech:

- **Lidé a zařízení.** Školení, řízený přístup dodavatelů a fyzicky chráněné rozvaděče a přípojky.
- **Síť.** Segmentace rozděluje síť a firewall povoluje potřebnou komunikaci. **DMZ** (*Demilitarized Zone*, demilitarizovaná zóna) je mezilehlá síť, přes kterou lze předat například měření do podnikového systému. [[imprk-prumyslove-bezpecnostni-zony|Průmyslové zóny a firewally]]
- **Přístup k systému.** Vlastní účty, nejmenší potřebná oprávnění a vypnutí nepoužívaných služeb a portů.
- **Přenos dat.** Šifrování vybíráme podle možností zařízení, protokolu a časových požadavků. Starší zařízení lze chránit oddělením sítě nebo zabezpečením jiného úseku komunikace.
- **Poruchy a incidenty.** Sledování událostí pomáhá včas zjistit problém. Zálohy a zkoušky obnovy pomáhají obnovit provoz.

## Bezpečnostní inženýrství a konfigurace

**Bezpečnostní inženýrství** (*security engineering*) zahrnuje návrh, ověřování i změny. Už při návrhu se určí účel systému, požadavky provozu a ochrany a způsob jejich ověření. Opatření se posuzují i během údržby a při vyřazení, protože mohou ovlivnit samotné řízení a práci obsluhy.

**Řízení konfigurace** udržuje přehled o schváleném stavu zařízení, softwaru a nastavení. Třeba při aktualizaci regulátoru posoudíme dopad, otestujeme kompatibilitu a postup návratu, změnu schválíme a nasadíme při bezpečné odstávce. Zapíšeme nový stav a zálohu ověříme pro případ obnovy.

Při zavádění systému se ochrana opírá také o firmware, tedy základní programové vybavení zařízení:

- **BIOS — Basic Input/Output System.** Tradiční firmware, který připraví počítač ke spuštění.
- **UEFI — Unified Extensible Firmware Interface.** Novější rozhraní mezi firmwarem a operačním systémem. Funkce **Secure Boot** ověřuje podpisy zaváděných součástí podle nastavených pravidel.
- **TPM — Trusted Platform Module.** Bezpečnostní modul pro kryptografické klíče a zaznamenávání měření stavu platformy. **Kořen důvěry** je výchozí důvěryhodný prvek, od kterého se může odvíjet ověřování dalších částí.

**Reverzní inženýrství** pomáhá pochopit, jak funguje existující součást nebo program. Z pozorování se sestaví model jeho chování a ten se ověří. Hodí se třeba při analýze slabiny či škodlivého softwaru nebo při náhradě nedostupné součásti.

## Odolnost organizace a technologie

**Odolnost** je schopnost připravit se na narušení, zvládnout je a zotavit se. Když vypadne řízení nádrže, obnovení regulátoru je jen jeden krok. Obsluha musí ověřit skutečnou hladinu, stav ventilu a připravenost navazujícího čerpadla. Teprve podle stavu celé sestavy a bezpečného pořadí spouštění lze obnovit výrobu. Proto může návrat trvat déle než samotná výměna regulátoru.

| Druh odolnosti | Co pomáhá zvládnout výpadek |
|---|---|
| **Organizační** | Lidé mají jasné odpovědnosti, vedení připravenou strategii a organizace ví, na koho se obrátit včetně dodavatelů. |
| **Provozní** | Kontinuita určuje, které činnosti je třeba udržet a obnovit. Řízení incidentu řeší bezprostřední reakci, obnova po havárii technologie a krizové řízení širší následky. Spolupracují správa budov, bezpečnost a nouzové týmy. |
| **Konstrukční** | Vhodné krytí, kabeláž, odolná zařízení a ověřené záložní cesty. |
| **Aplikační** | Testování a předem určené chování aplikací a protokolů při chybě nebo nedostupnosti služby. |
| **Kybernetická** | Předvídat narušení, odolat mu, zotavit se a přizpůsobit ochranu. Segmentace omezuje šíření, dohled a kontrola integrity pomáhají odhalit problém. Různorodé prostředky mohou omezit společnou příčinu selhání a zvyšují nároky na správu. |

## Common Criteria: hodnocení bezpečnosti produktu

Při nákupu třeba průmyslového firewallu potřebujeme vědět, kterou verzi a konfiguraci někdo hodnotil a podle jakých požadavků. **CC** (*Common Criteria for Information Technology Security Evaluation*, zkráceně *Common Criteria*) dávají společný rámec pro hodnocení hardwaru, softwaru a firmwaru.

**Co hodnotíme**

- **TOE** (*Target of Evaluation*) — předmět hodnocení. Který produkt, systém nebo jeho část se hodnotí?
- **PP** (*Protection Profile*) — profil ochrany. Jaké bezpečnostní požadavky platí pro celou třídu produktů?
- **ST** (*Security Target*) — bezpečnostní cíl konkrétního produktu. Popisuje bezpečnostní problém, požadavky a vlastnosti produktu. Může deklarovat shodu s profilem ochrany.

**Co musí produkt splnit a jak se to ověří**

- **SFR** (*Security Functional Requirements*) — bezpečnostní funkční požadavky. Co má produkt umět, třeba jak má ověřovat identitu?
- **SAR** (*Security Assurance Requirements*) — požadavky na záruku. Jaké podklady a činnosti, například dokumentace a testy, ověří splnění požadavků?
- **EAL** (*Evaluation Assurance Level*) — úroveň záruky hodnocení. Jak rozsáhlý a přísný balíček požadavků na záruku se použil?

Požadavky se skládají z komponent, které se řadí do rodin a tříd. Úrovně **EAL 1 až EAL 7** určují předdefinované balíčky požadavků na záruku. Vyšší číslo vypovídá o hloubce a přísnosti hodnocení. Pokryté funkce zjistíme z bezpečnostního cíle.

- **`AVA_VAN`** je kód rodiny *Vulnerability Analysis* (analýza zranitelností) ve třídě **AVA**, *Vulnerability Assessment* (posouzení zranitelností). Rozsah analýzy se liší hloubkou a uvažovaným potenciálem útočníka.
- **Laboratoř** posuzuje dokumentaci a výsledky zkoušek podle toho, zda je předmětem posouzení profil ochrany, bezpečnostní cíl nebo konkrétní produkt. Výsledek používá **certifikační autorita** při rozhodování o certifikátu.

Při čtení certifikátu zkontrolujeme **bezpečnostní cíl, verzi a konfiguraci produktu a předpoklady prostředí**. Bezpečnost celého nasazení dál závisí na instalaci, obsluze a rizicích provozu.

## Reference

- [National Institute of Standards and Technology (NIST), Special Publication (SP) 800-82, Revision 3 — Guide to Operational Technology Security](https://csrc.nist.gov/pubs/sp/800/82/r3/final)
- [Common Criteria — kritéria a metodika hodnocení](https://www.commoncriteriaportal.org/cc/index.cfm)
- **ISO** je krátký název *International Organization for Standardization*, odvozený od řeckého *isos*, „stejný“. **IEC** je *International Electrotechnical Commission*. [ISO/IEC 15408 — kritéria hodnocení bezpečnosti informačních technologií](https://www.iso.org/standard/15408-1)
- [NIST, Special Publication 800-160, svazek 2 — kybernetická odolnost systémů](https://csrc.nist.gov/pubs/sp/800/160/v2/r1/final)
