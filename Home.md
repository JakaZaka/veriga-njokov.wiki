# Closy - digitalna omara

Dobrodošli v dokumentacijo projekta **Closy** – digitalni dvojček omar v mestu. Da, tudi **tvoje**.

Vsebina:

[Projektne specifikacije](https://github.com/JakaZaka/veriga-njokov/wiki#projektne-specifikacije)

[Navodila za namestitev](Navodila-za-namestitev)

[Primeri uporabe](Primeri-uporabe)

[Dokumentacija funkcionalnosti](Dokumentacija-funkcionalnosti)


## [Projektne specifikacije](Projektne-specifikacije)
## 1.1 Namen projekta
Projekt Closy je razvit kot digitalna garderobna rešitev, namenjena uporabnikom, ki si želijo imeti boljši pregled nad svojimi oblačili, lažje načrtovati dnevne outfit-e, prejemati pametna priporočila glede izbire oblačil glede na vreme, ter sodelovati v trajnostni izmenjavi oblačil z drugimi uporabniki.

Ciljne skupine uporabnikov:

* **Končni uporabniki**: Posamezniki, ki želijo poenostaviti upravljanje garderobe. Ljubitelji mode, ki iščejo vsakodnevno inspiracijo. Osebe, ki spodbujajo krožno rabo oblačil (second-hand, izmenjave). Kupci, ki želijo odkrivati lokalne trgovine in aktualne modne kose.

* **Sistemski razvijalci**: Osebe, ki preverjajo pravilno delovanje celotnega sistema in končne rešitve.


## 1.2 Opis rešitve

Closy je mobilna in spletna aplikacija, ki uporabniku omogoča:

* upravljanje lastne garderobe s fotografijami in klasifikacijo oblačil,

* sestavljanje outfit-ov,

* prejemanje predlogov na podlagi vremena,

* iskanje oblačil v trgovinah in omarah drugih uporabnikov,

* izmenjavo oblačil z drugimi,

* pregled omar drugih uporabnikov (njihovih oblačil in outfit-ov) in bližnjih trgovin na zemljevidu.

Rešitev se naslanja na elemente pametne mode, družbenega sodelovanja, lokalne povezljivosti in trajnostne rabe.

Closy sistematično naslavlja uporabniške potrebe z:

* digitalizacijo garderobe,

* avtomatiziranimi stilskimi priporočili,

* socialnimi funkcijami,

* podporo za trajnostno izmenjavo,

* lokalnim iskanjem fizičnih virov (trgovin/omare).

Struktura repozitorija:

```/closy-project
│
├── /web/
│ ├── /backend/ # Backend aplikacija (Node.js + Express)
│ └── /frontend/ # Spletna aplikacija (React)
│
├── /DesktopApp/ # Namizna aplikacija administratorja (Kotlin + Jetpack Compose)
│
├── /DomainSpecificLanguage/ # Domensko specifičen jezik za prikaz lokacij na zemljevidu
│
├── /.github/workflows/ # GitHub Actions za avtomatizacijo
│
├── README.md # Osnovna predstavitev projekta
└── .gitignore # Git ignorirane datoteke in mape
```

## 1.3 Funkcionalne zahteve

### Ključne funkcionalnosti:

* Prikaz uporabnikove garderobe (z dodajanjem, urejanjem in brisanjem oblačil)

* Kategorizacija oblačil po tipu, podtipu, barvi

* Nalaganje fotografij oblačil v digitalno garderobo

* Sestavljanje in shranjevanje outfitov iz uporabnikovih oblačil

* Personalizirana priporočila outfitov glede na vremenske razmere

* Zemljevid trgovin z oblačili v Mariboru (z imeni, lokacijo, delovnim časom)

* Zemljevid omar drugih uporabnikov s prikazom oblačil in outfitov

* Možnost označevanja oblačil kot »Pripravljen dati« za izmenjavo

* Srčkanje oblačil in dodajanje na seznam želja (iz trgovin in od uporabnikov)

* Pošiljanje prošenj za prevzem oblačila med uporabniki

* Upravljanje in prikaz obvestil o poslanih/sprejetih prošnjah

* Vpogled v profil drugih uporabnikov z njihovimi outfit-i in omaro

* Sistem odzivov: »ogenj« za outfite in »srček« za oblačila

* Prijava in registracija uporabnikov

* Urejanje profila in kontaktnih informacij

* Graf s statistiko uporabnikove omare (katera oblačila se v njej nahajajo)

* Graf s statistiko izmenjav oblačil v posameznih delih Maribora (Tabor, Center, Tezno, Magdalena, ...)

* Graf s statistiko tipov nazadnje ustvarjenih outfitov v celotni aplikaciji 

* Shranjevanje vseh podatkov v MongoDB podatkovno bazo

* Vmesnik za administratorja, možnost brisanja uporabnikov in prefleda sistemskih namestitev

* Namizna aplikacija za administratorja za uporavljanje scraper-ja in baze podatkov

### Sistemske zahteve:

* **Frontend**:
  - Namizna aplikacija za administratorja: Kotlin + Jetpack Compose
  - Spletna aplikacija: React

* **Backend**:
  - Node.js + Express

* **Baza podatkov**:
  - MongoDB

* **Docker in kontejnerizacija**:
  - Docker Compose

* **Gostovanje in infrastruktura**:
  - Microsoft Azure

