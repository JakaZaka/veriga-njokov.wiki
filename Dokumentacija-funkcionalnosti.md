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

**Način implementacije:** Express.js ruterji za CRUD operacije z Mongoose. Uporabnik kliče API z HTTP zahtevki iz frontend aplikacije.

```javascript
// desktopAdminRoutes.js
router.get('/users', async (req, res) => {
  const users = await User.find({}).select('-password');
  res.json({ success: true, data: users });
});
```

### 2. Feature: Avtentikacija in seje

**Namen implementacije:** Vzdrževanje uporabniških sej in preverjanje prijave.

**Način implementacije:** express-session s connect-mongo za shranjevanje sej v MongoDB.

```javascript
// app.js
app.use(session({
  secret: 'work hard',
  resave: true,
  saveUninitialized: false,
  store: MongoStore.create({ mongoUrl: process.env.MONGO_URI })
}));
```

### 3. Feature: Upravljanje slik in statičnih datotek

**Namen implementacije:** Strežba slik in statičnih vsebin.

**Način implementacije:** express.static za dostop do slik.

```javascript
// app.js
app.use(express.static(path.join(__dirname, 'public')));
```

### 4. Feature: Docker podpora in konfiguracija

**Namen implementacije:** Poenostaviti zagon backend aplikacije.

**Način implementacije:** Dockerfile pripravi okolje. Administrator zažene z Docker Compose.

```dockerfile
FROM node:18
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm install
COPY . .
CMD ["npm", "run", "dev"]
```

## Frontend

### 1. Feature: Prikaz in filtriranje oblačil ter outfitov

**Namen implementacije:** Prikazati in filtrirati podatke za uporabnika.

**Način implementacije:** React komponente z useEffect za pridobivanje podatkov in lokalno filtriranje.

```javascript
// OutfitList.js
useEffect(() => {
  async function fetchOutfits() {
    const res = await fetch('/api/outfits', { credentials: 'include' });
    const data = await res.json();
    setOutfits(data);
  }
  fetchOutfits();
}, []);
```

### 2. Feature: Dodajanje in urejanje entitet preko obrazcev

**Namen implementacije:** Dodajanje in urejanje podatkov preko UI.

**Način implementacije:** Obrazci pošiljajo podatke na backend z fetch.

```javascript
// AddClothingItem.js
const handleSubmit = async (e) => {
  e.preventDefault();
  await fetch('/api/clothing', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ name, category, color, size, season, imageUrl })
  });
};
```

### 3. Feature: Upravljanje uporabnikov in administracija

**Namen implementacije:** Upravljanje uporabnikov v sistemu.

**Način implementacije:** React komponenta z gumbi za brisanje in urejanje uporabnikov prek API.

```javascript
// AdminDashboard.js
<button onClick={async () => { await handleDeleteUser(userToDelete); }}>Delete</button>
```

### 4. Feature: Prikaz zemljevida, vremena in priporočil

**Namen implementacije:** Prikaz vremenskih podatkov in priporočil.

**Način implementacije:** Klic API in prikaz podatkov v UI.

```javascript
// WeatherTab.js
async function fetchWeatherAndAdvice() {
  const weatherRes = await fetch('/api/weather/current?location=Ljubljana');
  const weatherData = await weatherRes.json();
  setWeather(weatherData);
}
```

### 5. Feature: Docker podpora za frontend

**Namen implementacije:** Poenostaviti zagon frontenda.

**Način implementacije:** Dockerfile pripravi okolje. Administrator zažene frontend z Docker Compose.

```dockerfile
FROM node:18
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm install
COPY . ./
EXPOSE 3000
CMD ["npm", "start"]
```


# Prevajanje programskih jezikov

## 1. Feature: Leksikalni analizator (Scanner)

**Namen implementacije:** Razčlenjevanje vhodnega besedila v tokene.

**Način implementacije:** DFA za razpoznavo tokenov v Scanner.kt, definicija pravil za komentarje in napake. Uporabnik požene Scanner, ki razbije vhodno datoteko na tokene.

```kotlin
val scanner = Scanner(file)
val token = scanner.nextToken()
println(token.lexem + " " + token.token)
```

## 2. Feature: Sintaktični analizator (Parser)

**Namen implementacije:** Gradnja AST iz tokenov.

**Način implementacije:** Recursive descent parser v Parser.kt, podpira konstrukte jezika. Ob napaki izpiše sporočilo z lokacijo.

```kotlin
val parser = Parser(scanner)
val ast = parser.parse()
println(ast)
```

## 3. Feature: Semantični analizator in AST v GeoJSON

**Namen implementacije:** Preverba semantike in izvoz v GeoJSON.

**Način implementacije:** AST razredi s toGeoJSON metodami, preverjanje pravilnosti entitet.

```kotlin
val city = parser.parse()
val geojson = city.toGeoJSON()
println(geojson)
```

## 4. Feature: Podpora za izraze, zanke, pogoje in funkcije

**Namen implementacije:** Podpora naprednim konstrukcijam v DSL-ju.

**Način implementacije:** Parser podpira izraze, pogojne stavke, zanke in funkcije. Primer uporabe v DSL skripti.

```dsl
city "TestCity7" {
  building {
    for (i = 0 to 3) {
      box ((i, i), (i+1, i+2));
    }
  };
}
```

## 5. Feature: Pretvorba v GeoJSON

**Namen implementacije:** Omogočiti prikaz rezultatov na zemljevidu.

**Način implementacije:** AST metode toGeoJSON generirajo GeoJSON.

```kotlin
val city = parser.parse()
println(city.toGeoJSON())
```

## 6. Feature: Testni primeri in robustnost

**Namen implementacije:** Zagotoviti pravilno delovanje prevajalnika.

**Način implementacije:** Testni primeri v testni\_primeri.txt, preverjanje različnih konstrukcij.

```kotlin
val file = File("testni_primeri.txt")
val scanner = Scanner(file)
val parser = Parser(scanner)
println(parser.parse().toGeoJSON())
```

# Sistemska administracija

## Feature: Gostovanje na Azure strežniku

**Namen implementacije:** Zagotoviti razpoložljivost in enostavno dostopnost aplikacije.

**Način implementacije:** Uporaba Microsoft Azure za ustvarjanje in upravljanje virtualnega strežnika, kjer se gostijo backend in baza podatkov.

**Uporaba:** Administrator upravlja strežnik preko SSH, nadzira Docker storitve in podatkovno bazo.

## Feature: Namestitev storitev v okolju Docker

**Namen implementacije:** Poenostaviti namestitev in zaganjanje vseh delov sistema.

**Način implementacije:** Uporaba Dockerfile-ov in Docker Compose za definiranje in orkestracijo storitev frontenda, backenda in baze podatkov.

**Uporaba:** Administrator prenese slike in zažene celoten sistem z eno ukazno vrstico.

## Feature: .env in varnost

**Namen implementacije:** Varno hranjenje občutljivih podatkov in konfiguracij.

**Način implementacije:** Podatki (npr. povezave do baze) so shranjeni v .env datotekah, ki niso del repozitorija.

**Uporaba:** Ob zagonu aplikacija prebere nastavitve iz .env datotek.
