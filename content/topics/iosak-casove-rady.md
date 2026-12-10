---
title: "Časové řady a jejich diagnostika"
course: iosak
type: topic
tags: [iosak, predikce]
sources: []
created: 2026-12-06
updated: 2026-12-10
---

# Časové řady a jejich diagnostika

Lednová spotřeba tepla je vyšší než v prosinci. **Opakuje se to každou zimu, nebo odběr už delší dobu roste?** Měsíční údaje seřazené podle data tvoří časovou řadu. Lednové číslo má smysl porovnat jak s minulým měsícem, tak s loňským lednem. Každé porovnání odpovídá na jinou otázku.

![[iosak-casove-rady.mp4|Výukové video · 5 min]]

## Trend, sezónnost a zpoždění

- **Trend.** Pokud lednový odběr roste od roku k roku a podobně se mění i další měsíce, může jít o postupný růst celé řady.
- **Sezónnost.** Pokud špička přichází každou zimu, vrací se stejný vzor. U měsíčních dat se po roce zopakuje každých 12 pozorování. Číslu 12 říkáme délka sezónní periody.
- **Zpoždění.** Leden a předchozí prosinec jsou jedno měření od sebe, leden a loňský leden dvanáct. Počtu kroků mezi dvojicí měření říkáme zpoždění.

**Připomínají vysoké měsíce jiné vysoké měsíce o rok dřív?** Autokorelační funkce (**ACF**) porovnává řadu s její posunutou kopií. Pro zpoždění 12 spáruje každý měsíc se stejným měsícem předchozího roku. Výrazná hodnota při 12 může upozornit na sezónnost. Ověříme ji na průběhu řady a porovnáme s ostatními zpožděními.

Hodnota dnes může souviset s hodnotou předevčírem třeba proto, že obě navazují na včerejšek. **Parciální autokorelační funkce (PACF)** měří vztah na zvoleném zpoždění po zohlednění kratších zpoždění. Obě pomůcky navrhují, která zpoždění stojí za vyzkoušení v modelu. Jestli model funguje, zjistíme následným ověřením.

### Příklad: výpočet autokorelace

Zkusíme zjistit, jestli sousední čísla v řadě **1, 3, 2, −1, −3, −2** bývají společně nad nebo pod průměrem. Průměr je nula.

Spárujeme sousední hodnoty zleva doprava. U každé dvojice vynásobíme odchylky od průměru. Protože průměr je nula, násobíme přímo hodnoty. Dvojice na stejné straně průměru má kladný součin.

| Dvojice při zpoždění 1 | Součin odchylek |
|---|---:|
| 1 a 3 | 3 |
| 3 a 2 | 6 |
| 2 a −1 | −2 |
| −1 a −3 | 3 |
| −3 a −2 | 6 |

Součet pěti součinů je 16. Dělíme součtem čtverců všech šesti odchylek od průměru, tedy 28. Podle této výběrové konvence vyjde $r_1=16/28\approx0{,}57$. Kladný výsledek vznikl, protože převážily součiny dvojic na stejné straně průměru.

Při zpoždění 2 začneme dvojicí 1 a 2. Čtyři součiny $2-3-6+2$ dají −5. Se stejným jmenovatelem vyjde $r_2=-5/28\approx-0{,}18$. Šest hodnot stačí pro ukázku výpočtu. Pro volbu modelu potřebujeme delší řadu.

## Diferencování

**Kolik se změnilo od posledně?** Pro řadu 1, 3, 2 je první změna z 1 na 3, tedy +2. Druhá je z 3 na 2, tedy −1. Nová řada **2, −1** obsahuje změny místo původních hodnot. Říká se tomu běžné diferencování. Začínáme až druhým údajem, protože první ještě nemá předchůdce. Při druhém diferencování uděláme totéž s řadou změn. Například z 1, 2, 3, 4 vzniknou nejdřív samé jedničky a z nich samé nuly.

**Kolik se změnilo od stejné části minulého cyklu?** U roční sezónnosti měsíčních dat odečteme od ledna loňský leden, od února loňský únor a tak dál. Při této sezónní diferenci z $N$ měření zůstane $N-12$ rozdílů.

![[iosak-diference.png|Běžná diference spojuje sousední body. Při periodě dva porovnává sezónní diference body vzdálené o dva kroky.]]

Na obrázku má celá perioda jen dva kroky. Odečteme první měření 1 od třetího 2 a dostaneme 1. Pak odečteme druhé měření 3 od čtvrtého −1 a vyjde −4.

Běžné rozdíly mohou zmírnit trend, sezónní rozdíly pravidelné výkyvy. Další diference řadu zkrátí a mohou zesílit šum, proto se po každém kroku podíváme na nový průběh. Pokud se průměrná úroveň a rozptyl v čase nemění a vztah dvojic závisí jen na jejich zpoždění, mluvíme o **slabé stacionaritě**. Zmizelý trend sám o sobě ještě nestačí.

## Vlnková analýza

Při pohledu na celou řadu může krátká špička zapadnout. Vlnková analýza hledá změny po částech, pomocí krátkých tvarů v různých měřítkách. Na jednoduchém **Haarově rozkladu** si zkusíme rozdělit průběh na pomalejší část a místní výkyvy.

![[iosak-haar-rozklad.png|Druhý panel drží průměr každé dvojice. Třetí ukazuje, co je třeba k průměru přičíst pro návrat k původním hodnotám.]]

1. **Vyrovnej dvojici.** Hodnoty 1 a 3 mají průměr 2. V pomalejší části, které říkáme **aproximace**, jsou obě hodnoty nahrazené dvojkou.
2. **Zjisti, o co jsi přišel.** K první dvojce bys musel přičíst −1, k druhé +1. Těmto odchylkám v grafu říkáme **detail**. Součet aproximace a detailu vrátí hodnoty 1 a 3.
3. **Rozhodni, co si ponecháš.** Pokud detail odstraníš, zůstane 2 a 2. Tak můžeš potlačit šum. Pokud ale původní krátký výkyv nese informaci třeba o poruše, stejným filtrem ho skryješ.

## Procvičení

- **Kolik sezónních rozdílů vyjde ze 36 měsíčních hodnot při roční periodě?** Pro prvních dvanáct chybí hodnoty z předchozího roku. Zbývá $36-12=24$ rozdílů.
- **Které názvy patří mezi rodiny vlnek?** Například Haarova, Morletova, Daubechiesovy (db, třeba db6), symlety, coiflety, Meyerova a mexický klobouk. Haarova dobře ukazuje ostré přechody, Morletova se hodí k hledání místního kmitání.

## Související stránky

- [[iosak-predikce-casovych-rad|Predikce a ověření modelu]]
- [[iosak|Operační a systémová analýza]]
