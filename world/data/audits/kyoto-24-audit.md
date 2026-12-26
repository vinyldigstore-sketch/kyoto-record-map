# KYOTO 24 STORES — MIGRATION AUDIT

Audit date: 2026-12-27  
Repository: vinyldigstore-sketch/kyoto-record-map  
Base data: `main/index.html` at `b86ea1d71859fde157bc654f44ad5f977897cbe7`  
Target: `feature/vinyl-dig-world-map`  
Status: **READ-ONLY AUDIT — NO LIVE DATA CHANGED**

## Executive result

- The current `shops` array contains **24 records**.
- The `googleMapVerifiedPins` set contains all 24 IDs, but this is a hard-coded inclusion list. It does not establish that each coordinate was independently checked against the correct storefront entrance.
- **0/24 are approved as globally verified** in this audit. This does not mean all are wrong; it means the required field-by-field evidence (identity, current address, exact pin, official link, stock type and genre evidence) has not yet been assembled for every record.
- Every record must remain out of a migrated public dataset until its checks are complete.
- Existing Kyoto map, main branch and published page were not modified.

## Material discrepancies found

| Store | Legacy map data | Evidence found | Audit decision |
|---|---|---|---|
| Vivrant Disc Store | 〒600-8031 下京区貞安前之町586 寺町綾小路ビル4F | Record Store Day Japan lists 〒601-8043 南区東九条西札辻町12-8. Other directory evidence supports the Teramachi Ayanokoji address. | **CONFLICT — do not choose either location without current owner/official Maps confirmation.** |
| ART ROCK NO.1 | 中京区一之船入町374 7F | Record Store Day Japan lists 〒604-8075 白壁町442 FSSビル4F. Another directory lists 一之船入町374 / アソルティ河原町二条ビル7F. | **CONFLICT — likely historical relocation or conflicting listings; verify current storefront.** |
| TOWER VINYL京都店 | 河原町OPA 5F | 2026 store announcement and current business listing identify 5F. Older general Tower Records Kyoto information refers to 9F. | **NAME/FLOOR DISTINCTION — retain TOWER VINYL 5F only; do not merge with the general Tower Records listing.** |
| JET SET KYOTO | ユニティー河原町ビル4F | Current RSD store listing says 4F; another older RSD article and a third-party directory mention 6F. | **FLOOR CONFLICT — 4F is the current leading source, but verify entrance/pin.** |
| JEUGIA [Basic.] | 四条烏丸ビルB1F, address string in legacy data differs | RSD listing gives 四条通東洞院長刀鉾町33, 京都フコク生命四条烏丸ビルB1F. | **ADDRESS NORMALIZATION REQUIRED** before migration. |
| バナナレコード京都店 | カメラのナニワ京都店5F | Third-party directory results also show 2F. | **FLOOR CONFLICT — verify current floor with official shop/facility source.** |
| SIRPASS KYOTO | Legacy record labels genres FASHION/CULTURE and uses a record-shop map marker | The supplied legacy fields do not establish that this is a record-selling venue. | **VENUE TYPE UNCONFIRMED — do not treat as a record store until confirmed.** |

## 24-record review register

All coordinates below are retained only as legacy values. None is certified as an exact storefront entrance by this audit.

