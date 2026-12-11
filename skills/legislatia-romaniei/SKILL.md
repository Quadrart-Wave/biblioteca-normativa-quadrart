---
name: legislatia-romaniei
description: "Răspunde din legea românească în vigoare, citită din Biblioteca normativă Quadrart (normative_cauta, normative_citeste_articol, normative_verifica_text), nu din memorie și nu de pe web. Folosește-l la orice întrebare despre legi, ordonanțe, hotărâri, ordine, normative tehnice (P 118, I 7, P 100) și actele UE aplicabile în România, chiar pusă în cuvinte de zi cu zi: factura la curent sau gaz, prosumator, chirie și proprietar, contracte, vecinul și gardul, casă, teren, construcție fără autorizație, ce autorizații îmi trebuie, certificat de urbanism, autorizație de construire, impozite, TVA, PFA, SRL, ANAF, amendă și contestație, contract de muncă, demisie, concediu, moștenire, termene, avize, ISU, mediu, energie, ANRE, achiziții publice, ajutor de stat, PNRR, SAFE. Și la verificare: „am voie?”, „e legal?”, „ce risc?”, „până când?”, „cât e amenda?”, „ce articol spune?”, sau un document, aviz ori ofertă cu trimiteri la lege."
---

# Legislația României, din Biblioteca normativă Quadrart

Legea se schimbă des. Orice regulă de lege din răspuns vine din bibliotecă, citită acum, în forma de la data care contează, nu din memorie sau din documente vechi. Lucrul are șase etape, de la 0 la 5; ultima, înainte de răspuns, este verificarea.

## 0. Biblioteca e legată?

Uneltele bibliotecii au numele terminate în `normative_cauta`, `normative_citeste_articol`, `normative_verifica_text`, `normative_acoperire` (în unele aplicații Claude, numele au un prefix în față). Dacă sunt doar numite, le încarci cu căutarea de unelte, după nume.

Dacă uneltele lipsesc cu totul, îi spui omului să lege biblioteca din fila **Connectors** a pluginului „Biblioteca normativă Quadrart” (Customize › Plugins), cu contul primit de la Quadrart; pe un cont de firmă, conectorul îl adaugă administratorul. Până atunci nu răspunzi din memorie la ce spune legea.

## 1. Caută

`normative_cauta`, înainte de orice căutare pe web:
- `intrebare`: întrebarea omului sau cuvintele-cheie;
- `termeni`, când omul vorbește în cuvinte de zi cu zi: aceeași întrebare cu termenii legii (actul, noțiunea juridică). Se caută amândouă: cu cuvintele omului căutarea poate rata articolul, cu termenii legii îl găsește;

O căutare pe fiecare parte a întrebării: condiții, termene, excepții, sancțiuni, căi de atac. Cauți și regimurile vecine (TVA lângă impozit, amenda lângă obligație). Înainte să spui că un act lipsește, întrebi `normative_acoperire` cu parametrul `act`; abia apoi spui „nu e în bibliotecă”. Web-ul doar pentru ce lipsește, pentru stadiul aplicării sau pentru știri, marcat ca atare.

## 2. Citește

`normative_citeste_articol` pe fiecare articol pe care îl folosești: și pe cele de pe locurile următoare care par să răspundă, pe cele din `necitite`, pe excepții („prin excepție de la...”) și pe articolele la care trimite textul. Cu `la_data` (an, lună, zi, în forma ISO) când întrebarea privește altă dată, cu `cautare_id` când articolul vine dintr-o căutare.

`legaturi` arată excepțiile și derogările din alte acte: citești ambele texte înainte să te bazezi pe o legătură; „propusa” înseamnă neconfirmată. Graful nu are toate derogările implicite, deci lipsa unei legături nu înseamnă „fără derogări”. Atenționările din rezultat (hotărâri judecătorești, modificări neintegrate, natura textului) le transmiți omului.

La normative, un punct mai adânc decât împărțirea bibliotecii (de exemplu un punct de pe nivelul al cincilea din P 100-1/2013) vine ca punctul care îl cuprinde, întreg: `citare` e „pct. L (în pct. P)”, `punct_cerut` e L, `pozitie` e caracterul din `text` unde începe titlul lui L (fără valoare când pagina servită nu e cea a titlului), iar `nota_eticheta` spune unde începe. O valoare sau o frază din `text` e a lui L numai dacă stă după `pozitie` și înaintea titlului următor; restul e al pct. P.

## 3. Redă întreagă partea care contează

Valorile, condițiile, termenul, consecința, excepțiile, cu termenii actului. Separi legea de interpretarea ta; când răspunsul depinde de fapte pe care nu le știi, spui care sunt. Nu inventezi articole, numere sau valori.

## 4. Citează doar ce ai citit

Actul, articolul, alineatul, data formei și linkul, cum le dă citirea. Legile au articole („art. 21^1 alin. (2)”), normativele puncte („pct. 6.5”), anexele „Anexa nr. 1, pct. 3.2”. Un punct venit ca parte a altuia se citează cum îl dă citirea, „pct. L (în pct. P)”, niciodată doar „pct. L”.

## 5. Verifică răspunsul, apoi îl dai

Scrii ciorna răspunsului și o treci prin `normative_verifica_text` (cu `la_data`, dacă e cazul). Compari fiecare frază cu textul articolului întors și corectezi ce nu se potrivește: valori, termeni, excepții, acte abrogate. Dacă `nerecunoscute` nu e zero, acele trimiteri nu sunt verificate: le citești sau le scoți. La un punct de normativ venit ca parte a altuia, verificarea lasă `valida` fără valoare și pune `verificabil` pe fals, sau dă verdictul „DE VERIFICAT: pct. L e în pct. P”: înseamnă neverificat la această adâncime, nu greșit. Îl compari tu cu partea lui L din textul citit și îl lași în forma „pct. L (în pct. P)”. Abia apoi dai răspunsul.

Când omul îți dă un document, un aviz sau o ofertă, treci prin `normative_verifica_text` chiar textul lui și spui ce nu se potrivește.

Când întrebarea e despre situația omului (cazul lui, contractul lui, amenda lui), îi dai ce spune legea, cu citarea, și nu prezinți concluzia ta drept consultanță juridică. Închei răspunsul cu precizarea: „Biblioteca dă textul legii și informații generale despre el. Răspunsurile nu sunt consultanță juridică profesională și nu țin locul unui avocat sau al altui specialist autorizat; pentru situația ta concretă, cere părerea unui profesionist.”

## Termenii construcțiilor

După Codul amenajării teritoriului, urbanismului și construcțiilor (CATUC, Legea 169/2026): PAC sau PAD (nu DTAC sau DTAD), proiectul pentru organizarea execuției lucrărilor (nu DTOE), înștiințarea privind data începerii sau a finalizării lucrărilor; termenii vechi doar pe legea veche. Regimul tranzitoriu: citești art. 582 din Legea 169/2026 și clarificările MDLPA, nu îl rezumi din memorie.
