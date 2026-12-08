---
title: "Procvičování operační a systémové analýzy"
course: iosak
type: output
tags: [iosak, predikce, klasifikace, rozhodovani]
sources: []
created: 2026-12-06
updated: 2026-12-08
---

# Procvičování operační a systémové analýzy

Řešení jsou pod zadáním každé sady. [Řešení sady 1](#řešení-sady-1) · [Řešení sady 2](#řešení-sady-2)

## Sada 1: rozhodování, optimalizace a plánování

1. **Systém a model.** V expedici přicházejí objednávky, procházejí skladem a odcházejí zásilky. Co je vstup, co výstup a jakou část skutečnosti by zachytil model doby expedice?
2. **Náklady bez pravděpodobností.** Varianta A může stát 10 nebo 30, varianta B 15 nebo 20. Co vybere Wald a co optimistické kritérium?
3. **Očekávaná hodnota.** Použij stejné náklady jako v úloze 2. První stav má pravděpodobnost 80 %. Kterou variantu bys zvolil podle očekávaného nákladu? Změní se volba, když má první stav pravděpodobnost jen 50 %?
4. **Omezení.** Každý kus A potřebuje 3 hodiny a kus B 2 hodiny. Stroj má nejvýše 18 hodin. Zapiš omezení a převeď je na rovnici s přídatnou proměnnou.
5. **Simplex.** Chceš zvýšit jednu proměnnou. V jejím sloupci jsou shora koeficienty 2, 3 a −1. Na pravých stranách příslušných řádků stojí 8, 9 a 2. Které omezení tě zastaví nejdřív?
6. **Doprava.** Dodavatelé mohou dodat 45 jednotek, odběratelé požadují 50. Jak vyrovnáš tabulku? Co znamená přeprava vykázaná z fiktivního zdroje?
7. **Vogelova metoda.** V jednom řádku zbyly sazby 2, 4 a 11, v druhém 6, 9 a 13. Spočítej řádkové diference a porovnej je.
8. **Zásoby.** Za rok se spotřebuje 600 kusů. Objednávka stojí 30 Kč a roční držení jednoho kusu 1 Kč. Urči velikost objednávky v základním EOQ a přibližný počet objednávek za rok.
9. **CPM.** Od startu mohou paralelně běžet A (3 dny) a B (5 dnů). C (2 dny) čeká na obě. Urči délku projektu, kritickou cestu a rezervu A.
10. **PERT.** Odhady trvání činnosti jsou 1, 4 a 13 dnů od optimistického po pesimistický. Jaké je očekávané trvání podle PERT? Proč vyjde méně než prostým průměrem?

### Řešení sady 1

1. [[iosak-system-a-rozhodovani|Systém a model]]. Objednávka vstupuje do expedice a zásilka z ní odchází. Abychom zjistili celkový čas, potřebujeme třeba čas vychystávání a balení a to, kdy jedno navazuje na druhé. Barvu krabice klidně vynecháme, pokud dobu práce neovlivní.
2. [[iosak-system-a-rozhodovani|Náklady bez pravděpodobností]]. Pokud chceš co nejnižší nejhorší účet, porovnej 30 u A s 20 u B. **Wald vybere B**. Pokud tě zajímá nejlepší možný výsledek, porovnej 10 u A s 15 u B. **Optimistické pravidlo vybere A**.
3. [[iosak-system-a-rozhodovani|Očekávaná hodnota]]. První stav se započítá z 80 % a druhý ze zbývajících 20 %. U A vyjde $0{,}8\cdot10+0{,}2\cdot30=14$, u B $0{,}8\cdot15+0{,}2\cdot20=16$. **Bayes vybere A**. Při stejné váze obou stavů stojí A v průměru 20 a B 17,5. V tom případě vybere B.
4. [[iosak-linearni-programovani|Omezení]]. Vyrobíš-li $x$ kusů A a $y$ kusů B, zabere to $3x+2y$ hodin. K dispozici je nejvýš 18, tedy $3x+2y\leq 18$. Když připočteš nevyužité hodiny $s\geq0$, dostaneš rovnici $3x+2y+s=18$.
5. [[iosak-linearni-programovani|Simplex]]. První řádek dovolí zvýšení o $8/2=4$, druhý jen o $9/3=3$. **Zastavíme u druhého řádku**, protože vyčerpá rezervu jako první. V třetím řádku je koeficient −1 a jeho rezerva by se při růstu zvětšovala.
6. [[iosak-doprava-a-zasoby|Doprava]]. Chybí $50-45=5$ jednotek nabídky. Přidáme tedy fiktivního dodavatele s nabídkou 5. Přeprava z jeho řádku ukazuje, komu bude část skutečné dodávky chybět.
7. [[iosak-doprava-a-zasoby|Vogelova metoda]]. Když ztratíš nejlevnější trasu v prvním řádku, náhradní stojí $4-2=2$ navíc za kus. Ve druhém je rozdíl $9-6=3$. Mezi řádky má tedy přednost druhý. Před vybráním trasy ještě stejným způsobem spočítej a porovnej diference sloupců.
8. [[iosak-doprava-a-zasoby|Zásoby]]. Za rok potřebujeme $D=600$ kusů. Objednání má náklad $K=30$ Kč a držení jednoho kusu za rok $h=1$ Kč. Dosazením do EOQ vyjde $q^*=\sqrt{2\cdot600\cdot30/1}\approx190$ kusů. Poměr $600/q^*$ je asi 3,16 objednávky za rok. Je to průměrná frekvence ve spojitém modelu. Plán skutečných objednávek pracuje s celými objednávkami a kusy.
9. [[iosak-sitova-analyza|CPM]]. Na A se čeká tři dny, na B pět. **C čeká na obě práce**. B skončí později, takže C může začít až po pěti dnech a trvá další dva dny. Projekt trvá 7 dní a kritická cesta je B → C. A končí nejdřív ve 3 a stačí do 5, takže má rezervu dva dny.
10. [[iosak-sitova-analyza|PERT]]. Nejpravděpodobnější 4 dny počítej čtyřikrát, krajní odhady jednou. Vyjde $(1+4\cdot4+13)/6=5$ dnů. Prostý průměr je 6 dnů, protože vysoký krajní odhad má stejnou váhu jako nejpravděpodobnější hodnota.

## Sada 2: predikce, klasifikace a text

1. **Diference.** Pro řadu 10, 14, 11, 16 spočítej běžné rozdíly a pak rozdíly při zpoždění 2. Které dvojice hodnot při každém výpočtu porovnáváš?
2. **Výběr modelu.** Co znamená $d=1$ a $q=0$ v ARIMA(2, 1, 0)? Pokud jsme ARIMA(2, 1, 0) vybrali podle nejmenší chyby na odloženém týdnu, můžeme na stejném týdnu udělat závěrečnou kontrolu?
3. **Chyba predikce.** Skutečnost je 8 a 16, predikce 10 a 12. Spočítej MSE a MAPE. Která odchylka víc ovlivní MSE?
4. **Pásmo.** Dva modely mají stejnou bodovou predikci. Jeden má pro stejnou nominální úroveň mnohem širší pásmo. Co tento rozdíl znamená a co z něj nelze určit?
5. **Strom.** Pokud platí $x<5$, jdi doleva do třídy L. V opačném případě jdi doprava do H. Jak dopadne záznam s $x=5$?
6. **Matice záměn.** Model správně poznal 15 závad i 72 bezporuchových případů. Čtyřikrát hlásil závadu bez důvodu, devět závad přehlédl. Jaká je celková accuracy? Jaký podíl všech skutečných závad zachytil?
7. **Faktorová analýza.** Více otázek dotazníku zřejmě měří společnou spokojenost, která se přímo neměří. Jaký je rozdíl mezi hledáním faktoru a klasifikováním jednotlivých zákazníků?
8. **Předzpracování.** Napiš bigramy z textu „rychlé doručení balíku“. Proč u hodnocení sentimentu záleží na tom, zda v textu zachováš zápor?
9. **Témata a sentiment.** Skupina slov „pošta, kurýr, převzetí“ popisuje opakující se obsah recenzí. Jaký typ analýzy ji pomohl najít? Co by navíc ukázalo vyhodnocení sentimentu?
10. **VADER a údržba.** Co můžeš vyčíst ze záporného compound skóre? Jak se liší klasifikace už nahlášeného úniku a údržba, která mu chce předejít?

### Řešení sady 2

1. [[iosak-casove-rady|Diference]]. Pro běžnou diferenci odečti předchozí hodnotu. Získáš $14-10=4$, $11-14=-3$ a $16-11=5$. Při zpoždění 2 se díváš o dvě měření zpět. První dvojice je třetí měření s prvním, druhá čtvrté s druhým. Vyjde $11-10=1$ a $16-14=2$.
2. [[iosak-predikce-casovych-rad|Výběr modelu]]. Při $d=1$ jednou přepíšeme hodnoty na rozdíly sousedů. První číslo 2 říká, že model využije dva předchozí rozdíly. Při $q=0$ nepřidává zvláštní složku pro starší chyby modelu. První odložený týden ovlivnil výběr modelu. Pro závěrečnou kontrolu použijeme další časově navazující týden, který jsme při výběru neviděli.
3. [[iosak-predikce-casovych-rad|Chyba predikce]]. Poprvé je odchylka 2, podruhé 4. Čtverce 4 a 16 dají po zprůměrování **MSE 10**. Druhá odchylka přispívá čtyřikrát víc. U MAPE porovnáš každou odchylku s příslušnou skutečností. $2/8$ i $4/16$ je 25 %, takže **MAPE je 25 %**.
4. [[iosak-predikce-casovych-rad|Pásmo]]. Širší pásmo vyjadřuje větší nejistotu podle daného modelu. Z pásma samotného nezjistíš, který bodový odhad bude přesnější. K tomu potřebuješ porovnání se skutečnými hodnotami, na nichž se model neučil.
5. [[iosak-klasifikacni-stromy|Strom]]. Pět je na hranici a větev doleva platí jen pro čísla menší než pět. Pokračuješ tedy doprava do **H**.
6. [[iosak-klasifikacni-stromy|Matice záměn]]. Z celkem 100 případů je správně $15+72=87$, takže **accuracy je 87 %**. Pro zachycení závad počítej jen skutečné závady. Je jich $15+9=24$, z toho model našel 15. To je **62,5 %**.
7. [[iosak-klasifikacni-stromy|Faktorová analýza]]. Zkoumáš, jestli se více odpovědí mění společně, protože odrážejí jednu skrytou vlastnost, třeba spokojenost. Při klasifikaci bys každého zákazníka zařazoval do některé z předem určených tříd.
8. [[iosak-dolovani-z-dat|Předzpracování]]. Bigramy jsou „rychlé doručení“ a „doručení balíku“. V anglickém „not good“ zápor mění hodnocení. Vynecháním „not“ by zůstalo pozitivní „good“.
9. [[iosak-temata-a-sentiment|Témata a sentiment]]. Analýza témat našla skupinu slov, kterou můžeme vyložit jako doručování. Hodnocení sentimentu by ukázalo, jestli konkrétní recenzent doručení spíš chválí nebo kritizuje.
10. [[iosak-temata-a-sentiment|VADER a údržba]]. Mínus ukazuje záporný směr skóre, ale malý záporný výsledek může pořád spadat do neutrálního pásma. Typ poruchy už popsané v hlášení je úloha pro klasifikaci. Při prediktivní údržbě sledujeme známky možné budoucí závady a snažíme se zasáhnout předem.

Další řešené příklady najdeš v [[iosak|kapitolách předmětu]].
