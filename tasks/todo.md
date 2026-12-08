# Rangiraj, faza 1 (MVP)

## Plan
- [x] Postavljanje: Vite, React, TypeScript, Dexie, PWA, fontovi, Vitest
- [x] Logika: rang (omjer s kilažom, dob), DOTS, kondicija, XP s dnevnim maksimumom, niz s jokerom, staž, progresija, plan po splitu, zamjene za bolne zglobove, Navy, trofej, značke, CSV uvoz i izvoz
- [x] Baza i stanje: Dexie tablice, živi upiti, izračun pregleda, akcije
- [x] Ekrani: prvo pokretanje, Danas, Trening, Novi rang, Kraj treninga
- [x] Ekrani: Napredak (snaga, kondicija, tijelo), Povijest, detalj treninga, detalj vježbe, Liga, Profil, Postavke
- [x] Kartica za dijeljenje (PNG 1080×1920, bez kilaže)
- [x] Ikone, manifest, vercel.json, README
- [x] Provjera: testovi, tsc, build, prolaz kroz aplikaciju u pregledniku
- [ ] Push na GitHub kad repo postoji, spajanje s Vercelom

## Faza 2 (kasnije)
- [ ] Računi (Supabase) i tjedna liga Mouse → Gorilla
- [ ] DOTS ljestvica prijatelja i grada
- [ ] Napredno mjerenje s pametnom vagom

## Pregled
- 39 testova prolazi, `tsc -b` bez grešaka, build 151 KB gzip za glavni JS (kartica za dijeljenje se učitava tek na klik).
- Prošao sam cijeli tok u Chromeu na 390×844: prvo pokretanje s problemom s koljenima, trening s tri vježbe, "Nešto boli?", kraj s novim rangom, Napredak, Povijest, Liga, Profil, Postavke, tamna tema, uvoz Hevy CSV-a (drugi uvoz istog filea preskače duplikate), izvoz CSV-a. Bez grešaka u konzoli.
- Popravljeno usput: trening se nije otvarao odmah nakon "Kreni" (živi upit kasni), krivi oblici množine, "tesko" bez kvačice, izvoz u UTC umjesto lokalnog vremena, timer odmora je kratko pokazivao 2:01.

## Pregled koda (7. 12. 2026.)
Tri neovisna pregleda (logika, podaci, ekrani) plus moj. Svaki nalaz provjeren u kodu ili testom prije popravka.

- [x] Unos: sheet više ne krade fokus (tipkanje u pretrazi i mjerenjima gubilo je slova)
- [x] Dvostruki dodir: Kreni, Završi i Uvezi rade samo jednom (provjera i upis u istoj transakciji)
- [x] Trening: štoperica sprema izmjereno vrijeme, zagrijavajuća serija se odznači sama, zamjena vježbe prekida uređivanje, redni brojevi nakon brisanja, 61,25 kg ostaje 61,25
- [x] Bodovi: tjedni bonus jednom tjedno i broji samo treninge s bodovima, test i mjerenje najviše jednom tjedno, dnevni maksimum broji samo treninge
- [x] Plan: nikad vježba koja opterećuje bolni zglob (ni kad su druge isključene), zamjene poštuju zglobove iz profila, vježbe s rangom do 10 ponavljanja, sljedeći dan je onaj iza zadnjeg odrađenog
- [x] Progresija: kilaža raste tek kad su sve planirane serije na vrhu; teška glavna serija blokira povećanje
- [x] Rang: ukupni rang tek s rezultatom u tri skupine, "koliko fali" zaokružuje cilj prema gore, značke i trofej gledaju samu vježbu, trofej prati godinu u kojoj si
- [x] Unosi s greškom: provjera raspona za mjerenja, testove i serije; mjerenja i testovi se mogu obrisati; brisanje treninga briše i njegove značke
- [x] Uvoz i izvoz: Strong F i D serije, asistirane, Smith i strojne varijante ostaju vlastite vježbe, izvoz za hrvatski Excel (točka-zarez, decimalni zarez, BOM, bez formula)
- [x] Sitnice: Natrag ne izlazi iz aplikacije, novi ekran kreće od vrha, ime nije obavezno, sakrivena kilaža se ne vidi ni u trofeju i značkama, množina, kontrast boja ranga, tipke 44 px
- [x] Pojednostavljeno: mrtvi kod, duplikati (opis serije, DOTS, nazivi zglobova i opreme, Natrag, preuzimanje), jedno učitavanje podataka za ekran i akcije

### Rezultat
- 63 testa (24 nova, od toga 10 integracijskih nad pravom bazom u fake-indexeddb), `tsc -b` čist, build prolazi.
- Prolaz u Chromeu na 360×780 s 32 provjere, sve prolaze, konzola bez grešaka. Ista skripta na staroj verziji pada već na četvrtoj provjeri.
- Ostavljeno za kasnije: brzina s puno povijesti (svaka spremljena serija ponovno čita sve tablice; osjetit će se tek nakon par godina podataka ili velikog uvoza).

## Faze 1 do 4 (8. 12. 2026.)
- [x] Sigurnosna kopija: jedna JSON datoteka sa svim tablicama, provjera prije vraćanja, vraćanje iz Postavki ili s prvog ekrana na novom mobitelu, podsjetnik na Danas nakon 5 treninga ako kopija nije rađena 30 dana
- [x] Ekran ostaje upaljen dok je otvoren trening (Wake Lock, ponovno nakon povratka u aplikaciju); dva kratka zvuka i vibracija na kraju odmora, prekidač u Postavkama
- [x] Trajna zamjena vježbe u planu: dodir na vježbu u Postavkama, nude se samo vježbe iz iste skupine koje odgovaraju opremi i zglobovima (i vlastite); zamjena ostaje kad se plan ponovno složi, može se vratiti; brisanje vlastite vježbe vraća izvornu
- [x] Promjena cilja, opreme ili zglobova zadrži odabrani split
- [x] Testovi na GitHubu: tipovi, Vitest, build i Playwright prolaz kroz aplikaciju na svaki push
- [ ] Faza 5, računi i liga: nakon GitHuba

### Rezultat
- 69 testova (Vitest) prolazi u četiri vremenske zone; tipovi aplikacije i e2e testa čisti; build prolazi.
- E2e test (`e2e/rangiraj.spec.ts`) prolazi lokalno, i u UTC-u kao na GitHubu. Kad sam namjerno vratio grešku sa sheetom, test je pao na tom koraku.
