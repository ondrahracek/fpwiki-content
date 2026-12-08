---
title: "Klasifikace a rozhodovací stromy"
course: iosak
type: topic
tags: [iosak, klasifikace]
sources: []
created: 2026-12-06
updated: 2026-12-08
---

# Klasifikace a rozhodovací stromy

Firma chce zařadit nového dodavatele do rizikové třídy. Má jeho audit, sídlo a délku spolupráce. **Kterou otázku si má položit nejdřív a kam ji odpověď zavede?** Klasifikační strom to řeší řadou větvených otázek.

## Cesta od kořene k listu

Začínáme u první otázky, které říkáme **kořen**. Na každé větvi se řídíme hodnotami právě toho dodavatele, kterého posuzujeme. Hledáme stále jednu cestu, dokud nedojdeme do posledního políčka bez dalších otázek. To je **list** a obsahuje výslednou třídu.

### Příklad: riziková třída dodavatele

Máme dodavatele z ČR s kódem auditu **2**, s nímž spolupracujeme **1 rok**. Na obrázku je jeho cesta zvýrazněná.

![[iosak-strom-dodavatele.png|Cesta dodavatele z ČR s auditem 2 a rokem spolupráce vede přes tři otázky do třídy 1,00.]]

1. **Audit.** Je 2 méně než 4,5? Ano. Větev vede k otázce na sídlo.
2. **Sídlo.** ČR má kód 1. Je 1 méně než 3,5? Ano. Další otázka je na délku spolupráce.
3. **Spolupráce.** Je jeden rok méně než dva? Ano. V listu čteme **třídu 1,00**. Při přesně dvou letech bychom v tomto uzlu šli větví pro dva a více.

Číslo 1,00 je název třídy ve stromu. Z něj samotného nezjistíme pravděpodobnost ztráty. Pokud jiný dodavatel skončí v listu už po zkoušce auditu nebo sídla, na délku spolupráce se u něj strom ani neptá.

V tomto příkladu má audit kódy 1 až 5. Pětka znamená, že audit neproběhl. Kódy zemí jsou 1 pro ČR, 2 pro ostatní země EU, 3 pro USA a 4 pro ostatní. Jsou to pravidla tohoto modelu. Z čísla 3 u sídla například nelze vyvozovat, že má dodavatel třikrát vyšší riziko.

[[iosak-system-a-rozhodovani|Strom variant rozhodnutí]] vypadá podobně. Jeho větve však sledují naše volby a možné následky. Klasifikační strom přiřadí třídu podle již známých údajů o případu.

## Jak strom vzniká v MATLABu

K sestavení stromu potřebuješ případy, jejichž třídu už znáš. Pro každého dodavatele máš jeden řádek se vstupy, například sídlo, audit a roky spolupráce. Těmto údajům odpovídá jeden známý štítek třídy.

V matici `X` jsou vstupy a v `Y` třídy ve stejném pořadí. Příkaz `strom = fitctree(X, Y)` z nich sestaví **binární** klasifikační strom. To znamená dvě větve na jednu otázku. Koncových listů a výsledných tříd může být víc. Místo auditu mohou jako vstup sloužit i četnosti slov z [[iosak-dolovani-z-dat|připraveného textu]].

## Ověření klasifikátoru

Po sestavení potřebujeme nové případy, jejichž správnou třídu známe. **Trénovací** případy strom použil k učení. **Testovací** zůstanou stranou do ověření. Pro každý testovací případ zapíšeme vedle sebe pravou třídu a třídu z modelu. Případy se stejnou dvojicí skutečné a předpovězené třídy sečteme do jedné buňky. Tak vznikne **matice záměn**.

### Příklad: třídění pošty

Při třídění máme dvě třídy, vyžádanou poštu a spam. Jako **pozitivní** si pro tento příklad zvolíme vyžádanou zprávu. V řádku hledáme, co zpráva ve skutečnosti byla. Sloupec říká, jak ji označil filtr.

