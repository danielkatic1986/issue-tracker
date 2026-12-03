# BugTracker – specifikacija REST API-ja

Bazni URL: `http://localhost:3000/api`

- Svi zahtjevi i odgovori koriste JSON (`Content-Type: application/json`).
- Datumi se šalju kao tekst u ISO formatu, npr.
  `"2026-12-03T10:00:00.000Z"`.
- Rute s pristupom **prijavljeni** ili **administrator** traže zaglavlje
  `Authorization: Bearer <token>`.
- Greške uvijek vraćaju oblik `{ "greska": "opis greške" }`.
- U poljima `PATCH` zahtjeva šalju se samo vrijednosti koje se mijenjaju.

## Sadržaj

- [Autentifikacija](#autentifikacija)
- [Korisnici](#korisnici)
- [Projekti](#projekti)
- [Problemi](#problemi)
- [Komentari](#komentari)

## Autentifikacija

### POST /api/auth/inicijalizacija

Stvara prvog administratora. Poziva je frontend stranica
`/inicijaliziraj-app` nakon prvog pokretanja aplikacije.

Radi samo dok u bazi nema nijednog korisnika. Čim postoji ijedan korisnik,
ruta ništa ne mijenja i vraća `409`. Uloga se ne šalje, server uvijek
postavlja `["administrator"]`.

**Pristup:** svi

**Tijelo zahtjeva:**

```json
{
  "ime": "Daniel",
  "prezime": "Katić",
  "email": "admin@primjer.hr",
  "lozinka": "tajna123"
}
```

**Odgovor `201 Created`:**

```json
{
  "token": "eyJhbGciOi...",
  "korisnik": {
    "id": "665f...",
    "ime": "Daniel",
    "prezime": "Katić",
    "email": "admin@primjer.hr",
    "uloge": ["administrator"],
    "aktivan": true,
    "datumStvaranja": "2026-12-03T10:00:00.000Z"
  }
}
```

**Greške:**

- `400` nedostaje obavezno polje
- `409` sustav je već inicijaliziran

### POST /api/auth/prijava

Prijavljuje korisnika i vraća JWT token.

**Pristup:** svi

**Tijelo zahtjeva:**

```json
{ "email": "ana@primjer.hr", "lozinka": "tajna123" }
```

**Odgovor `200 OK`:**

```json
{
  "token": "eyJhbGciOi...",
  "korisnik": {
    "id": "665f...",
    "ime": "Ana",
    "prezime": "Anić",
    "email": "ana@primjer.hr",
    "uloge": ["developer"],
    "aktivan": true
  }
}
```

**Greške:**

- `400` nedostaje email ili lozinka
- `401` pogrešan email ili lozinka
- `403` korisnik je deaktiviran

### GET /api/auth/ja

Vraća podatke prijavljenog korisnika.

**Pristup:** prijavljeni

**Odgovor `200 OK`:**

```json
{
  "id": "665f...",
  "ime": "Ana",
  "prezime": "Anić",
  "email": "ana@primjer.hr",
  "uloge": ["developer"],
  "aktivan": true
}
```

**Greške:**

- `401` token nedostaje ili je istekao

## Korisnici

Moguće uloge: `administrator`, `developer`, `tester`.
Lozinka se nikad ne vraća u odgovoru.

### POST /api/korisnici

Administrator stvara novog korisnika.

**Pristup:** administrator

**Tijelo zahtjeva:**

```json
{
  "ime": "Ana",
  "prezime": "Anić",
  "email": "ana@primjer.hr",
  "lozinka": "tajna123",
  "uloge": ["developer"]
}
```

**Odgovor `201 Created`:**

```json
{
  "id": "665f...",
  "ime": "Ana",
  "prezime": "Anić",
  "email": "ana@primjer.hr",
  "uloge": ["developer"],
  "aktivan": true,
  "datumStvaranja": "2026-12-03T10:00:00.000Z"
}
```

**Greške:**

- `400` nedostaje obavezno polje ili uloga ne postoji
- `401` korisnik nije prijavljen
- `403` korisnik nije administrator
- `409` email je već zauzet

### GET /api/korisnici

Vraća sve korisnike. Opcionalni filter po ulozi: `?uloga=developer`.

**Pristup:** administrator

**Odgovor `200 OK`:** niz korisnika

```json
[
  {
    "id": "665f...",
    "ime": "Ana",
    "prezime": "Anić",
    "email": "ana@primjer.hr",
    "uloge": ["developer"],
    "aktivan": true,
    "datumStvaranja": "2026-12-03T10:00:00.000Z"
  }
]
```

**Greške:**

- `401` korisnik nije prijavljen
- `403` korisnik nije administrator

### GET /api/korisnici/:id

Vraća jednog korisnika.

**Pristup:** prijavljeni

**Odgovor `200 OK`:** jedan korisnik, isti oblik kao kod
`POST /api/korisnici`.

**Greške:**

- `401` korisnik nije prijavljen
- `404` korisnik ne postoji

### PATCH /api/korisnici/:id

Mijenja uloge ili status korisnika (aktivan / deaktiviran).

**Pristup:** administrator

**Tijelo zahtjeva:**

```json
{ "uloge": ["developer", "tester"], "aktivan": false }
```

**Odgovor `200 OK`:** ažurirani korisnik, isti oblik kao kod
`POST /api/korisnici`.

**Greške:**

- `400` uloga ne postoji
- `401` korisnik nije prijavljen
- `403` korisnik nije administrator
- `404` korisnik ne postoji

## Projekti

### GET /api/projekti

Vraća sve projekte.

**Pristup:** prijavljeni

**Odgovor `200 OK`:** niz s projektima

```json
[
  {
    "id": "664a...",
    "naziv": "Web trgovina",
    "opis": "Izrada web trgovine za klijenta",
    "status": "aktivan",
    "datumKreiranja": "2026-12-03T10:00:00.000Z",
    "datumZavrsetka": "2027-02-15T00:00:00.000Z"
  }
]
```

**Greške:**

- `401` korisnik nije prijavljen

### GET /api/projekti/:projektId

Vraća jedan projekt.

**Pristup:** prijavljeni

**Odgovor `200 OK`:** jedan projekt

```json
{
  "id": "664a...",
  "naziv": "Web trgovina",
  "opis": "Izrada web trgovine za klijenta",
  "status": "aktivan",
  "datumKreiranja": "2026-12-03T10:00:00.000Z",
  "datumZavrsetka": "2027-02-15T00:00:00.000Z"
}
```

**Greške:**

- `401` korisnik nije prijavljen
- `404` projekt ne postoji

### POST /api/projekti

Stvara novi projekt. `status` nije obavezan, zadana vrijednost je `aktivan`.
`datumKreiranja` postavlja server.

Mogući statusi: `aktivan`, `završen`, `pauziran`, `otkazan`.

**Pristup:** administrator

**Tijelo zahtjeva:**

```json
{
  "naziv": "Web trgovina",
  "opis": "Izrada web trgovine za klijenta",
  "datumZavrsetka": "2027-02-15T00:00:00.000Z"
}
```

**Odgovor `201 Created`:** novi projekt, isti oblik kao kod
`GET /api/projekti/:projektId`.

**Greške:**

- `400` nedostaje naziv ili status ne postoji
- `401` korisnik nije prijavljen
- `403` korisnik nije administrator

### PATCH /api/projekti/:projektId

Mijenja podatke projekta. Šalju se samo polja koja se mijenjaju.

**Pristup:** administrator

**Tijelo zahtjeva:**

```json
{ "status": "završen" }
```

**Odgovor `200 OK`:** ažurirani projekt, isti oblik kao kod
`GET /api/projekti/:projektId`.

**Greške:**

- `400` status ne postoji
- `401` korisnik nije prijavljen
- `403` korisnik nije administrator
- `404` projekt ne postoji

### DELETE /api/projekti/:projektId

Briše projekt zajedno sa svim njegovim problemima i komentarima.

**Pristup:** administrator

**Odgovor `204 No Content`:** bez tijela

**Greške:**

- `401` korisnik nije prijavljen
- `403` korisnik nije administrator
- `404` projekt ne postoji

## Problemi

Problemi uvijek pripadaju jednom projektu, zato su rute ugniježđene pod
`/api/projekti/:projektId`.

- Mogući statusi: `otvoren`, `u tijeku`, `riješen`, `zatvoren`, `odbijen`.
- Mogući prioriteti: `nizak`, `srednji`, `visok`, `kritičan`.
- `testerId` je korisnik koji je prijavio problem, `developerId` korisnik
  kojem je dodijeljen, a `administratorId` korisnik koji ga je dodijelio.

### GET /api/projekti/:projektId/problemi

Vraća sve probleme projekta. Opcionalni filteri, mogu se kombinirati:
`?status=otvoren`, `?prioritet=visok`, `?developerId=663c...`,
`?testerId=663b...`.

**Pristup:** prijavljeni

**Odgovor `200 OK`:** niz problema

```json
[
  {
    "id": "665f...",
    "naslov": "Gumb za spremanje ne radi",
    "opis": "Klikom na gumb Spremi ništa se ne događa.",
    "status": "u tijeku",
    "prioritet": "visok",
    "projektId": "664a...",
    "testerId": "663b...",
    "developerId": "663c...",
    "administratorId": "663a...",
    "datumPrijave": "2026-12-03T10:00:00.000Z",
    "datumZavrsetka": null,
    "zadnjaPromjena": "2026-12-04T09:30:00.000Z"
  }
]
```

**Greške:**

- `400` nepostojeći status ili prioritet u filteru
- `401` korisnik nije prijavljen
- `404` projekt ne postoji

### GET /api/projekti/:projektId/problemi/:problemId

Vraća jedan problem.

**Pristup:** prijavljeni

**Odgovor `200 OK`:** jedan problem, isti oblik kao u popisu.

**Greške:**

- `401` korisnik nije prijavljen
- `404` projekt ili problem ne postoji

### POST /api/projekti/:projektId/problemi

Prijavljuje novi problem u projektu. Server postavlja `status` na
`otvoren`, `testerId` na prijavljenog korisnika i `datumPrijave` na
trenutno vrijeme. `prioritet` nije obavezan, zadana vrijednost je `srednji`.

**Pristup:** tester, administrator

**Tijelo zahtjeva:**

```json
{
  "naslov": "Gumb za spremanje ne radi",
  "opis": "Klikom na gumb Spremi ništa se ne događa.",
  "prioritet": "visok"
}
```

**Odgovor `201 Created`:** novi problem, isti oblik kao u popisu
(`developerId` i `administratorId` su `null`).

**Greške:**

- `400` nedostaje naslov ili prioritet ne postoji
- `401` korisnik nije prijavljen
- `403` korisnik nije tester ni administrator
- `404` projekt ne postoji

### PATCH /api/projekti/:projektId/problemi/:problemId

Mijenja problem. Šalju se samo polja koja se mijenjaju, a server
automatski ažurira `zadnjaPromjena`. Tko smije mijenjati što:

- **administrator:** sva polja
- **tester koji je prijavio problem:** `naslov`, `opis`, `prioritet`
- **developer kojem je problem dodijeljen:** `status`

**Pristup:** prijavljeni (uz gornja pravila)

**Tijelo zahtjeva:**

```json
{ "status": "riješen" }
```

**Odgovor `200 OK`:** ažurirani problem, isti oblik kao u popisu.

**Greške:**

- `400` nepostojeći status ili prioritet
- `401` korisnik nije prijavljen
- `403` korisnik ne smije mijenjati ovaj problem ili ovo polje
- `404` projekt ili problem ne postoji

### PATCH /api/projekti/:projektId/problemi/:problemId/dodjela

Dodjeljuje problem developeru. Server postavlja `administratorId` na
prijavljenog administratora i `status` na `u tijeku`.

**Pristup:** administrator

**Tijelo zahtjeva:**

```json
{ "developerId": "663c..." }
```

**Odgovor `200 OK`:** ažurirani problem, isti oblik kao u popisu.

**Greške:**

- `400` nedostaje `developerId` ili korisnik nema ulogu `developer`
- `401` korisnik nije prijavljen
- `403` korisnik nije administrator
- `404` projekt, problem ili developer ne postoji

### DELETE /api/projekti/:projektId/problemi/:problemId

Briše problem zajedno sa svim njegovim komentarima.

**Pristup:** administrator

**Odgovor `204 No Content`:** bez tijela

**Greške:**

- `401` korisnik nije prijavljen
- `403` korisnik nije administrator
- `404` projekt ili problem ne postoji

## Komentari

Komentari pripadaju jednom problemu. Zbog kraćeg zapisa u nastavku
`.../problemi/:problemId` znači
`/api/projekti/:projektId/problemi/:problemId`.

Privitci uz komentare bit će dodani u specifikaciju zajedno s funkcionalnošću
za upload datoteka.

### GET .../problemi/:problemId/komentari

Vraća sve komentare problema, od najstarijeg prema najnovijem.

**Pristup:** prijavljeni

**Odgovor `200 OK`:** niz komentara

```json
[
  {
    "id": "666d...",
    "tekst": "Problem se javlja samo u Firefoxu.",
    "problemId": "665f...",
    "autorId": "663b...",
    "datumKreiranja": "2026-12-03T11:00:00.000Z"
  }
]
```

**Greške:**

- `401` korisnik nije prijavljen
- `404` projekt ili problem ne postoji

### POST .../problemi/:problemId/komentari

Dodaje komentar na problem. Server postavlja `autorId` na prijavljenog
korisnika i `datumKreiranja` na trenutno vrijeme.

**Pristup:** prijavljeni

**Tijelo zahtjeva:**

```json
{ "tekst": "Problem se javlja samo u Firefoxu." }
```

**Odgovor `201 Created`:** novi komentar, isti oblik kao u popisu.

**Greške:**

- `400` tekst je prazan
- `401` korisnik nije prijavljen
- `404` projekt ili problem ne postoji

### PATCH .../problemi/:problemId/komentari/:komentarId

Mijenja tekst komentara.

**Pristup:** autor komentara

**Tijelo zahtjeva:**

```json
{ "tekst": "Problem se javlja u Firefoxu i Safariju." }
```

**Odgovor `200 OK`:** ažurirani komentar, isti oblik kao u popisu.

**Greške:**

- `400` tekst je prazan
- `401` korisnik nije prijavljen
- `403` korisnik nije autor komentara
- `404` projekt, problem ili komentar ne postoji

### DELETE .../problemi/:problemId/komentari/:komentarId

Briše komentar.

**Pristup:** autor komentara, administrator

**Odgovor `204 No Content`:** bez tijela

**Greške:**

- `401` korisnik nije prijavljen
- `403` korisnik nije autor komentara ni administrator
- `404` projekt, problem ili komentar ne postoji
