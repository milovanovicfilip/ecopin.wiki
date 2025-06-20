# EcoPin - Dokumentacija projekta

## 1. Projekne specifikacije

### 1.1 Namen projekta
EcoPin je spletna aplikacija, namenjena spodbujanju pravilnega ločevanja odpadkov in sodelovanju uporabnikov pri ohranjanju čistosti okolja. Razvita je kot študentski projekt na Fakulteti za elektrotehniko, računalništvo in informatiko.

**Ciljne skupine uporabnikov:**
- **Navadni uporabniki**: Iskanje lokacij za odlaganje odpadkov in prijava težav
- **Administratorji**: Upravljanje sistema in vsebine (komunalna podjetja in razvijalci)

### 1.2 Opis rešitve
Rešitev vključuje:

**Backend storitev:**
- Node.js z Express.js za REST API
- MongoDB z Mongoose za podatkovno bazo
- JWT za avtentikacijo

**Frontend aplikacija:**
- React za uporabniški vmesnik
- Leaflet za prikaz lokacij odpadkov
- Sistem točk in nagrad za motivacijo uporabnikov

**Podatkovni viri:**
- Scraper za pridobivanje podatkov iz Overpass Turbo API
- GeoJSON format za prostorske podatke

**Namizna aplikacija:**
- Razvita v Kotlin Compose
- Omogoča upravljanje z bazo (pridobivanje podatkov za interesne točke, vnašanje podatkov v bazo ter manipulacije nad njimi).

### 1.3 Funkcionalne zahteve

**Ključne funkcionalnosti:**
1. Interaktivni zemljevid lokacij za odlaganje odpadkov
2. Sistem za prijavo težav v okolju
3. Nagradni sistem s točkami
4. Administratorski pogled

**Sistemske zahteve:**
- MongoDB podatkovna baza
- Node.js okolje za backend
- React okolje za frontend

### 1.4 Slovar izrazov in kratic

| Pojem | Pomen |
|-------|-------|
| MERN stack | MongoDB, Express.js, React, Node.js |
| JWT | JSON Web Token - standard za avtentikacijo |
| GeoJSON | Format za prostorske podatke |
| Overpass API | API za pridobivanje prostorskih podatkov |

## 2. Celostni opis sistema

Sistem je sestavljen iz treh glavnih komponent:

1. **Frontend** (React):
   - Interaktivni zemljevid
   - Uporabniški profil s točkami
   - Obrazci za prijavo težav

2. **Backend** (Node.js + Express):
   - REST API za komunikacijo s frontendom
   - Avtentikacija uporabnikov
   - Obdelava podatkov

3. **Podatkovna baza** (MongoDB):
   - Shranjevanje lokacij odpadkov
   - Shranjevanje uporabniških podatkov
   - Shranjevanje prijavljenih težav

## 3. Ključne funkcionalnosti

| Funkcionalnost | Opis |
|---------------|------|
| Zemljevid | Prikaz vseh lokacij za odlaganje odpadkov |
| Prijava težav | Uporabniki lahko prijavijo probleme v okolju |
| Nagradni sistem | Zbiranje točk za aktivno sodelovanje |
| Administracija | Upravljanje vsebine in uporabnikov |

## 4. Zunanji vmesniki

| Vmesnik | Tip | Opis |
|---------|-----|------|
| REST API | HTTP/JSON | Komunikacija med frontendom in backendom |
| Leaflet | JS SDK | Interaktivni prikaz zemljevida |
| MongoDB | NoSQL DB | Podatkovna baza sistema |

## 5. Ne-funkcionalne zahteve

- Vse storitve so dockerizirane
- Sistem podpira razširljivost
- Modularna koda za nadaljnji razvoj
- Avtomatizirano testiranje s CI/CD

## 6. Predpostavke in odvisnosti

- Podatki o lokacijah pridobljeni iz Overpass API
- Sistem točk temelji na sezonskem modelu
- Administratorski dostop omejen na pooblaščene osebe