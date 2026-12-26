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