![[iosak-matice-zamen.png|Řádky ukazují skutečnost, sloupce předpověď. Z vyžádaných zpráv filtr doručil 50 (TP) a skryl 10 (FN). Ze spamů omylem doručil 5 (FP) a zachytil 100 (TN).]]

**Kde se filtr spletl?** Ztracených 10 vyžádaných zpráv jsou **falešně negativní** případy (FN). Těch 5 spamů, které filtr pustil mezi vyžádané, jsou **falešně pozitivní** případy (FP). Správné výsledky leží na diagonále. Správně je $50+100=150$ případů ze 165, tedy **90,9 %**. Tomuto podílu říkáme **accuracy**.

Tabulka má dvě třídy, a proto je úloha **binární**. Při více třídách má každá z nich svůj řádek a sloupec a správná přiřazení zůstávají na diagonále. U zpráv o počasí tak může být v jedné buňce například počet zpráv o krupobití omylem označených jako silný vítr, i když je celková accuracy vysoká.

### Co se změní, když filtr zpřísníme

Pokud filtr používá skóre pro vyžádanou poštu, vyšší rozhodovací práh ji pustí do schránky jen při vyšším skóre. Může projít méně spamů a současně může filtr schovat více správných zpráv. **Křivka ROC** ukazuje tuto výměnu při různých prazích pomocí dvou podílů.

- **Vodorovně** čti, kolik spamů prošlo ze všech spamů. Tady je to $5/105\approx4{,}8\,\%$.
- **Svisle** čti, kolik chtěných zpráv prošlo ze všech chtěných. Tady je to $50/60\approx83{,}3\,\%$.

Tahle dvě čísla vyznačí jeden bod ROC. Pro celou křivku zkusíme více prahů. Pro náhodné skórování je referencí diagonála.

## Další způsoby klasifikace

| Metoda | Co používá k přiřazení třídy |
|---|---|
| k nejbližších sousedů | Najde $k$ nejpodobnějších označených případů a rozhodne podle jejich tříd. |
| Naivní Bayes | Porovná, jak pravděpodobná je každá třída při zadaných znacích. Pro výpočet předpokládá, že znaky jsou po určení třídy vzájemně nezávislé. |
| SVM | Hledá hranici s co největším odstupem od nejbližších rozhodujících trénovacích bodů. |
| Neuronová síť | Podle příkladů upravuje parametry propojených vrstev. Umí například zařadit text podle jeho sekvence slov. |

### Skóre, třída a skrytá vlastnost

Banka se u úvěru ptá, jestli protistrana splní závazek. To je **kreditní riziko**. **Scoring** přepočítá zadané údaje do skóre. **Rating** pak riziko vyjádří třídou, jejíž význam určuje použitá stupnice.

Pokud banku zajímá ztráta při změně úroku, kurzu nebo ceny, řeší **tržní riziko**. Například 95% **Value at Risk (VaR)** za dané období je hranice, při níž podle modelu zhruba 5 % případů připadá na ještě vyšší ztráty. Jak vysoké tyto nejhorší ztráty budou, se z hranice samotné nedozvíme.

U dotazníku může několik otázek reagovat na stejnou skrytou vlastnost, například spokojenost. **Faktorová analýza** se ptá, jestli jeden nebo více takových faktorů pomůže vysvětlit, proč se odpovědi mění společně. Klasifikátor by přiřadil zákazníkovi předem definovanou třídu.

### Vyzkoušej si

Filtr pustil do schránky 52 ze 60 vyžádaných zpráv a devět ze 105 spamů. **Je pro všechny uživatele lepší než filtr z obrázku?**

**Řešení:** Nový filtr pustí o dvě vyžádané zprávy víc, ale také o čtyři spamy víc. Záleží na tom, která chyba má pro uživatele vážnější dopad.

## Reference

- [MathWorks – dokumentace funkce fitctree](https://www.mathworks.com/help/stats/fitctree.html)
- [Columbia University – princip faktorové analýzy](https://www.publichealth.columbia.edu/research/population-health-methods/exploratory-factor-analysis)
