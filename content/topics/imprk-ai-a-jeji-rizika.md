---
title: "Umělá inteligence a její rizika"
course: imprk
type: topic
tags: [imprk, ai, riziko]
sources: []
created: 2026-12-11
updated: 2026-12-12
---
# Umělá inteligence a její rizika

Systém může podle snímku upozornit na možnou výrobní vadu nebo pomoci bezpečnostnímu analytikovi vybrat podezřelé události. V obou případech dokáže urychlit práci, ale může se mýlit. Pro posouzení výsledku je třeba znát jeho účel, data, omezení a následky chyby.

![[imprk-ai-a-jeji-rizika.mp4|Výukové video · 3 min 31 s]]

## AI, strojové a hluboké učení

**AI** (*Artificial Intelligence*, umělá inteligence) je široká oblast vytváření systémů, které zpracovávají vstupy a vytvářejí výstupy, jako jsou předpovědi, doporučení nebo obsah, pro určité cíle. Nemusí přitom napodobovat lidské myšlení. Některé systémy používají výslovně zapsaná pravidla, jiné se učí z dat.

**ML** (*Machine Learning*, strojové učení) je podobor AI: místo ručního vypsání všech pravidel hledá model při trénování vzory v datech. **Model** je výsledná naučená reprezentace, která z nového vstupu vytváří výstup. ML zahrnuje více metod než neuronové sítě; **hluboké učení (deep learning)** využívá neuronové sítě s více vrstvami. Robotika se s AI překrývá: robot může AI používat, ale ne každé automatizované zařízení ji obsahuje.

- **Učení s učitelem:** model dostane vstupy se známými správnými výstupy. Ze snímků označených podle vady se učí rozpoznat možnou vadu.
- **Učení bez učitele:** vstupy nemají požadovaná označení. Model může hledat skupiny podobných provozních záznamů.
- **Posilované učení:** agent zkouší činnosti v prostředí a dostává zpětnou vazbu v podobě odměny. Tak se může učit volit tahy ve hře.

Trénovací data slouží k učení parametrů; oddělená testovací data pomáhají posoudit, jak se model chová na dosud neviděných případech. Dobré skóre na testu přesto nezaručuje stejný výkon po změně prostředí nebo vstupů.

## Neuronová síť a její učení

![[imprk-ai-a-jeji-rizika.png|Při učení se nastaví parametry; hotový model je při zpracování nového vstupu použije]]

Vrátíme se ke kontrole dílů. Síť dostane snímek a má upozornit na možnou vadu. Tvoří ji propojené výpočetní jednotky ve vrstvách:

- **Vstupní vrstva** přijímá údaje o snímku.
- **Skryté vrstvy** postupně vytvářejí užitečné reprezentace. Význam jednotlivých jednotek však nemusí být člověku přímo zřejmý.
- **Výstupní vrstva** poskytne například odhad, zda má díl projít další kontrolou.

Představme si příznak ze snímku, třeba velikost světlé skvrny. **Váha** určuje sílu jejího příspěvku k výpočtu neuronu a **bias** neboli posun mění výchozí hodnotu součtu. **Aktivační funkce** vytvoří výstup pro další vrstvu. Nelineární aktivace umožní skládat složitější rozhodnutí, například rozlišit skvrnu od kombinace znaků typických pro vadu.

Jak se síť z příkladů učí?

1. Dostane snímek se známým označením a vytvoří odhad. **Ztrátová funkce** číselně vyjádří rozdíl mezi odhadem a cílem.
2. **Zpětné šíření chyby** (*backpropagation*) vypočítá vliv parametrů na chybu. Optimalizační algoritmus podle toho upraví váhy a posuny.
3. Hotový model použije naučené parametry na novém snímku. Oddělená testovací data pomáhají posoudit jeho chování na dosud neviděných dílech.

Předtrénování může model nejprve naučit obecnější reprezentace a následné dotrénování jej přizpůsobí kontrole dílů. **Autoenkodér** je jiný příklad: učí se vstup zakódovat do reprezentace a z ní jej zrekonstruovat. Hluboké učení se neomezuje na autoenkodéry ani na učení bez učitele.

## Od pravidlových programů k generativní AI

Dějiny AI ukazují různé přístupy, nikoli jedinou nepřerušenou cestu ke stále obecnější inteligenci:

