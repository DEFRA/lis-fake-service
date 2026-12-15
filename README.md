# lis-fake-service

Fakes upstream data dependencies for LIS local development and CDP's deployed "dev" pre-production environment.

Currently fakes:

- **CTS Web Services** — `POST /cts_ws/DefraDataTransferPublicNWSE.asmx`. See [`src/server/cts-ws/README.md`](src/server/cts-ws/README.md) for the SOAP `TransferDataHex` protocol details.
- **cads-data-service** — bovine animal endpoints under `/cads`. Mapped from the shared canonical animal set (`data/fixtures/animals/*.json`) that the CTS fake also uses, with the extra detail CADS holds. Require a valid `Authorization: Basic base64(clientId:secret)` header, matching the real service's ApiKeyOrCognito Basic-scheme auth policy (`CADS_CLIENT_ID`/`CADS_CLIENT_SECRET`, defaults `local-dev-cads-client`/`local-dev-cads-secret`).
  - `GET /cads/api/v1/bovine/animals/{identifier}` — animal details (LANI-932), in cads-data-service's `AnimalDetailsDto` shape. The identifier is trimmed, then rejected with 400 if it is over 20 characters or not letters, digits and spaces. Error bodies mirror the real service: an empty 401, ASP.NET's bare ProblemDetails for 404, and its `Validation errors` body (errors keyed by an empty property name) for an invalid identifier. Two fixtures carry a `SurrogateDam` parentage entry, which the real service does not return yet.
  - `GET /cads/api/v1/bovine/animals?CPH={cph}` — animals on a holding (LANI-803), in cads-data-service's `AnimalCollectionDto` shape (matching the real, not-yet-merged `feature/lani-803` branch). Supports `holdingAssociation` (`MovedOnHolding` default, or `RegisteredOnHolding`), `status`/`breedCode` filters (repeatable) and a single `sex` filter, `dateOnCPHFrom`, free-text search (`q`), sorting (`orderBy`/`direction`, case-insensitive against `Identifier`/`BirthDate`/`DateOnCPH`/`Sex`/`BreedCode`, always tie-broken by ear tag ascending) and paging (`page`/`pageSize`, defaulting to 1/25).
- **keeper-data-api** (krds, not yet built) — holding detail under `/krds`, standing in for the proposed keeper-data-api V2 contract. Requires a valid `Authorization: Basic base64(clientId:secret)` header, standing in for the real service's Bearer-or-Basic auth policy (`KRDS_CLIENT_ID`/`KRDS_CLIENT_SECRET`, defaults `local-dev-krds-client`/`local-dev-krds-secret`).
  - `GET /krds/api/v2/holdings/{county}/{parish}/{holding}` — holding detail by CPH, read from `data/fixtures/locations/`. `location.correspondenceAddress` (keeper-data-api 0.1042.0) comes from the fixture when it has one; otherwise every field is null, which is what the real service returns for every holding until it sources the address. Returns 400 with field-level errors when a segment fails its format (`county` 2 digits, `parish` 3 digits, `holding` 4 digits), 404 when the CPH isn't in the fixture.
  - `GET /krds/api/v2/holdings?search=&page=&pageSize=&sort=&order=` — holdings search (LREG-592), mirroring keeper-data-api's FTS5 index on its dev branch. Each holding carries `location.correspondenceAddress` as above. Indexes CPH, holding name, business name, the holding address's lines, town, locality and postcode, and herd marks only (not the correspondence address, party names, emails or phones). A full CPH matches exactly in any of `47/215/0169`, `472150169` or `47 215 0169`; `215/0169` or `0169` match the parish/holding; `UK 123456`, `UK123456`, `uk123456` and `123456` match a herd mark; postcodes match with or without the space and by inward code; anything else is a case-insensitive phrase whose last word is a prefix and whose literal text (punctuation included, no diacritic folding) must appear in one field. Paged (`pageSize` 1–100, default 10), ordered by `cph`, `name`, `holdingType`, `startDate` or `endDate`, `asc` or `desc`; 400 with field-level errors for bad parameters.
