# VINYL DIG WORLD — City & Store Data Model

Status: design specification only. No real store records are included in this file.

## 1. Principles

- Keep the existing Kyoto Record Map data and behavior unchanged.
- Separate the global landing page, city metadata, and individual store records.
- A city may be listed before its store data is ready; do not imply that an unverified city map is live.
- Never publish a store location, category, opening status, or URL from an unverified guess.
- Preserve the VINYL DIG official nine-genre taxonomy as the primary editorial classification. Additional local styles may be retained as secondary tags.

## 2. City record

Each city record should contain:

| Field | Type | Required | Notes |
|---|---|---:|---|
| `city_id` | string | yes | Stable lowercase slug, e.g. `kyoto`. |
| `city_name` | string | yes | Display name in English. |
| `country_code` | string | yes | ISO 3166-1 alpha-2. |
| `country_name` | string | yes | Display name. |
| `status` | enum | yes | `live`, `coming_soon`, or `under_review`. |
| `timezone` | string | yes | IANA timezone identifier. |
| `center` | object | when live | `lat`, `lng`, and intended map zoom. |
| `language_codes` | string[] | no | ISO 639-1 codes. |
| `intro` | string | no | Short editorial introduction. |
| `source_refs` | object[] | yes | Evidence used to validate city-level information. |
| `verified_at` | date | yes | Last review date (ISO 8601). |

## 3. Store record

| Field | Type | Required | Notes |
|---|---|---:|---|
| `store_id` | string | yes | Stable ID; do not derive from a changeable display name alone. |
| `city_id` | string | yes | Must match a known city. |
| `name` | string | yes | Official storefront name. |
| `address` | string | yes | Full postal address, including country. |
| `location` | object | yes | `lat`, `lng`, coordinate source, and precision status. |
| `area` | string | no | Neighborhood or district. |
| `store_type` | enum[] | yes | `independent`, `chain`, `market`, `online_with_physical_store`, `event_pop_up`. |
| `stock_type` | enum[] | yes | `new`, `used`, `both`, `specialist`. |
| `primary_genres` | enum[] | yes | One or more of the official nine genres below. |
| `secondary_tags` | string[] | no | Additional styles; never silently discard them. |
| `description` | string | no | Concise, factual editorial description. |
| `website_url` | URL | no | Official site only. |
| `instagram_url` | URL | no | Official account only. |
| `google_maps_url` | URL | yes | Direct place/map destination, verified against the exact storefront. |
| `photo_refs` | object[] | no | Image source, rights/permission note, and alt text. |
| `source_refs` | object[] | yes | Evidence for identity, address, coordinates, and classification. |
| `verification_status` | enum | yes | `verified`, `needs_review`, or `rejected`. |
| `verified_at` | date | yes | Last verification date (ISO 8601). |

## 4. Official primary genres

Use exactly these values for `primary_genres`:

- `HIP-HOP`
- `R&B`
- `SOUL`
- `FUNK`
- `JAZZ`
- `DISCO`
- `CITY POP`
- `NEO SOUL`
- `ROCK`

Styles such as HOUSE, TECHNO, AMBIENT, REGGAE, LATIN, and INDIE POP may remain as `secondary_tags` until an explicit taxonomy decision is made. Do not force a store into a genre without evidence.

## 5. Verification rules

A store is `verified` only after all of the following are checked:

1. The business exists and is a record shop or a clearly described record-selling venue.
2. The official name matches the storefront or an authoritative business source.
3. The street address resolves to the correct building and entrance.
4. The map pin is checked against the storefront, not merely the shopping complex or neighborhood.
5. The official website/social link, when supplied, belongs to that store.
6. Genre and stock classifications are supported by the store's own description or credible evidence.

If evidence conflicts, set `needs_review` and keep the record out of public-facing map results until resolved. Record the source and review date for every material correction.

## 6. Source reference shape

Each `source_refs` item should contain:

- `source_type`: `official_website`, `official_social`, `maps_listing`, `business_registry`, or `editorial_reference`
- `url`: exact source URL
- `checked_at`: ISO 8601 date
- `supports`: list of fields supported by this source
- `note`: brief note on what was verified

## 7. Suggested file organization

```text
world/
  index.html
  DATA_MODEL.md
  data/
    cities.json
    stores/
      kyoto.json
      tokyo.json
      paris.json
      new-york.json
      london.json
```

This is a proposed future structure, not a claim that these data files or city maps already exist. Populate each city's store file only after verification. The Kyoto file should be created by a controlled migration from the existing map after a field-by-field audit; do not copy the existing 24 records blindly.

## 8. Rollout order

1. Protect and audit the current Kyoto store records.
2. Normalize the Kyoto records into this schema without changing the live Kyoto map.
3. Build the Tokyo dataset from verified storefronts.
4. Add Paris, New York, and London only after their records pass the same checks.
5. Connect each city map to the shared city/store model after a separate review.

No real-world shop data is approved or published by this specification.
