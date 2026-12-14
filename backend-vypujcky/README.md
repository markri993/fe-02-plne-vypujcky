# BFSY — Výpůjčky vybavení: lokální backend

Backend je připraven pro obě velikosti týmu. Vyžaduje **Node.js 20 nebo novější**; nepotřebuje databázi ani Docker; první spuštění vyžaduje instalaci balíčků z npm registru. Ve složce backendu spusťte:

```sh
npm run setup
npm start
```

API běží na `http://127.0.0.1:3101`. Swagger UI je na `/api-docs/` a OpenAPI na `/openapi.json`. Ve Swagger UI se přihlaste pomocí `/auth/login`, token z odpovědi vložte do Authorize bez prefixu `Bearer` a poté můžete volat chráněné operace. Frontend spouštějte ve druhém terminálu. Pokud port obsadila jiná aplikace, spusťte např. `PORT=3200 npm start` a nastavte stejnou URL ve frontendu. Backend ukončíte Ctrl+C. Všechna data i relace jsou pouze v paměti: **restart obnoví vzorová data a zruší přihlášení**. `npm test` spustí ověření backendu; to nenahrazuje vlastní frontendové testy studentů.

## Účty a přihlášení

| Jméno | Heslo | Role |
|---|---|---|
| `alice` | `demo-pass` | `editor` |
| `bob` | `demo-pass` | `editor` |
| `viewer` | `demo-pass` | `viewer` |
| `approver` | `demo-pass` | `approver` |
| `technician` | `demo-pass` | `technician` |

Pro toto téma použijte roli `editor` a `viewer`. Ostatní účty jsou přítomné, ale nemají zvláštní oprávnění. Hesla jsou pouze veřejná cvičná data. `POST /auth/login` přijímá JSON `{"username":"alice","password":"demo-pass"}`, vrací 200 `{"token":"...","expiresAt":"...","user":{"id":"alice","displayName":"alice","role":"editor"}}`. Všechny ostatní API operace kromě `GET /health`, `POST /auth/login` a veřejné dokumentace vyžadují hlavičku `Authorization: Bearer TOKEN`. `GET /auth/me` vrací objekt uživatele; `POST /auth/logout` s JSON tělem `{}` vrací 204 a token ihned zneplatní. Token je náhodná serverová relace v paměti, platí jednu hodinu; po restartu neplatí.

## API kontrakt

Všechna těla POST jsou JSON s hlavičkou `Content-Type: application/json`. Úspěšné odpovědi s tělem mají JSON; bez dalšího údaje je úspěch 200. Nepovolená pole, chybějící povinná pole a query parametry vrací 400. Text s minimální délkou 1 nesmí obsahovat pouze mezery. `GET /health` vrací `{"status":"ok"}` bez přihlášení.

| Metoda | Cesta | Chování |
|---|---|---|
| GET | `/items` | Katalog: `id`, `name`, `description`, `total`, `available` (počet volných kusů). |
| GET | `/loans` | Seznam vlastních výpůjček. |
| GET | `/loans/{id}` | Vlastní výpůjčka. |
| POST | `/loans` | Editor; `{"itemId":"i1"}`; 201, výpůjčka. Není-li volný kus, 409 `UNAVAILABLE`. |
| POST | `/loans/{id}/return` | Editor a vlastník; `{}`; vrací výpůjčku ve stavu `returned`; opakování 409 `ALREADY_RETURNED`. |

Výpůjčka má `id`, `itemId`, `ownerId`, `status` (`active`/`returned`), `createdAt`. `i1` má jeden volný kus; `i2` má tři kusy, jeden má vypůjčený viewer.

Soukromý cizí a neexistující záznam vrací stejnou chybu 404. Identitu, roli, vlastníka, ID a čas určuje server. Souběžné změny probíhají atomicky v jedné instanci serveru; přístup více procesů ke sdílenému úložišti není podporován.

## Chyby

Odpověď má tvar `{"errorCode":"..."}`. Typické kódy: 400 `INVALID_INPUT`, 401 `INVALID_CREDENTIALS` nebo `UNAUTHENTICATED`, 403 `FORBIDDEN`, 404 `NOT_FOUND`, 409 podle operace, 413 `BODY_TOO_LARGE`, 415 `UNSUPPORTED_MEDIA_TYPE`, 500 `INTERNAL_ERROR`. Po 401 chráněné operace vymažte přihlášení a soukromá data, po 403 ukažte nedostatečné oprávnění. Při 409 ukažte problém a obnovte data. Token držte v paměti; při logoutu zavolejte backend a vymažte token i data.

## Struktura backendu

- `server.js`: spuštění serveru.
- `src/composition.js`: sestavení a propojení závislostí.
- `src/api/router.js` a `src/api/routes.js`: Express aplikace, společné HTTP zpracování a registrace operací.
- `src/api/endpoints/`: samostatný endpoint pro každou operaci.
- `src/api/validation/`: samostatná vstupní schémata ověřovaná pomocí Ajv.
- `src/controller/`: samostatný controller pro každou operaci.
- `src/abl/`: samostatné aplikační operace, ověřování identity, oprávnění, vlastnictví a doménových pravidel.
- `src/dao/`: paměťové úložiště a relace; `data/fixtures.js` obsahuje počáteční data.
- `src/documentation/operations/`: dokumentace jednotlivých operací; `src/documentation/openapi.js` je skládá do OpenAPI.

Operace s dostupností a stavem probíhají synchronně v jednom procesu. Stav a relace jsou pro každou instanci oddělené. API a chybové kódy určuje výše uvedený kontrakt.
