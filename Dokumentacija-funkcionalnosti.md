### Principi programskih jezikov

1. **Feature: Dodajanje novega outfita**

**Namen implementacije:** Omogočiti administratorju hitro dodajanje novih outfitov v bazo.

**Način implementacije:** Obrazec (AddOutfitDialog.kt) z Jetpack Compose omogoča vnos osnovnih podatkov in referenc na oblačila. Podatki se pošljejo na backend API in shranijo v MongoDB.

**Uporaba:** Administrator izpolni obrazec in shrani outfit, ki se takoj prikaže v seznamu.

2. **Feature: Prikaz in filtriranje oblačil**

**Namen implementacije:** Omogočiti pregled vseh oblačil in filtriranje po kategoriji, barvi, velikosti, sezoni.

**Način implementacije:** Prikaz v ClothingItemsScreen.kt z uporabo podatkov iz API-ja in lokalnim filtriranjem v ViewModelu. UI omogoča dinamično filtriranje.

**Uporaba:** Administrator nastavi filtre in pregleda seznam oblačil.

3. **Feature: Generiranje testnih podatkov (faker)**

**Namen implementacije:** Hitro testiranje in inicializacija baze.

**Način implementacije:** Uporaba Kotlin Faker za generacijo podatkov, shranjenih preko API-ja.

**Uporaba:** Administrator nastavi parametre in generira nova oblačila.

4. **Feature: Upravljanje uporabnikov**

**Namen implementacije:** Pregled, dodajanje in brisanje uporabnikov.

**Način implementacije:** Backend API omogoča upravljanje, v aplikaciji je zaslon za uporabnike.

**Uporaba:** Administrator doda ali izbriše uporabnika.

5. **Feature: Brisanje in urejanje entitet**

**Namen implementacije:** Urejanje in brisanje oblačil, outfitov, uporabnikov.

**Način implementacije:** V seznamih je omogočeno brisanje/urejanje s klici na backend.

**Uporaba:** Administrator ureja ali briše entitete.

6. **Feature: Upravljanje slik oblačil**

**Namen implementacije:** Prikaz in shranjevanje slik oblačil.

**Način implementacije:** Slike so URL-ji v bazi, prikazane v seznamu.

**Uporaba:** Administrator vidi slike oblačil.

7. **Feature: Scraper – Uvoz podatkov**

**Namen implementacije:** Samodejni uvoz podatkov s spletnih trgovin.

**Način implementacije:** Scraperji v scraperUtil mapi, uporabnik sproži scraping in shrani rezultate v bazo.

**Uporaba:** Administrator zažene scraping in shrani podatke.