- V roce **1943** McCulloch a Pitts popsali matematický model umělého neuronu.
- V šedesátých letech program **ELIZA** ukázal textovou konverzaci založenou na pravidlech a vzorech; působivý rozhovor sám nedokazuje lidské porozumění.
- Roku **2012** AlexNet ukázal úspěch hluboké konvoluční sítě při rozpoznávání obrazů; k rozvoji přispěla data i výpočetní výkon **GPU** (*Graphics Processing Unit*, grafická výpočetní jednotka).
- Práce **Transformer** z roku 2017 zavedla architekturu využívající mechanismus pozornosti. Následovaly jazykové modely jako **BERT** (*Bidirectional Encoder Representations from Transformers*) a **GPT** (*Generative Pre-trained Transformer*); v roce 2022 se rozšířilo konverzační rozhraní ChatGPT.

**Generativní AI** vytváří nový obsah, například text nebo obraz. Velký jazykový model (**LLM**, *Large Language Model*) pracuje s jazykem na základě vzorů naučených z rozsáhlých dat; generativní model může vytvářet text postupným předpovídáním dalších částí. Výsledek může znít přesvědčivě a přesto obsahovat nepravdu nebo smyšlený zdroj. Model, aplikace nad ním a případné externí nástroje nejsou totéž. Více parametrů samo o sobě nezaručuje lepší správnost, bezpečnost ani vhodnost pro konkrétní úkol.

Dalším generativním přístupem je **GAN** (*Generative Adversarial Network*, generativní soupeřící síť): generátor vytváří příklady a diskriminátor se učí rozlišovat skutečná a vytvořená data. Obě části se při trénování navzájem ovlivňují. Rozvoj AI podporují dostupnost dat, výzkum a výpočetní infrastruktura; velké modely přitom spotřebovávají výpočetní zdroje a energii.

## Využití a rizika během životního cyklu

AI může pomáhat při kontrole kvality výroby, prediktivní údržbě, analýze snímků, plánování nebo práci s textem. Přínos se hodnotí pro konkrétní úlohu: například upozornění na možnou vadu není samo o sobě důkazem, že je výrobek vadný.

Rizika se mění během životního cyklu systému:

- **Zadání a návrh:** chybný cíl nebo přehlédnutý dopad na lidi. Vymezíme účel, odpovědnost a hranice použití.
- **Získání a příprava dat:** data mohou být neúplná, zkreslená, neoprávněně získaná nebo pozměněná. Prověříme jejich původ, oprávnění, kvalitu a zastoupení případů.
- **Trénování a testování:** model se může přizpůsobit trénovacím datům a selhávat jinde; výsledky se mohou lišit mezi skupinami. Testujeme na oddělených datech a zkoumáme chyby i rozdílné dopady.
- **Nasazení a provoz:** může se změnit prostředí, uniknout údaje nebo být výstup chybný; lidé se na něj mohou příliš spoléhat. Řídíme přístup, sledujeme výkon a incidenty a zajistíme lidský dohled a možnost zásahu.
- **Změna nebo ukončení:** aktualizace může změnit chování a model či data zůstat bez správy. Změnu znovu vyhodnotíme, zachováme záznamy a používání bezpečně ukončíme.

U systému pro posouzení žádostí o úvěr mohou zkreslená data přenést do doporučení rozdílné zacházení. Organizace musí zkoumat kvalitu dat a výsledků, umožnit přiměřený lidský dohled a určit, kdo rozhoduje a kdo řeší chyby. Transparentnost znamená dát dotčeným lidem a odpovědným pracovníkům srozumitelné informace o použití a omezeních; míra vysvětlitelnosti jednotlivého rozhodnutí závisí na modelu a metodě. Dotčený člověk potřebuje vědět, jak upozornit na chybu nebo požádat o přezkoumání odpovědnou osobou. Konkrétní povinnosti se řídí právní úpravou a účelem systému.

Důvěryhodnost zahrnuje bezpečnost a robustnost, soukromí, lidskou kontrolu, spravedlivé zacházení, transparentnost, odpovědnost i společenské a environmentální dopady. Rámec **NIST AI Risk Management Framework** amerického institutu **NIST** (*National Institute of Standards and Technology*) pomáhá tato rizika řídit prostřednictvím správy, pochopení kontextu, měření a opatření; sám nenahrazuje závazné právní požadavky.

### AI jako služba

Při **AIaaS** (*AI as a Service*, umělá inteligence jako služba) poskytuje model nebo aplikaci externí dodavatel. Organizace nemusí sama pořizovat veškerou výpočetní infrastrukturu.

Před vložením údajů potřebuje ověřit, kdo k nim má přístup, jak se uchovávají a jak s nimi dodavatel pracuje. Posuzuje také dostupnost služby a závislost na dodavateli. Citlivé údaje nepatří do služby automaticky jen proto, že je snadno dostupná.

## AI v kybernetické bezpečnosti