- **LUIS** (Livestock Unique Identification Service, ear tag orders) — under `/luis`, version segment `{v}` is any string (callers use `1.0`); paths are case-sensitive.
  - `POST /luis/Api/{v}/RequestToken` — no auth. JSON body `{ "UserId", "Password", "CallerId" }`; with the configured credentials (`LUIS_USER_ID`/`LUIS_PASSWORD`) and a non-empty `CallerId` it returns the bare HS256 JWT as `text/plain`, valid for 30 minutes (claims `UserId`, `Role` `HSA`, `CallerId`, `exp`, `iss`/`aud` `Luis`, signed with `LUIS_TOKEN_SECRET`). Wrong or missing credentials return an empty 401; the real failure shape is unconfirmed. `LUIS_USER_ID`, `LUIS_PASSWORD` and `LUIS_TOKEN_SECRET` have no defaults: until all three are set the service logs a warning at startup and every token request and Export call returns 401.
  - `GET /luis/Hsa/{v}/Export` — requires `Authorization: Bearer <jwt>` from the token endpoint (empty 401 otherwise). Returns `{ "Tags", "Records", "Further": false }`. Tags are generated from the clock, with no state, so restarts and instances agree. Herds are the active locations with a current cattle herd mark, ordered by CPH. Each UTC day every herd has 100 candidate animal numbers, `(dayIndex * 100 + slot) % 100000` for slot 0 to 99 (`dayIndex` = whole UTC days since 2026-01-01; `00000` is never a candidate), and is issued the first `LUIS_TAGS_PER_DAY` (1-99, default 1) of them that no existing animal (`data/fixtures/animals/`, `FAKE_ANIMALS`) with that herd mark already uses, matched on herd mark and animal number, ignoring the check digit. That is one order per herd per day (`Entity_Id` = `5000000 + dayIndex * 1000 + herd position`), two records per animal (`For_Tag` 1 and 2, sharing a `Printed_Tag`). The export covers the last `LUIS_EXPORT_DAYS` days (1-90, default 30), oldest first, rebuilt on every call: about 840 records (1.1 MB) by default with the bundled 14 herds, growing with herds x days x tags per day, so lower the days when raising the tags per day. The animal number has 5 digits, so it wraps every 1000 days and tags repeat after about 2.7 years. `Printed_Tag` is `UK` + 6-digit herd mark + check digit + 5-digit animal number, with check digit `(Number(herdMark + animalNo) % 7) + 1` (herd `240001`, animal `04599` gives `UK240001304599`). `KeeperDetails` comes from the holding's keeper and address. Real behaviour across calls, `Records`, `Further` and the failure shape are unconfirmed.

`data/fixtures/locations/` (one file per CPH, `{county}_{parish}_{holding}.json`) is the shared canonical holding data - a superset of what each fake needs, the same pattern as `data/fixtures/animals/`: cts-ws reads movement-suitability status / inactive date range / sub-location detail, cads uses CPH recognition, and krds reads the full holding detail and derives a keeper's name and CPH/role assignments from each holding's `associations`.

### Fairfield Farmer's test holdings and cattle

Fairfield Farmer (`CUST0002`) keeps six ordinary holdings (`22/002/0002` to `22/007/0007`) and these seven, which show how pages handle missing or odd data:

| Holding       | What it is for                                                                             |
| ------------- | ------------------------------------------------------------------------------------------ |
| `22/050/0050` | Edgecase Farm: normal details with a correspondence address, and the twelve cattle below   |
| `22/051/0051` | As few details as the format allows: only a CPH and a keeper, with no herd mark or species |
| `22/052/0052` | Hilltop Farm: the same name as `22/004/0004`, at a different address                       |
| `22/053/0053` | A very long name (98 characters)                                                           |
| `22/054/0054` | Owner Only Farm: Fairfield is the owner but not the keeper                                 |
| `22/055/0055` | Closed Farm: cancelled, with an end date                                                   |
| `22/056/0056` | Dormant Farm: inactive                                                                     |

The cattle on `22/050/0050` are normal apart from one detail each:

| Ear tag          | What is unusual                                    |
| ---------------- | -------------------------------------------------- |
| `UK600000000001` | No breed                                           |
| `UK600000000002` | Sex is Unknown                                     |
| `UK600000000003` | No registration date                               |
| `UK600000000004` | No date on holding                                 |
| `UK600000000005` | Breed code `ZZZ`, which does not exist             |
| `UK600000000006` | Ten calving dates                                  |
| `UK600000000007` | Genetic dam, surrogate dam and sire                |
| `UK600000000008` | Very old: born in 1990                             |
| `UK600000000009` | Born on 29 February                                |
| `UK600000000010` | No dam or sire                                     |
| `UK600000000011` | Restricted, with the ear status "Passport Problem" |
| `UK600000000012` | Registered before its date of birth                |

The fake CTS accepts births only for the ear tags listed for the holding in `data/fixtures/cts-unused-ear-tags.json`. Other tags are left out on purpose, so that births CTS rejects (`CTWS111`) can still be tested.

### Fixtures from env vars

On top of the baked-in files, each fixture set can be upserted from an optional env var holding a JSON array, either raw or base64-encoded for us. This lets a deployed fake gain or override records without a rebuild:

| Env var          | Upserts over               | Keyed by         |
| ---------------- | -------------------------- | ---------------- |
| `FAKE_ANIMALS`   | `data/fixtures/animals/`   | `earTag`         |
| `FAKE_LOCATIONS` | `data/fixtures/locations/` | `identifier`     |
| `FAKE_PEOPLE`    | `data/fixtures/people/`    | `customerNumber` |

- When an env record's key matches a file record, it **replaces the whole record**. Fields are not merged. A new key adds a record. There is no way to delete a record.
- People are loaded before locations, so env locations can reference people from the files or from `FAKE_PEOPLE`.
- At startup the service logs how many records each var upserted and its size. A var that isn't a JSON array, or a record without its key, fails startup with an error naming the var.

```bash
FAKE_ANIMALS="$(jq -c -s . my-animals/*.json | base64)" npm run dev
```

**Size limits:** a minified animal is about 300 B and a location about 600 B. Linux caps a single env var at 128 KiB. On CDP/ECS, the whole task definition, including all env vars, must fit in about 64 KiB, so in practice you have room for about a hundred extra records in total. Bulk test data belongs in `data/fixtures/`.

OIDC identity provider fakes (DEFRA CI, Entra ID) live in the separate [`lis-fake-idp`](https://github.com/DEFRA/lis-fake-idp) repo, so OIDC auth flows work against a proper CDP frontend-tier service.

**Stack:** Hapi · hapi-pino · Nunjucks (XML response templating for cts-ws)

---

## Running locally

```bash
npm install
npm run dev
```

App available at `http://localhost:3000`.

```bash
npm test           # vitest with coverage
npm run lint       # eslint
```

---

## Project structure

```
src/
├── config/
│   └── config.js               # Convict config — all env vars defined here
├── server/
│   ├── server.js               # Hapi server bootstrap and plugin registration
│   ├── router.js               # Top-level router plugin — registers feature plugins
│   ├── common/
│   │   ├── constants/status-codes.js
│   │   ├── data/animals.js         # Canonical animal test data loader (data/fixtures/animals/*.json), shared by cts-ws and cads
│   │   ├── data/breeds.js          # GOV.UK cattle breed codes + names (from @defra/lis-species-cattle), shared by cts-ws and cads
│   │   ├── data/fixtures.js        # Reads data/fixtures/<folder>/*.json and upserts FAKE_* env var records over them
│   │   ├── data/locations.js       # Holding registry — id, status, sub-locations (data/fixtures/locations.json), shared by cts-ws, cads and krds
│   │   └── helpers/
│   │       ├── errors.js           # onPreResponse catchAll error handler (JSON error responses)
│   │       └── logging/            # pino + ECS format
│   ├── health/                 # GET /health
│   ├── cts-ws/                 # Fakes the CTS SOAP TransferDataHex endpoint — see its own README
│   ├── cads/                   # Fakes the cads-data-service bovine animal endpoints (/cads)
│   └── luis/                   # Fakes the LUIS ear tag order API (/luis): token request, bearer-auth Export, clock-generated tags
```