| # | Legacy ID | Store | Review status | Required next check |
|---:|---|---|---|---|
| 1 | sirpass | SIRPASS KYOTO | needs_review | Confirm it sells records and is eligible for this map; verify address and pin. |
| 2 | tower-vinyl | TOWER VINYL京都店 | needs_review | Confirm 5F storefront pin and keep separate from general Tower Records Kyoto. |
| 3 | jet-set | JET SET KYOTO | needs_review | Resolve 4F/6F conflict; verify current official entrance. |
| 4 | vivrant | Vivrant Disc Store | needs_review | Resolve Teramachi vs Higashikujo address conflict with current official listing. |
| 5 | plastic-soul | Plastic Soul Records | needs_review | Official address is supported; independently verify exact building entrance/pin and current shop link. |
| 6 | toradra | トラドラレコード | needs_review | Recheck current address, floor, hours and exact pin. |
| 7 | art-rock | ART ROCK NO.1 | needs_review | Resolve Shirokabe-cho vs Ichinofunairi-cho address conflict and current floor. |
| 8 | banana | バナナレコード京都店 | needs_review | Resolve 2F/5F floor discrepancy and exact pin. |
| 9 | workshop | WORKSHOP records | needs_review | Cross-check official current address and entrance pin. |
| 10 | hachi | Hachi Record Shop and Bar | needs_review | Cross-check current hours and exact storefront pin. |
| 11 | meditations | Meditations | needs_review | Cross-check current opening days and exact storefront pin. |
| 12 | face-records | Face Records 京都店 | needs_review | Confirm current Takashimaya T8 4F storefront pin; preserve as distinct from other Takashimaya tenants. |
| 13 | jeugia | JEUGIA [Basic.] | needs_review | Normalize postal address and verify current record stock/storefront. |
| 14 | parallax | PARALLAX RECORDS | needs_review | Confirm current official address, floor and exact entrance pin. |
| 15 | 100000t | 100000tアローントコ | needs_review | Verify whether it remains at the legacy Morris Building 2F address and exact pin. |
| 16 | joes-garage | Joe’s Garage | needs_review | Confirm current operation, address and record-store eligibility. |
| 17 | happy-jack | HAPPY JACK | needs_review | Verify current operation, floor and exact pin. |
| 18 | super-milk | SUPER MILK | needs_review | Verify current operation, address and exact pin. |
| 19 | tt-record | T&T Record | needs_review | Verify current operation, address and exact pin. |
| 20 | davada | DAVADA COFFEE & RECORDS | needs_review | Confirm current record-selling operation and exact storefront pin. |
| 21 | hitozoku | ヒト族レコード | needs_review | Verify current operation, floor, address and exact pin. |
| 22 | prototype-records | PROTOTYPE RECORDS | needs_review | Address is present but coordinate is explicitly unverified in legacy source; verify entrance pin. |
| 23 | sixth-garden | Sixth Garden Records | needs_review | Verify current operation, room/floor and exact pin. |
| 24 | pocoapoco | pocoapoco | needs_review | Verify current operation, building/floor notation and exact pin. |

## Genre normalization rule

The future primary taxonomy is limited to the VINYL DIG official nine genres:

- HIP-HOP
- R&B
- SOUL
- FUNK
- JAZZ
- DISCO
- CITY POP
- NEO SOUL
- ROCK

Legacy labels outside that set (for example HOUSE, TECHNO, AMBIENT, REGGAE, LATIN, INDIE POP, J-POP) must be preserved as secondary tags pending editorial mapping. They must not be silently deleted or promoted to primary genres. Non-genre labels such as FASHION and CULTURE require a venue/record-shop eligibility decision rather than genre mapping.

## Evidence reviewed

- Official Plastic Soul Records site: https://www.plasticsoulrecord.com/about
- Record Store Day Japan Kyoto store directory: https://recordstoreday.jp/storeinfoarea/京都府/
- Record Store Day Japan JET SET listing: https://recordstoreday.jp/storeinfo/jet-set-kyoto/
- Record Store Day Japan Vivrant listing: https://recordstoreday.jp/storeinfo/vivrant-disc-store/
- 2026 TOWER VINYL Kyoto announcement: https://prtimes.jp/a/?c=25445&f=d25445-1400-92d58563d11d9f0f856f15ca10631c60.pdf

These sources support selected business identity/address/genre fields, but they do not certify the exact pin for every store. A third-party directory or a map search result alone is not sufficient to mark a record verified.

## Approval gate for migration

A record can move to `verified` only when all six conditions in `world/DATA_MODEL.md` are met, including a current official/authoritative source and a storefront-level map pin check. Until then, preserve the legacy record for audit purposes and keep it unpublished in the world dataset.

**No records have been migrated into `world/data/stores/kyoto.json` yet.** This report is an audit artifact only.


## Second-pass source reconciliation — 2026-12-27

This section supersedes the preliminary discrepancy notes above where newer/current sources resolve a conflict. It does not certify map coordinates.

### Resolved address/floor findings

