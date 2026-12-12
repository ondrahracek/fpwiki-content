---
title: Přehled — Fakulta podnikatelská VUT v Brně
type: overview
tags: [fp-vut, prehled]
created: 2026-04-10
updated: 2026-12-12
---

# Přehled — Fakulta podnikatelská VUT v Brně

Tato wiki slouží jako znalostní báze pro studium na Fakultě podnikatelské VUT v Brně. Obsahuje shrnutí přednášek, skripta, poznámky a propojená témata napříč kurzy.

## Kurzy

- [[imprk|Management průmyslových řešení (ImprK)]] — průmyslové řízení, sítě, odolnost, datová centra a zabezpečení digitální výroby.

- [[ipmrk|Pokročilé metody v rozhodování (IpmrK)]] — fuzzy logika, neuronové sítě, genetické algoritmy, evoluční algoritmy, teorie chaosu, optimalizace, datamining, predikce. Garant: prof. Dostál. 13 zdrojů zpracováno.
- [[imork|Management oborových řešení (ImorK)]] — ISMS, kybernetická bezpečnost, oborová řešení (zdravotnictví, energetika, doprava, automotive, ISP). Garant: Ing. Novák. 34 zdrojů zpracováno.
- [[imek|Matematická ekonomie (ImeK)]] — derivace, integrály, Lagrangeova metoda v ekonomii; poptávka/nabídka, elasticita, produkce, užitečnost, národní důchod (IS-LM). Garant: doc. Půža, vyučující Mgr. Bobalová. 5 zdrojů zpracováno (3 PDF přednášky + sylabus + naskenovaná kniha Mezník, kap. 2–7, 107 stran).
- [[irmank|Risk management (IrmanK)]] — kritické faktory úspěchu firmy (7S, EFQM), modely změny ([[lewinuv-model|Lewin]], [[kaizen-vs-inovace|KAIZEN]]), riziko a jeho měření, mapa rizik, taktiky snižování, finanční nástroje (faktoring, forfaiting, akreditiv), AI metody (expertní systémy, GA, ANN), investiční rozhodování (BOT case study), krizové řízení. Garant: prof. Rais. 3 zdroje zpracovány (sylabus + 2 prezentace, celkem 174 slidů).
- [[mikk|Mikroekonomie 2 (mikK)]] — pokročilá analýza chování spotřebitele a firmy: elasticity, Marshallova/Hicksova poptávka, riziko/nejistota; tržní struktury (monopol, cenová diskriminace, monopson, Cournot/Stackelberg/Bertrand, kartely, monopolistická konkurence); behavioristické modely firmy (Simon, Cyert-March, Doyle). Garant: prof. Škapa, vyučující (KS): Ing. Luňáček. 6 zdrojů zpracováno (sylabus + 3 PDF přednášky + řešené Předtermíny + článek Buchta-Kovárník).
- [[icink|Competitive Intelligence (IcinK)]] — zpravodajský proces CI (9 kroků), [[zpravodajsky-cyklus-vs-proces|cyklus vs. proces]], [[zdroje-dat-informaci|zdroje (bílá/šedá/černá zóna)]], [[dezinformace|dezinformace]] (7 druhů + detekce/identifikace), [[analyza-konkurencnich-hypotez|ACH]], [[casova-analyza|časová a T-analýza]], [[analyza-konkurenta-porter|Porter 4 rohy]], [[counter-competitive-intelligence|CCI]] (obchodní tajemství, ochrana informace, proces CCI). Garant: doc. Bartes. 3 zdroje zpracovány (sylabus + ~700 řádek poznámek z konzultací + strukturální karta knihy Bartes 2022).
- [[mask|Metody aplikované statistiky (masK)]] — popis dat, pravděpodobnost, statistické testy, regrese, kontingenční tabulky a kontrola výroby. Vysvětlení metod, řešené příklady a krátké postupy v R. 4 zdroje.

## Průřezová témata

Některá témata se prolínají více kurzy:

