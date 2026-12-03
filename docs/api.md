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
- [Problemi](#problemi)

## Autentifikacija

### GET /api/auth/inicijalizacija

Provjerava postoji li ijedan korisnik u sustavu. Ako ne postoji, frontend
prikazuje formu za stvaranje prvog administratora.

**Pristup:** svi

**Odgovor `200 OK`:**

```json
{ "potrebna": true }
```

### POST /api/auth/inicijalizacija

Stvara prvog administratora. Radi samo dok u bazi nema nijednog korisnika.
Uloga se ne šalje, server uvijek postavlja `["administrator"]`.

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

## Problemi

> Sekcija je u izradi.

### POST /api/projekti/:projektId/problemi

Kreira novi problem u projektu.

**Pristup:** tester, administrator

**Tijelo zahtjeva:**

```json
{
  "naslov": "Gumb za spremanje ne radi",
  "opis": "...",
  "prioritet": "visok"
}
```

**Odgovor `201 Created`:**

```json
{
  "id": "665f...",
  "naslov": "Gumb za spremanje ne radi",
  "opis": "...",
  "status": "otvoren",
  "prioritet": "visok",
  "projektId": "664a...",
  "testerId": "663b...",
  "developerId": null,
  "datumPrijave": "2026-11-28T10:00:00.000Z"
}
```

**Greške:**

- `400` nedostaje naslov
- `401` korisnik nije prijavljen
- `404` projekt ne postoji
