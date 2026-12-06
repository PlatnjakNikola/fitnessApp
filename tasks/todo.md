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
- [ ] Push na GitHub kad stigne ime repoa, spajanje s Vercelom

## Faza 2 (kasnije)
- [ ] Računi (Supabase) i tjedna liga Mouse → Gorilla
- [ ] DOTS ljestvica prijatelja i grada
- [ ] Napredno mjerenje s pametnom vagom

## Pregled
- 39 testova prolazi, `tsc -b` bez grešaka, build 151 KB gzip za glavni JS (kartica za dijeljenje se učitava tek na klik).
- Prošao sam cijeli tok u Chromeu na 390×844: prvo pokretanje s problemom s koljenima, trening s tri vježbe, "Nešto boli?", kraj s novim rangom, Napredak, Povijest, Liga, Profil, Postavke, tamna tema, uvoz Hevy CSV-a (drugi uvoz istog filea preskače duplikate), izvoz CSV-a. Bez grešaka u konzoli.
- Popravljeno usput: trening se nije otvarao odmah nakon "Kreni" (živi upit kasni), krivi oblici množine, "tesko" bez kvačice, izvoz u UTC umjesto lokalnog vremena, timer odmora je kratko pokazivao 2:01.