- [[predikce|Predikce]] — prognózování časových řad ([[ipmrk|IpmrK]]: NN/GA/chaos; [[irmank|IrmanK]]: Box-Jenkins, Delphi, systémová dynamika; [[mikk|MikK]]: ekonometrie + dekompozice)
- [[anfis|ANFIS]] — hybridní systém na pomezí fuzzy logiky a neuronových sítí
- [[optimalizace|Optimalizace]] — hledání minima/maxima, základ GA i evolučních algoritmů
- [[lagrangeova-metoda|Lagrangeova metoda]] — vázaná optimalizace s multiplikátory (ImeK — užitečnost, výdaje; MikK — Marshall/Hicks dualita)
- [[rizeni-rizik|Řízení rizik]] — kybernetické pojetí v ImorK (ISO 27005); podnikové pojetí v IrmanK ([[mapa-rizik]], [[taktiky-rizeni-rizik]])
- [[isms|ISMS]] — systém řízení bezpečnosti informací napříč obory
- [[gdpr|GDPR]] — nařízení (EU) 2016/679; cross-course koncept (ImorK [[imork-kradez-dat|krádež dat]] DPIA + ISO 27701; IrmanK [[mapa-rizik|regulační riziko]]; IpmrK [[expertni-systemy|compliance ES]])
- [[geneticke-algoritmy|Genetické algoritmy]] — optimalizace v IpmrK; validace NPV v IrmanK ([[investicni-rozhodovani-bot]])
- [[umele-neuronove-site|Umělé neuronové sítě]] — klasifikace a predikce v IpmrK; klasifikace investic v IrmanK
- [[expertni-systemy|Expertní systémy]] — FEL-EXPERT v IrmanK pro výběr prognostické techniky a metod snižování rizika
- **Elasticita poptávky** — základní pojem v [[elasticita|ImeK (primer)]]; pokročilé pojetí (cenová, geometrická, konstantní, EXY, EI) v [[mikk-elasticita-poptavky|MikK]]
- **Optimalizace spotřebitele** — Lagrangeovská v [[optimalizace-spotrebitele|ImeK]]; rozšířená o tři metody řešení a bod nasycení v [[mikk-rovnovaha-spotrebitele|MikK]]
- **Tržní struktury** — dokonalá konkurence + monopol v ImeK; pokročilé tržní struktury (oligopol, monopolistická konkurence, monopson) v MikK
- **Klamání a dezinformace** — [[dezinformace|7 druhů dezinformace + 4 fáze práce s ní (IcinK)]]; [[imork-ai-utoky|AI útoky a generativní dezinformace (ImorK)]] — WormGPT, BEC; [[mikk-vezno-dilema-teorie-her|strategické klamání protivníka v teorii her (MikK)]]
- **Strategická analýza konkurence** — [[analyza-konkurenta-porter|Porter 4 rohy konkurenta (IcinK)]]; [[mikk-monopol-pokrocily|monopolní síla a Lerner (MikK)]]; [[mcfarlan-portfolio|McFarlan 2×2 portfolio (IrmanK)]]
- **Ochrana informace a obchodního tajemství** — [[obchodni-tajemstvi-ochrana|§504 OZ + principy ochrany (IcinK)]]; [[isms|ISMS (ImorK)]]; [[gdpr|GDPR (ImorK)]] — průniková zóna OT a osobních údajů

## Propojení mezi kurzy

