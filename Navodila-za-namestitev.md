# Predpogoji
* Docker
* Docker Compose
* Node.js (če želite zagnati backend lokalno)
* Git (kloniranje repozitorija)

# Namestitev spletne aplikacije
1. Klonirajte repozitorij
```
git clone https://github.com/JakaZaka/veriga-njokov.git
cd closy-project
```

2. Zagon sistema z Docker Compose

V korenskem direktoriju poženite:
```
docker-compose up --build
```

To bo zagnalo:
MongoDB bazo
Backend (Node.js)
Frontend (React aplikacija)

Dostopate lahko prek naslova 
```
http://localhost:3000
```

# Prijava v sistem in uporaba spletne aplikacije
1. Registracija uporabnika

     * Odprite aplikacijo v brskalniku (http://localhost:3000)

     * Kliknite "Register"

     *  Vnesite zahtevane podatke: e-mail, username (uporabniško ime), password (geslo), phone number (telefonka številka), contact e-mail (elektronska pošta za kontaktiranje), location (naslov)

     *  Potrdite registracijo

2. Prijava

     * Po uspešni registraciji se vrnite na prijavni obrazec klikom na "login"

     * Vnesite svoje uporabniško ime in geslo

     * Po uspešni prijavi boste preusmerjeni na glavno stran aplikacije

3. Po uspešni prijavi uporabnik lahko:

     * Dodaja, ureja in briše oblačila v svoji digitalni omari

     * Kategorizira oblačila po tipu, barvi in podtipu

     * Nalaga fotografije oblačil

     * Sestavlja outfite iz svojih oblačil in jih shranjuje

     * Pregleduje priporočene kose glede na vreme

     * Brska po zemljevidu trgovin z oblačili v Mariboru

     * Gleda zemljevide omar drugih uporabnikov z označenimi oblačili in outfiti

     * Označuje oblačila kot »Want to give« za izmenjavo

     * Pošilja prošnje za prevzem oblačila

     * Prejema in upravlja prošnje za prevzem njegovih oblačil

     * Vidi profile drugih uporabnikov, njihov stil in omaro

     * Daje reakcije: ogenj za outfite, srček za oblačila

     * Ureja svoj profil in kontaktne podatke

     * Pridobi statistični vpogled v svojo omaro

     * Gleda statistike izmenjav po mestnih četrtih

     * Vidi najpogostejše tipe outfitov v celotni aplikaciji

4. Po uspešni prijai administrator lahko:

     * Briše uporabnike

     * Uporabnikom dodeljuje status administratorja

     * Dodaja nove trgovine in lokacije trgovin

# Namestitev in uporaba namizne aplikacije (za administratorje)

1. Zagon

Odprite projekt v IntelliJ IDEA ali v drugem kotlin IDE. Zaženite datoteko main.kt.

2. Uporaba po zagonu

     * Uporaba grafičnega vmesnika za dodajanje, brisanje in urejanje podatkov v bazi MongoDB

     * Klik na »Scraper« zaženete pridobivanje podatkov iz zunanjih virov (spletne strani trgovin in vremenski napoved)