# Principi programskih jezikov

## 1. Feature: Dodajanje novega outfita

**Namen implementacije:** Omogočiti administratorju hitro dodajanje novih outfitov v bazo.

**Način implementacije:** Obrazec (AddOutfitDialog.kt) z Jetpack Compose omogoča vnos osnovnih podatkov in referenc na oblačila. Podatki se pošljejo na backend API in shranijo v MongoDB.

**Uporaba:** Administrator izpolni obrazec in shrani outfit, ki se takoj prikaže v seznamu.

## 2. Feature: Prikaz in filtriranje oblačil

**Namen implementacije:** Omogočiti pregled vseh oblačil in filtriranje po kategoriji, barvi, velikosti, sezoni.

**Način implementacije:** Prikaz v ClothingItemsScreen.kt z uporabo podatkov iz API-ja in lokalnim filtriranjem v ViewModelu. UI omogoča dinamično filtriranje.

**Uporaba:** Administrator nastavi filtre in pregleda seznam oblačil.

## 3. Feature: Generiranje testnih podatkov (faker)

**Namen implementacije:** Hitro testiranje in inicializacija baze.

**Način implementacije:** Uporaba Kotlin Faker za generacijo podatkov, shranjenih preko API-ja.

**Uporaba:** Administrator nastavi parametre in generira nova oblačila.

## 4. Feature: Upravljanje uporabnikov

**Namen implementacije:** Pregled, dodajanje in brisanje uporabnikov.

**Način implementacije:** Backend API omogoča upravljanje, v aplikaciji je zaslon za uporabnike.

**Uporaba:** Administrator doda ali izbriše uporabnika.

## 5. Feature: Brisanje in urejanje entitet

**Namen implementacije:** Urejanje in brisanje oblačil, outfitov, uporabnikov.

**Način implementacije:** V seznamih je omogočeno brisanje/urejanje s klici na backend.

**Uporaba:** Administrator ureja ali briše entitete.

## 6. Feature: Upravljanje slik oblačil

**Namen implementacije:** Prikaz in shranjevanje slik oblačil.

**Način implementacije:** Slike so URL-ji v bazi, prikazane v seznamu.

**Uporaba:** Administrator vidi slike oblačil.

## 7. Feature: Scraper – Uvoz podatkov

**Namen implementacije:** Samodejni uvoz podatkov s spletnih trgovin.

**Način implementacije:** Scraperji v scraperUtil mapi, uporabnik sproži scraping in shrani rezultate v bazo.

**Uporaba:** Administrator zažene scraping in shrani podatke.


# Spletno programiranje

## Backend

### 1. Feature: REST API za upravljanje oblačil, outfitov in uporabnikov

**Namen implementacije:** Omogočiti upravljanje podatkovnih entitet iz frontenda.

**Način implementacije:** Implementacija Express.js ruterjev za CRUD operacije z uporabo Mongoose. Uporablja se za pridobivanje, dodajanje, posodabljanje in brisanje oblačil, outfitov in uporabnikov. Uporabnik kliče API preko HTTP zahtevkov iz frontend aplikacije.

### 2. Feature: Avtentikacija in seje

**Namen implementacije:** Omogočiti vzdrževanje uporabniških sej in preverjanje prijave.

**Način implementacije:** Express-session s connect-mongo za shranjevanje sej v bazo. Ob prijavi frontend shrani sejo in backend preveri pristnost pri vsakem klicu.

### 3. Feature: Upravljanje slik in statičnih datotek

**Namen implementacije:** Strežba slik in statičnih vsebin aplikacije.

**Način implementacije:** express.static za dostop do slik in drugih virov. Uporabnik preko UI vidi slike iz te poti.

### 4. Feature: Docker podpora in konfiguracija

**Namen implementacije:** Omogočiti lahek zagon backend aplikacije.

**Način implementacije:** Dockerfile pripravi okolje za node strežnik. Administrator zažene backend preko Docker Compose.

## Frontend

### 1. Feature: Prikaz in filtriranje oblačil ter outfitov

**Namen implementacije:** Omogočiti uporabniku pregled in filtriranje oblačil in outfitov.

**Način implementacije:** React komponente prikazujejo seznam in omogočajo filtriranje preko lokalnega stanja. Uporabnik izbere filtre in vidi posodobljen seznam.

### 2. Feature: Dodajanje in urejanje entitet preko obrazcev

**Namen implementacije:** Omogočiti dodajanje in urejanje podatkov preko UI.

**Način implementacije:** Obrazci v React komponentah pošiljajo podatke na backend API z uporabo fetch. Uporabnik vnese podatke in shrani preko gumba.

### 3. Feature: Upravljanje uporabnikov in administracija

**Namen implementacije:** Omogočiti administratorju upravljanje uporabnikov.

**Način implementacije:** React komponente prikazujejo seznam uporabnikov z možnostjo brisanja ali urejanja. Klic na API za vsako operacijo. Uporabnik klikne gumb za akcijo.

### 4. Feature: Prikaz zemljevida, vremena in priporočil

**Namen implementacije:** Prikazati vremenske podatke in predlagati outfite.

**Način implementacije:** React komponenta pokliče API in prikaže podatke. Uporabnik vidi trenutno vreme in priporočila.

### 5. Feature: Docker podpora za frontend

**Namen implementacije:** Omogočiti lahek zagon frontend aplikacije.

**Način implementacije:** Dockerfile definira okolje za React aplikacijo. Administrator zažene frontend z Docker Compose.