| Store | Reconciled finding | Evidence | Remaining gate |
|---|---|---|---|
| **Vivrant Disc Store** | Current Google business listing matches the legacy address: 〒600-8031 京都市下京区貞安前之町586 寺町綾小路ビル4F. The official store site confirms the business is an operating used-record store and lists its music categories, but the site page reviewed does not independently print the street address. A conflicting Record Store Day Japan listing points to a different address and should be treated as stale or erroneous unless the shop confirms otherwise. | Current Google business listing; official shop site https://vivrantdiscstore.com/ ; conflicting RSD listing https://recordstoreday.jp/storeinfo/vivrant-disc-store/ | Address now has strong corroboration, but obtain owner/official confirmation and verify the exact 4F building entrance pin before marking verified. |
| **ART ROCK NO.1** | The current official website explicitly gives 〒604-0924 京都市中京区河原町通二条下る一之船入町374 アソルティ河原町二条ビル7F, 12:00–20:00, Wednesday closed. The RSD Shirokabe-cho/FSS Building 4F entry is inconsistent with the current official source and should not be used as the current address. | Official current site https://artrock-1.com/ ; older/conflicting RSD listing https://recordstoreday.jp/storeinfo/art-rock-no-1/ | Address and floor resolved to official 7F address. Exact map pin and entrance still require visual storefront/building check. |
| **TOWER VINYL京都店** | Current Kawaramachi OPA official shop page and floor guide both place the record specialty shop on 5F at 〒604-8505 京都市中京区河原町通四条上ル米屋町385. It is a separate business from TOWER RECORDS京都店 on 9F. | OPA shop page https://www.opa-club.com/Kawaramachi/shop/6979 ; OPA floor guide https://www.opa-club.com/kawaramachi/floorguide/66 | Name, building, floor and phone are corroborated. Verify the actual 5F shop pin rather than using the building centroid. |
| **JET SET KYOTO** | Current Google business listing and RSD Kyoto directory both identify 〒604-8006 京都市中京区河原町三条上ル下丸屋町410 ユニティー河原町ビル4F. The 4F address is the supported current entry; the 6F reference is not supported by the current sources reviewed. | RSD Kyoto directory https://recordstoreday.jp/storeinfoarea/京都府/ ; RSD shop profile https://recordstoreday.jp/storeinfo/jet-set-kyoto/ | Address/floor corroborated. Verify exact 4F entrance pin before marking verified. |

### Updated decisions

- Vivrant: address discrepancy reduced to one current leading address (Teramachi Ayanokoji Building 4F); keep `needs_review` pending owner/official confirmation and pin check.
- ART ROCK NO.1: current official address is Ichinofunairi-cho 374, Assolti Kawaramachi Nijo Building 7F; disregard the conflicting older RSD address for migration. Keep `needs_review` pending exact pin check.
- TOWER VINYL Kyoto: 5F confirmed; do not confuse with TOWER RECORDS Kyoto on 9F. Keep `needs_review` pending exact shop pin check.
- JET SET KYOTO: 4F confirmed by current listing and RSD directory; 6F is not supported by the current sources reviewed. Keep `needs_review` pending exact entrance pin check.

**Important:** This second-pass review improves address/floor confidence for these four records but does not upgrade any record to `verified`. Exact storefront coordinates, source capture and the remaining schema fields are still required. No store JSON was created, no map code was changed, and no public deployment was made.


## Third-pass legacy coordinate review — 2026-12-27

The four priority records were compared against the coordinate values currently hard-coded in main/index.html. This is a source-level comparison only; the live map was not changed.

| Store | Legacy coordinate (lat, lng) | Independent location evidence | Coordinate decision |
|---|---:|---|---|
| Vivrant Disc Store | 35.0018, 135.7662 | Current Google business listing identifies the Teramachi Ayanokoji Building 4F address, while the RSD listing still gives a different Minami-ku address. The search results reviewed did not expose a reliable independent coordinate for the storefront entrance. | **needs_review** — legacy point is plausible for the Teramachi address but not independently certified as the 4F storefront entrance. Owner/official confirmation still required. |
| ART ROCK NO.1 | 35.0129, 135.76878 | Current official address and current business listing identify Ichinofunairi-cho 374, Assolti Kawaramachi Nijo Building 7F. Mapcarta independently lists the same coordinate (35.0129, 135.76878) for ART ROCK NO.1. | **needs_review, high coordinate confidence** — independent map listing matches the legacy coordinate and current address. A visual check of the building entrance/7F shop is still required before verified. |
| TOWER VINYL京都店 | 35.0044758, 135.768937 | TOWER RECORDS official store page and Kawaramachi OPA floor guide confirm Kawaramachi OPA 5F; the current business listing confirms the same building/floor. The sources reviewed did not provide an independent storefront coordinate. | **needs_review** — address/floor are strong; legacy coordinate remains unverified against the 5F shop position and may represent the building rather than the shop entrance. |
| JET SET KYOTO | 35.0096, 135.7684 | Current business listing and RSD listing agree on Unity Kawaramachi Building 4F. The sources reviewed did not provide an independent storefront coordinate. | **needs_review** — address/floor are strong; legacy coordinate remains unverified against the building entrance/shop position. |

### Coordinate verification standard

- An address match or a business search result is not, by itself, proof that a latitude/longitude pair marks the storefront entrance.
- Building-centroid or street-level coordinates must not be described as exact shop pins.
- For ART ROCK, the independent coordinate match is useful corroboration but still does not replace a visual entrance check.
- For Vivrant, do not use the conflicting RSD address to relocate the pin; first obtain current owner/official confirmation.
- No coordinate values were changed in main/index.html or in the feature branch map implementation. No store record was promoted to verified.
