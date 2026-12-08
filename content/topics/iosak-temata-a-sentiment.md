---
title: "Analýza témat a sentimentu"
course: iosak
type: topic
tags: [iosak, datamining]
sources: []
created: 2026-12-06
updated: 2026-12-08
---

# Analýza témat a sentimentu

„Doručení rychlé, balík poškozený.“ **O čem zákazník píše a jak to hodnotí?** V jedné recenzi chválí doručení a kritizuje poškození balíku. Analýza témat hledá, co lidé zmiňují. Analýza sentimentu hledá, jak o tom mluví.

## Témata v dokumentech

### Témata v recenzích potravin

„Káva má výraznou chuť a čajový sáček krásně voní.“ V jedné recenzi se mísí káva a čaj. Pokud model v celém souboru najde skupiny „káva, chuť, pražení“ a „čaj, sáček, voda“, můžeme je pracovně pojmenovat **káva** a **čaj**. Přečtením typických recenzí ověříme, jestli názvy sedí.

**LDA** odhaduje, jak typické je slovo pro jednotlivá témata a jak silně je téma zastoupené v jednotlivých dokumentech. Jeden text může patřit zčásti k oběma skupinám a v obou skupinách může být třeba „chuť“. Počet témat zadáváme předem. Příliš malý počet může spojit kávu a čaj do obecných „nápojů“. Příliš velký může jednu skupinu zbytečně rozdělit.

## Sentiment a VADER

### Příklad: dvě vyjádření k téže osobě

Porovnej anglické věty „John is good boy!“ a „John is bad boy!“. Nástroj **VADER** v těchto příkladech vrátí souhrnné skóre *compound* přibližně **0,49** a **−0,58**.

![[iosak-skala-sentimentu.png|Na škále od minus jedné do plus jedné leží záporné hodnoty vlevo a kladné vpravo.]]

Skóre leží mezi −1 a +1. Směr vystihuje znaménko a velikost říká, jak silně nástroj vyznění odhaduje. Při třídění vět rozhodují zvolené prahy. Například skóre −0,02 má záporné znaménko a přesto může být neutrální. Při běžně používaných prazích je skóre od +0,05 kladné a od −0,05 směrem dolů záporné. Mezi nimi je neutrální pásmo.

VADER vychází ze slovníku a pravidel. Započítá například zesílení v „very good“ i zápor v „not good“. Když při přípravě textu vynecháš „not“, může kladné slovo převážit a výsledek se obrátí. Nástroj závisí na jazyce a přesné podobě textu. Ironie nebo neobvyklý kontext stále mohou vést k chybnému skóre.

## Hlášení poruchy a údržba

- **Únik už je nahlášený.** Z textu „pod strojem je olej, tlak klesá“ může systém navrhnout hydraulickou závadu. To je klasifikace. Technik ověří, odkud olej teče. Jiné kategorie mohou být mechanická, elektronická nebo softwarová závada.
- **Poruše se snažíme předejít.** Systém sleduje dřívější příznaky, například růst vibrací, a odhaduje, kdy bude potřeba údržba. To je prediktivní údržba.

### Vyzkoušej si

Ve skupině slov vyšla „cena“, „drahý“ a „sleva“. Co z toho zjistíš o tématu a co bys ještě ověřil při hodnocení sentimentu?

**Řešení:** Slova napovídají téma ceny. „Příjemná sleva“ a „sleva byla zklamání“ ale vyjadřují jiný postoj. Pro vyznění potřebujeme zkoumat jednotlivé formulace.

## Související stránky

- [[iosak-dolovani-z-dat|Dolování z dat a práce s textem]] – příprava dokumentů a jejich reprezentace.
- [[iosak-klasifikacni-stromy|Klasifikace a rozhodovací stromy]] – předem známé kategorie a kontrola správnosti.
- [[iosak|Operační a systémová analýza]] – přehled předmětu.

## Reference

- [VADER – dokumentace skóre a příklady](https://github.com/cjhutto/vaderSentiment#about-the-scoring)