- **IpmrK ↔ ImorK**: Rozhodovací metody (fuzzy logika, neuronové sítě) se uplatňují i v predikci kybernetických hrozeb a optimalizaci bezpečnostních opatření. [[imork-ai-utoky|AI útoky]] (WormGPT, BEC) demonstrují zneužití generativní AI; obrana využívá [[umele-neuronove-site|ANN]] pro detekci anomálií.
- **IpmrK ↔ ImeK**: [[optimalizace|Optimalizační úlohy]] jsou tématem obou kurzů — ImeK nabízí klasický kalkul (Lagrange, extrémy funkcí), IpmrK metaheuristiky (GA, PSO, SA) pro problémy bez analytického řešení.
- **IpmrK ↔ IrmanK**: AI metody (GA, ANN, ES, fuzzy logika) jsou v IpmrK představeny obecně; IrmanK je aplikuje na **investiční rozhodování** ([[investicni-rozhodovani-bot|BOT case study]]) a výběr metod snižování rizika ([[expertni-systemy|FEL-EXPERT]]).
- **ImorK ↔ IrmanK**: Oba kurzy řeší rizika, ale z různých úhlů — ImorK kybernetické (ISO 27005), IrmanK podnikové (změnové procesy, investiční riziko, finanční nástroje). [[bcm|BCM]] z ImorK je nástrojem [[krizove-rizeni|krizového řízení]] v IrmanK.
- **ImeK ↔ IrmanK**: ImeK matematická příprava (derivace, Lagrange, optimalizace) podporuje IrmanK kvantitativní metody ([[mereni-rizika]], [[operacni-vyzkum]], [[investicni-rozhodovani-bot|NPV citlivostní analýzy]]).
- **ImeK ↔ MikK**: ImeK pokrývá matematický aparát (Lagrange, derivace, Cobb-Douglas, IS-LM) a základy mikroekonomie (poptávka/nabídka, elasticita, optimum spotřebitele/firmy) — slouží jako primer pro pokročilou MikK. MikK pak rozšiřuje na nedokonalé tržní struktury (monopol s vícezávody, cenová diskriminace, oligopol, MK), Slutsky/Hicks dualitu poptávky, riziko a behavioristické modely firmy.
- **MikK ↔ IpmrK**: MikK [[mikk-vezno-dilema-teorie-her|teorie her a Nashova rovnováha]] doplňuje IpmrK pojetí optimalizace pomocí GA/SA. Behavioristické modely firmy (Simon, Cyert-March) v MikK rezonují s rozhodovacími přístupy v IpmrK.
- **MikK ↔ IrmanK**: MikK [[mikk-riziko-nejistota-spotrebitele|očekávaný užitek a pojištění]] navazuje na IrmanK měření rizika; Doyleovy zóny tolerance (MikK) souvisí se strategickým plánováním (IrmanK). Behavioristické modely firmy se uplatňují v obou kurzech (Buchta-Kovárník článek).
- **IcinK ↔ ImorK**: Defenzivní [[counter-competitive-intelligence|CCI]] (IcinK) a [[isms|ISMS]] (ImorK) se prolínají v ochraně informací. [[obchodni-tajemstvi-ochrana|Obchodní tajemství (§504 OZ)]] doplňuje [[ochrana-dat|technickou ochranu dat]] a [[gdpr|GDPR]]. [[zdroje-dat-informaci|HUMINT a sociální inženýrství]] v IcinK rezonuje s [[imork-rizeny-hacking|řízeným hackingem]] a [[imork-internetova-bezpecnost|OSINT]] v ImorK. [[dezinformace|Generativní dezinformace]] (IcinK) navazuje na [[imork-ai-utoky|AI útoky]] (ImorK).
- **IcinK ↔ MikK**: [[analyza-konkurenta-porter|Porterova analýza konkurenta (4 rohy)]] je deskriptivní rámec, který se v MikK formalizuje v modelech [[mikk-oligopol-cournot-stackelberg|Cournot/Stackelberg]], [[mikk-oligopol-bertrand-cenova-konkurence|Bertrand]] a [[mikk-vezno-dilema-teorie-her|teorii her]]. Typy konkurentů (laxní/vybíravý/tygr/scholastický) korespondují s reakčními křivkami v oligopolu.
- **IcinK ↔ IrmanK**: [[analyza-konkurencnich-hypotez|ACH (analýza konkurenčních hypotéz)]] je strukturovaná hypotézová metoda — analogie [[expertni-systemy|expertních systémů FEL-EXPERT]] v IrmanK. [[counter-competitive-intelligence|CCI proces (9 kroků)]] používá [[analyza-rizik-proces|analýzu rizik]] a postupy [[krizove-rizeni|krizového řízení]] pro situace úniku informace.

## Podnikové informační systémy 2 (Ipis2K)

[[ipis2k|Podnikové informační systémy 2]] propojují integraci aplikací, RPA, audit, ITGC a cloud. 1 zdroj.

Integrace a automatizace zlepšují předávání dat a opakovanou práci; audit a ITGC ověřují, zda lze systémům důvěřovat. Cloud mění způsob provozu a rozdělení odpovědností. Zápisky navazují na [[isms|ISMS]], [[bcm|kontinuitu činnosti]] a [[rizeni-rizik|řízení informačních rizik]] z [[imork|Managementu oborových řešení]].


## Operační a systémová analýza (IosaK)

V [[iosak|Operační a systémové analýze]] si na konkrétních příkladech vybereš [[iosak-system-a-rozhodovani|počet náhradních dílů]], najdeš [[iosak-sitova-analyza|práci, která určuje termín projektu]], ověříš [[iosak-predikce-casovych-rad|předpověď spotřeby]] nebo vysvětlíš [[iosak-klasifikacni-stromy|chyby klasifikátoru]]. Na postupy z kapitol odkazují řešení ve [[iosak-procvicovani|dvou sadách úloh]].

## Management průmyslových řešení (ImprK)

Z [[imprk|rozcestníku ImprK]] vedou odkazy na odpovědi k průmyslovému řízení, SCADA, odolnosti sítí, datovým centrům, cloudové bezpečnosti a IoT. Kapitoly pokračují postupy obnovy, řízením přístupu a riziky umělé inteligence.

Kapitoly vysvětlují anglické názvy zkratek a pojmy z dokumentace, například [[imprk-virtualizace-a-kontejnery#kontejnery-a-docker|image v Dockeru]]. Na obrázcích můžeš sledovat třeba [[imprk-prumyslovy-ethernet|kabel od rozvaděče k automatizačnímu ostrůvku]] nebo [[imprk-scada|měření od čidla k obsluze]]. Ke každé kapitole patří výukové video s českými titulky.