Obránci mohou pomocí ML hledat anomálie síťového provozu, podezřelé chování účtů či známky malwaru, třídit upozornění a pomáhat s analýzou událostí. Model může odhalit i odchylku, která není útokem, nebo naopak útok přehlédnout. Proto se sledují falešné poplachy i přehlédnuté případy a závažná rozhodnutí se ověřují. **DPI** (*Deep Packet Inspection*, hloubková kontrola paketů) analyzuje obsah a vlastnosti provozu podle dostupnosti dat a nastavených pravidel; její použití musí respektovat šifrování a soukromí.

AI mohou používat také útočníci, například k tvorbě přesvědčivých podvodných zpráv. **BEC** (*Business Email Compromise*, podvod zneužívající obchodní e-mail) zneužívá důvěru v obchodní komunikaci k vylákání peněz nebo údajů; zpráva se může vydávat za vedení či dodavatele a nemusí pocházet ze skutečně převzaté schránky. Obrana zahrnuje školení, vícefaktorové ověření, hlášení podezřelých zpráv a nezávislé ověření změny platebních údajů známým kanálem. Jazyková bezchybnost není důkaz pravosti.

Ohrožen může být i samotný systém AI: například změnou trénovacích dat, podvrženým modelem v dodavatelském řetězci nebo neoprávněným přístupem k datům.

**Prompt injection** nastává, když nedůvěryhodný obsah obsahuje pokyn, který má ovlivnit chování aplikace s jazykovým modelem. Riziko roste, pokud aplikace může číst citlivá data nebo provádět akce. Obrana proto kombinuje několik opatření:

- omezit oprávnění nástrojů a přístup k datům;
- oddělovat nedůvěryhodné vstupy a ověřovat výstupy;
- u významných akcí vyžadovat lidské schválení.

Pouhé filtrování vstupu nezaručuje úplnou ochranu. Znalostní báze **ATLAS** (*Adversarial Threat Landscape for Artificial Intelligence Systems*) organizace MITRE pomáhá systematicky popisovat hrozby vůči systémům AI.

## Evropský AI Act

**AI Act** (*Artificial Intelligence Act*, akt o umělé inteligenci) je evropské nařízení, které používá přístup podle rizika a ukládá různé povinnosti podle použití systému a role subjektu. Nestačí posoudit pouze název technologie: rozhoduje zamýšlený účel a konkrétní podmínky nařízení.

- **Zakázané praktiky:** určitá zvlášť škodlivá použití jsou zakázána za podmínek uvedených v nařízení.
- **Vysoce rizikové systémy:** pro vymezená použití a některé bezpečnostní součásti výrobků platí přísnější požadavky, například na řízení rizik, data, dokumentaci, dohled, přesnost a bezpečnost. Klasifikace závisí na právních kritériích a výjimkách.
- **Transparentnost:** u některých interakcí a generovaného či upraveného obsahu vznikají zvláštní informační povinnosti. Jejich použití a výjimky určuje nařízení.
- **Minimální riziko:** většina ostatních použití nepodléhá zvláštním požadavkům pro vysoce rizikové systémy; stále mohou platit jiné právní předpisy.

**Poskytovatel** systém vyvíjí nebo nechává vyvinout a uvádí jej na trh či do provozu pod svým jménem; **nasazovatel** jej používá při své činnosti. Konkrétní povinnosti závisí na roli a okolnostech. U vysoce rizikového systému se před uvedením na trh nebo do provozu podle příslušných pravidel řeší také posouzení shody a následné sledování. Nasazovatel musí mimo jiné používat systém podle příslušných pokynů a zajistit požadovaný dohled; nejde o pouhé přenesení všech povinností na dodavatele.

Samostatná pravidla se týkají **modelů AI pro všeobecné účely (GPAI, General-Purpose AI)**, které lze využít pro řadu úloh a začlenit do různých systémů. Pro poskytovatele těchto modelů zahrnují zejména dokumentaci, informace pro navazující poskytovatele, politiku dodržování autorského práva EU a zveřejnění shrnutí trénovacího obsahu podle pravidel nařízení. Modely se systémovým rizikem mají další povinnosti, například hodnocení, zmírňování rizik, hlášení závažných incidentů a kybernetickou bezpečnost. Povinnosti a výjimky je nutné číst podle aktuálního znění a použitelnosti jednotlivých ustanovení.

## Reference

- [Evropská komise: regulační rámec pro AI](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)
- [Nařízení Evropské unie 2024/1689, konsolidované znění](https://eur-lex.europa.eu/eli/reg/2024/1689)
- [MITRE ATLAS — znalostní báze hrozeb pro AI](https://atlas.mitre.org/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Původní publikace AlexNet](https://proceedings.neurips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c-Abstract.html)
- [Původní článek o architektuře Transformer](https://research.google/pubs/attention-is-all-you-need/)
