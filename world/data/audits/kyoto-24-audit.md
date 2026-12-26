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


## Fourth-pass review — remaining 20 Kyoto records — 2026-12-27

This pass checks current business identity, address/floor, record-selling eligibility and whether the legacy map coordinate can be certified. The coordinate values are transcribed from main/index.html for audit comparison only. A directory/business listing or street address does not certify a storefront entrance coordinate. Unless explicitly stated otherwise, every record remains `needs_review` and no pin was changed.

| ID / Store | Legacy coordinate (lat, lng) | Current source reconciliation | Decision / outstanding check |
|---|---:|---|---|
| plastic-soul — Plastic Soul Records | 35.0618, 135.7506 | Official site confirms used-record shop, 〒603-8401 京都市北区大宮上ノ岸町64-2, 11:30–19:00, Tuesday closed. | Address/eligibility confirmed; exact entrance pin still unverified. |
| toradra — トラドラレコード | 35.0075827667, 135.7655211766 | Current business listing and RSD directory identify 松ケ枝町456-6 YOGIビル3F; RSD gives 12:00–20:00, Wednesday closed. Business listing omits the suffix/building floor in its address field but describes 3F. | Address/floor supported; exact entrance pin and official source confirmation still required. |
| banana — バナナレコード京都店 | 35.0039327, 135.7662312 | Banana official detail page and Camera no Naniwa official page both identify 奈良物町372 カメラのナニワ京都店5F. A separate Banana store-list page still shows 2F, conflicting with the detailed shop page and host-facility page. | Use 5F as the current leading floor; document stale/conflicting 2F entry. Exact 5F storefront pin still unverified. |
| workshop — WORKSHOP records | 35.0113, 135.7670 | RSD directory and current business listing identify 上本能寺前町485 モーリスビル3F. RSD lists 12:00–20:00 / Thursday closed; business listing shows 12:00–19:00, so hours conflict. | Address/floor supported; do not copy hours without current official confirmation. Pin unverified. |
| hachi — Hachi Record Shop and Bar | 34.9950157, 135.7663158 | RSD listing identifies 平居町19 五條製作所1F, while current business description says the record shop is upstairs and the first floor is the bar. | Address confirmed; floor/retail entrance description needs owner/official confirmation. Legacy pin not entrance-certified. |
| meditations — Meditations | 35.019519, 135.769182 | Current business listing and RSD directory identify 出水町253 春日ビル3F; current hours shown on official/Business listings differ from older RSD listing. | Address/floor supported; verify exact building entrance pin and current weekly schedule. |
| face-records — Face Records 京都店 | 35.0036, 135.7685 | Official Face Records site confirms 京都髙島屋S.C. T8 4F, 御旅町35; current business listing agrees. | Address/floor confirmed; verify the T8 4F shop location, not only the complex centroid. |
| jeugia — JEUGIA [Basic.] | 35.0038450073, 135.7609159995 | Current JEUGIA official page explicitly says the record shop is B1F; the business listing's 4F is inconsistent and should not be used. Official address: 京都市下京区四条通烏丸東入ル 京都フコク生命四条烏丸ビル 1F/BF. | Retain B1F; reject unsupported 4F listing. Verify map pin at the building entrance and correct underground access. |
| parallax — PARALLAX RECORDS | 35.0080492, 135.7672663 | Current business listing identifies 桜之町407-1 新京極詩の小路ビル2F; existing official site link is present in legacy record. | Address/floor corroborated; verify exact entrance and pin. |
| 100000t — 100000tアローントコ | 35.01129, 135.766965 | Current business listing and 2025 shop video description identify 上本能寺前町485 モーリスビル2F, next to Kyoto City Hall. | Address/floor corroborated; exact 2F entrance pin still unverified. |
| joes-garage — Joe’s Garage | 35.0052, 135.7646 | Current business listing identifies 帯屋町572 富紗屋ビル2F, consistent with legacy address. | Address/floor corroborated; exact entrance pin and current official hours/link need confirmation. |
| happy-jack — HAPPY JACK | 35.0085543, 135.7668523 | Official site identifies 永楽町224 とーべえビル3F; it does not specify room 302. | Replace/omit unverified room number in future normalized data; retain 3F. Exact entrance pin unverified. |
| super-milk — SUPER MILK | 35.0058, 135.7657 | Current official site confirms relocation to 富小路通六角下る 皇都ビル3F 302, 12:00–19:30, Tuesday closed. This supersedes older address/location descriptions. | Address/floor resolved to new location; legacy coordinate must be treated as stale until checked against new building. Do not migrate old pin as current. |
| tt-record — T&T Record | 35.0090, 135.7598 | Current business listing identifies 蛸薬師町280 KOGA FLAT 201, consistent with legacy address. No current official address page was confirmed in this pass. | Business identity/address supported by listing only; seek official/owner source and verify exact entrance pin. |
| davada — DAVADA COFFEE & RECORDS | 34.9897, 135.7648 | Current business listing and the shop's commerce/legal page identify 材木町469-11, 〒600-8146; a design/renovation case also identifies the same street block. | Address/record-shop eligibility corroborated; verify exact entrance pin. |
| hitozoku — ヒト族レコード | 35.0071005804, 135.7680239153 | Official site confirms USED RECORDS & BOOKS, 北車屋町271-4 森川タバコ店2F, and publishes dated opening calendar. | Address/floor/eligibility confirmed; exact entrance pin unverified. |
| prototype-records — PROTOTYPE RECORDS | 35.0101, 135.7660 | Current business listing identifies 大文字町340-1 IONビル2F; no current official source was confirmed in this pass. | Address/floor supported by business listing; verify official source and exact entrance pin. |
| sixth-garden — Sixth Garden Records | 35.0180, 135.7817 | Official site confirms 聖護院山王町18 メタボ岡崎201 (2F); current business listing uses EPOCH岡崎 201号, likely alternate building-name data. | Address/room supported; normalize building name using official source and verify exact pin. |
| pocoapoco — pocoapoco | 35.0065, 135.7654 | Official site confirms 御幸町通三条下る海老屋町323-3 エギュー・ド・ブランシェ1階 T2F; it is a retail/buyback record business. | Address/ground-floor access supported; preserve unusual T2F notation pending owner confirmation; exact pin unverified. |
| sirpass — SIRPASS KYOTO | 34.9903, 135.7437 | Current business listing classifies it as a record store and clothing shop; available description indicates vinyl/cassette sales alongside fashion/culture. Legacy address 朱雀正会町12. | Venue appears eligible if map includes mixed retail stores. Replace non-genre FASHION/CULTURE tags with verified music genres only after reviewing inventory; exact pin unverified. |

### Fourth-pass findings that affect migration

1. **SUPER MILK is a confirmed relocation.** The official shop site now places it at 富小路通六角下る 皇都ビル3F 302. Its legacy coordinate (35.0058, 135.7657) must not be carried forward without checking it against the new location.
2. **JEUGIA [Basic.] is B1F, not 4F.** The official JEUGIA page is authoritative for the record shop's floor; ignore the conflicting business listing floor.
3. **Banana Record's 5F is best supported.** The detailed Banana Kyoto page and the host facility's page say 5F; the Banana store-list page's 2F appears inconsistent and should be treated as stale pending shop confirmation.
4. **HAPPY JACK's room number is not established.** Official source says 3F; remove 302 from normalized address unless confirmed.
5. **Hachi's floor description needs clarification.** RSD says the building address/1F while current business information describes the record shop upstairs and bar at ground level.
6. **SIRPASS can be considered a mixed fashion/music retail venue**, but FASHION and CULTURE are not valid primary genres in the VINYL DIG taxonomy.

### Fourth-pass source URLs

- Plastic Soul official: https://www.plasticsoulrecord.com/about
- Banana Record Kyoto official detail: https://bananarecord.jp/shop_information/shop_kyoto
- Banana Record shop list (conflicting 2F entry): https://bananarecord.jp/shop_information
- Camera no Naniwa official Banana Kyoto page: https://www.cameranonaniwa.co.jp/store/banana-kyoto/
- JEUGIA [Basic.] official: https://www.jeugia.co.jp/hall/basic.php
- RSD Kyoto store directory: https://recordstoreday.jp/storeinfoarea/京都府/
- Face Records Kyoto official: https://kyoto.facerecords.com/
- HAPPY JACK official: https://www.happyj.net/
- SUPER MILK official relocation notice: https://super-milk.com/
- Sixth Garden official: https://sixthgarden.com/pages/anout
- Hitozoku official: https://hitozoku.com/
- pocoapoco official: https://pocoapocokyoto.com/
- DAVADA official shop: https://llamalabo.shop-pro.jp/?mode=sk
- 100000t shop video: https://www.youtube.com/watch?v=QrUWXMmCuU0

**No coordinates were changed, no store JSON was created, no record was promoted to `verified`, and no public deployment was made.**


## Fifth-pass coordinate and eligibility gate — 2026-12-27

This pass inspected the exact legacy coordinate source in main/index.html and compared it with current official pages and structured business/map listings. Important distinction: the source code's googleMapVerifiedPins Set contains all 24 IDs, but this is only a manually populated allow-list. It does not prove that any of the coordinates were independently verified at the storefront entrance. The source itself labels SIRPASS's point as an approximate town-area representative point. The existing map also sets mapVerified=true for every shop and renders every point; this flag must not be carried into the global dataset as verification evidence.

### Confirmed material coordinate / eligibility issues

| Store | Legacy coordinate | New evidence | Required action |
|---|---:|---|---|
| SUPER MILK | 35.0058, 135.7657 | Current official site says it relocated in spring 2025 to 富小路通六角下る 皇都ビル3F 302; current business listing resolves the new address as 〒604-8064 京都市中京区麩屋町通六角下る骨屋之町556 皇都ビル302. The legacy address in main/index.html still says the old Shinkyogoku-area location. | **Coordinate/address is stale.** Do not use the legacy point. Replace only after geocoding and visually checking the new building entrance. Official source: https://super-milk.com/ |
| SIRPASS KYOTO | 34.9903, 135.7437 | Current brand listing describes apparel sales and the dated 2026 posts are clothing releases. Rental-space listings describe it as an apparel pop-up/gallery/event space with a turntable, but no evidence in the reviewed sources confirms vinyl retail. Legacy code explicitly calls its point an approximate town-area representative point. | **Not eligible as a confirmed record shop yet.** Hold out of the vinyl-store dataset pending explicit evidence that records are regularly sold there. Coordinate is approximate, not a storefront pin. Sources: https://www.fashyas.com/JP/Kyoto-shi/102422255542992/Sirpass-Kyoto and https://www.spacemarket.com/spaces/exnqub6tfowhz9_u/ |
| Banana Record Kyoto | 35.0039327, 135.7662312 | Banana detailed Kyoto page and Camera no Naniwa facility page state 5F; Banana general store list still states 2F. Current business listing says 5F. | Floor is most strongly supported as 5F, but official pages conflict. Keep needs_review; verify the exact in-building 5F shop position. |
| JEUGIA [Basic.] | 35.0038450073, 135.7609159995 | Record Store Day Japan directory identifies the vinyl shop as B1F. Google Business listing returns 4F, which conflicts with the specialist store directory and legacy record. | Retain B1F as the supported record-store floor; do not use the Google 4F floor. The legacy coordinate has not been independently confirmed against the underground shop entrance. |
| Hachi Record Shop and Bar | 34.9950157, 135.7663158 | RSD and business descriptions agree on 19 Hiraicho. Business descriptions indicate the bar occupies 1F and the record shop is upstairs. | Current map address should distinguish bar entrance from record-shop floor; confirm floor number and exact customer entrance. |

### Coordinate review for the other 19 points

The current `main/index.html` coordinate pairs were extracted for all 24 stores. Apart from the stale SUPER MILK point and the explicitly approximate SIRPASS point, the remaining legacy pairs appear geographically plausible against their current address districts and building records. However, this is a plausibility check only; no exact storefront entrance coordinate is certified by the sources reviewed. The following pairs remain `needs_review` pending map/entrance-level verification:

- TOWER VINYL Kyoto — 35.0044758, 135.768937
- JET SET KYOTO — 35.0096, 135.7684
- Vivrant Disc Store — 35.0018, 135.7662
- Plastic Soul Records — 35.0618, 135.7506
- Toradra Records — 35.0075827667, 135.7655211766
- ART ROCK NO.1 — 35.0129, 135.76878 (independent map listing corroborates this pair, but entrance visual check remains)
- WORKSHOP records — 35.0113, 135.7670
- Meditations — 35.019519, 135.769182
- Face Records Kyoto — 35.0036, 135.7685
- PARALLAX RECORDS — 35.0080492, 135.7672663
- 100000t alonetoco — 35.01129, 135.766965
- Joe's Garage — 35.0052, 135.7646
- HAPPY JACK — 35.0085543, 135.7668523
- T&T Record — 35.0090, 135.7598
- DAVADA COFFEE & RECORDS — 34.9897, 135.7648
- Hitozoku Record — 35.0071005804, 135.7680239153
- PROTOTYPE RECORDS — 35.0101, 135.7660
- Sixth Garden Records — 35.0180, 135.7817
- pocoapoco — 35.0065, 135.7654

### Global dataset decisions

1. `googleMapVerifiedPins` in the legacy implementation must be treated as a display allow-list only, not as verified coordinate evidence. The name is misleading for migration purposes.
2. `mapVerified=true` must not be copied into new data for all 24 records.
3. SUPER MILK must have its legacy coordinate quarantined as stale until its 2025 relocation point is independently checked.
4. SIRPASS must be excluded from the confirmed record-shop set unless direct evidence of regular record sales is obtained; it may be separately considered as a music-fashion/event venue, not silently included as a record retailer.
5. JEUGIA B1F, Banana 5F (with conflicting official directory entry), Hachi upstairs record shop, and HAPPY JACK 3F without a verified room number should be normalized with source notes.
6. No record is promoted to `verified` in this pass. Exact entrance checks remain open for all eligible stores.

**No map code, coordinates, store JSON, main branch, or public deployment was changed. This is an audit-only update.**


## Sixth-pass official map-link reconciliation — 2026-12-27

This pass checked the current official store pages and their map links where available. It resolves one previously open address conflict and confirms one current relocation address, but it still does not certify an entrance-level coordinate unless a map pin coordinate can be independently read and visually checked.

### Vivrant Disc Store — official source resolves the address conflict

The current official Vivrant Disc Store legal disclosure (特定商取引法に基づく表記) explicitly lists the physical shop and pickup address as 〒600-8031 京都府京都市下京区貞安前之町586 寺町綾小路ビル4F and provides a direct Google Maps link. The official page also lists the shop's vinyl categories, hours, and Wednesday closure. This matches the current Google Business listing and the legacy address/coordinate in main/index.html. The Record Store Day Japan Kyoto directory still lists 〒601-8043 京都市南区東九条西札辻町12-8; in light of the current official legal disclosure, treat that directory address as stale/outdated for the current shop location, not as a second current branch. Keep the current address and legacy coordinate as `needs_review` until the official Google Maps pin is opened and its building entrance location is independently checked. Official source: https://vivrantdiscstore.com/help/tradelaw

### SUPER MILK — current location confirmed; entrance coordinate still pending

The current official SUPER MILK site confirms the relocation to 富小路通り六角下る 皇都ビル3F 302 and publishes a Google Maps link. Its current shop information does not state the street number, while the current Google Business listing resolves the building address as 〒604-8064 京都市中京区骨屋之町556 皇都ビル302号. The old legacy coordinate 35.0058, 135.7657 and old address must remain quarantined. Use the normalized current address as the geocoding target, but do not assign a new coordinate until the official map link or building entrance pin is checked. Official source: https://super-milk.com/

### Additional independent map evidence

- TOWER VINYL Kyoto: Mapcarta/OpenStreetMap building point for Kawaramachi OPA is 35.00449, 135.76882. The legacy store point is 35.0044758, 135.768937, approximately 11 m east of the building point. This supports the general building location but does not prove the 5F shop entrance; keep `needs_review`.
- ART ROCK NO.1: Mapcarta/OpenStreetMap business feature reports 35.0129, 135.76878, exactly matching the legacy point. The current official site confirms the store is in Assolti Kawaramachi Nijo Building 7F at Ichinofunairi-cho 374 and describes the building position near the southwest corner of the Kawaramachi Nijo intersection. This is strong business-location corroboration, but the point's floor/entrance precision has not been visually checked; keep `needs_review` until final pin validation.
- JET SET KYOTO: Current Record Store Day Japan listing and current structured business listing both confirm Unity Kawaramachi Building 4F, 410 Shimomaruyacho. The conflicting Recoya 6F listing is not supported by these current sources and should not be used. Legacy coordinate remains `needs_review` pending exact map pin/entrance comparison.
- Plastic Soul Records: Current official About page confirms 〒603-8401 京都市北区大宮上ノ岸町64-2 and describes the shop as a used-record store. Legacy coordinate remains `needs_review`; address verification alone is not a storefront-pin verification.

### Status changes

1. Vivrant Disc Store: current official address is resolved as 寺町綾小路ビル4F; older RSD directory address is marked stale. Coordinate remains `needs_review`.
2. SUPER MILK: current address is resolved as 皇都ビル3F 302 / 〒604-8064 骨屋之町556; old point remains quarantined. Coordinate remains `needs_review` until the official map pin is validated.
3. TOWER VINYL: building-level coordinate corroboration added; not entrance-verified.
4. ART ROCK NO.1: business feature coordinate corroboration added; not entrance-verified.
5. JET SET: 4F retained; 6F third-party listing rejected as conflicting legacy information.
6. Plastic Soul: current official address corroborated; coordinate remains `needs_review`.

**No coordinate, store JSON, map code, main branch, or public deployment was changed. This is an audit-only update.**

### Sources reviewed
- Vivrant official legal disclosure and Google Maps link: https://vivrantdiscstore.com/help/tradelaw
- SUPER MILK official location and Google Maps link: https://super-milk.com/
- TOWER VINYL / Kawaramachi OPA building point: https://mapcarta.com/ja/W205749227
- ART ROCK NO.1 current official address and access: https://artrock-1.com/
- ART ROCK NO.1 map feature: https://mapcarta.com/N11761482215
- JET SET KYOTO: https://recordstoreday.jp/storeinfo/jet-set-kyoto/
- Plastic Soul Records official address: https://www.plasticsoulrecord.com/about


## Seventh-pass Google Maps embedded-coordinate comparison — 2026-12-27

This pass extracted the coordinate query values embedded in Google Maps links exposed by Album Sweet store pages, and compared them with the 24 legacy coordinate pairs in main/index.html. Important caveat: the source pages themselves state that some coordinates use the University of Tokyo CSIS simple-geocoding experiment. These are therefore address/geocoder comparison points, not proof of a shop entrance pin. They are useful for finding inconsistencies, but must not be promoted to `verified` without checking the actual Google Maps place pin / entrance.

### Coordinate deltas observed

| Store | Legacy main coordinate | Album Sweet Google Maps embed coordinate | Approx. distance | Assessment |
|---|---:|---:|---:|---|
| ART ROCK NO.1 | 35.012900, 135.768780 | 35.012615, 135.768753 | 32 m | Both are near the current Assolti Kawaramachi Nijo Building address. Use as a discrepancy alert only; not entrance-certified. |
| Vivrant Disc Store | 35.001800, 135.766200 | 35.003120, 135.766693 | 154 m | Significant mismatch. Current official legal disclosure gives the Teramachi-Ayanokoji Building 4F address and direct Google Maps search link, while Album Sweet's embedded point appears to be a generic geocoded address point. Do not replace the legacy coordinate with the Album Sweet point. Inspect the official Google Maps destination manually. |
| JET SET KYOTO | 35.009600, 135.768400 | 35.010254, 135.768784 | 81 m | Both are in the Kawaramachi-Sanjo area, but the delta is large enough to require exact place-pin review. Do not select either automatically. |
| TOWER VINYL Kyoto | 35.004476, 135.768937 | 35.004379, 135.769104 | 19 m | Close building-level agreement with Kawaramachi OPA 5F. Still not a floor-level entrance coordinate. |
| Meditations | 35.019519, 135.769182 | 35.019409, 135.769241 | 13 m | Close address-level agreement for Kasuga Building. Still not a verified entrance pin. |
| Banana Record Kyoto | 35.003933, 135.766231 | 35.003834, 135.765976 | 26 m | Close building-area agreement, but the Album Sweet listing says 2F while current Banana detailed page, Camera no Naniwa facility page, and business listing say 5F. Use 5F as current floor candidate; do not infer entrance from geocoder point. |

### Official Google Maps link review

- SUPER MILK official access link opens a Google Maps search for `京都市中京区 皇都ビル` rather than exposing a coordinate in the page source. The official site confirms the new shop is at 富小路通り六角下る 皇都ビル3F 302. The old coordinate is quarantined; no replacement coordinate is assigned. Official source: https://super-milk.com/ .
- ART ROCK NO.1 Album Sweet Google Maps embed query exposes 35.012615, 135.768753. The legacy coordinate 35.0129, 135.76878 is about 32 m away. The official ART ROCK site confirms Assolti Kawaramachi Nijo Building 7F at Ichinofunairi-cho 374. The official current address should govern; coordinate selection awaits direct map pin/entrance review. Sources: https://artrock-1.com/ and https://album-sweet.com/record-shops/113 .
- Vivrant Disc Store official legal disclosure confirms the current address at 〒600-8031 京都市下京区貞安前之町586 寺町綾小路ビル4F and provides a Google Maps link. The Album Sweet embed point is 154 m away from the legacy point, and its own page warns that some store coordinates use CSIS geocoding. Therefore the 154 m delta is not evidence that either point is the storefront entrance. Official source: https://vivrantdiscstore.com/help/tradelaw .

### Current gate

1. No coordinate in this seventh pass is promoted to `verified`.
2. Keep SUPER MILK old coordinate quarantined; normalized address is the official new 皇都ビル3F 302 location.
3. Keep Vivrant, JET SET and ART ROCK in the manual entrance-pin queue due coordinate deltas of approximately 154 m, 81 m and 32 m respectively.
4. TOWER VINYL, Meditations and Banana have close address-area coordinate agreement (about 19 m, 13 m and 26 m), but remain `needs_review` because building-area/geocoder agreement is not an entrance check.
5. The existing legacy map's `googleMapVerifiedPins` and `mapVerified` flags remain invalid as verification evidence.

**No coordinates, store JSON, map code, main branch, or public deployment were changed. This remains an audit-only update.**

### Source links
- SUPER MILK official Google Maps access link: https://super-milk.com/
- ART ROCK NO.1 official site: https://artrock-1.com/
- ART ROCK NO.1 Album Sweet map page: https://album-sweet.com/record-shops/113
- Vivrant Disc Store official legal disclosure: https://vivrantdiscstore.com/help/tradelaw
- Vivrant Disc Store Album Sweet map page: https://album-sweet.com/record-shops/153
- JET SET KYOTO Album Sweet map page: https://album-sweet.com/record-shops/155
- TOWER VINYL Kyoto Album Sweet map page: https://album-sweet.com/record-shops/1364
- Meditations Album Sweet map page: https://album-sweet.com/record-shops/154
- Banana Record Kyoto Album Sweet map page: https://album-sweet.com/record-shops/157


## Eighth-pass review — direct Google Maps place results and address conflicts — 2026-12-27

This pass checked additional direct Google Maps place/search results and current official shop pages. A Google Maps place result is stronger evidence than a generic geocoder point, but a building-level pin still does not prove the exact floor entrance for an upstairs shop.

### Additional coordinate and address findings

| Store | Evidence | Assessment |
|---|---|---|
| PARALLAX RECORDS | Google Maps place result exposes the place coordinate 35.0080492, 135.7672663 and the address 桜之町407-1 新京極詩の小路ビル2F. This exactly matches the legacy coordinate. Official Parallax map page independently confirms the same address and 2F. | Strong map-place/address agreement. Keep as a high-confidence place pin candidate, but do not claim the 2F shop entrance itself has been visually verified. |
| T&T RECORD | Direct Google Maps result identifies T&T RECORD at 〒604-0021 京都市中京区蛸薬師町280 KOGA FLAT 201 and phone 075-221-3350. Album Sweet page also identifies KOGA FLAT and warns that some map coordinates use CSIS geocoding. | Address and business identity supported. No numeric direct place coordinate extracted in this pass; retain needs_review. |
| HAPPY JACK | Current official site confirms 〒604-8071 京都市中京区永楽町224 とーべえビル3F. A third-party listing adds room 302, but the official site only says 3F. | Normalize to building + 3F; omit 302 until owner confirmation. No coordinate promoted. |
| Joe’s Garage | Current December 2026 specialist directory describes 帯屋町572 富紗屋ビル2F. Yahoo! Maps result instead renders 帯屋町572-202. | Same general location but unit/building notation differs. Preserve official/current 2F address form and flag exact map pin/unit for manual confirmation. |
| Banana Record Kyoto | Current official detailed page and Camera no Naniwa host page both state 5F, but the same host page contains an older descriptive paragraph saying 2F. | 5F remains the stronger current floor value because the official detailed address and facility address both specify 5F. Record the stale 2F paragraph as an internal page inconsistency; do not use it to downgrade to 2F. |

### Additional source links
- PARALLAX RECORDS Google Maps place result: https://www.google.co.jp/maps/place/パララックス・レコード/
- PARALLAX RECORDS official map/address: https://www.parallaxrecords.jp/index.php?id=10&language=ja&main_page=page
- T&T RECORD Google Maps result: https://www.google.co.jp/maps?q=京都府京都市中京区室町通二条下る蛸薬師町280番地久我フラット401号
- T&T RECORD Album Sweet page: https://album-sweet.com/record-shops/1373
- HAPPY JACK official site: https://www.happyj.net/
- Joe’s Garage current directory page: https://horirecords.com/ja/record-shops/joes-garage
- Joe’s Garage Yahoo! Maps result: https://map.yahoo.co.jp/v3/place/bh-JoJYJrAQ
- Banana Record Kyoto official page: https://bananarecord.jp/shop_information/shop_kyoto
- Camera no Naniwa host page: https://www.cameranonaniwa.co.jp/store/banana-kyoto/

### Eighth-pass gate
1. PARALLAX RECORDS is the only additional store in this pass with a direct Google Maps place coordinate exactly matching the legacy coordinate; retain as a high-confidence map-place candidate, not a floor-entrance-certified point.
2. T&T RECORD address is corroborated, but coordinate remains unverified.
3. HAPPY JACK normalized address should not include room 302 without primary-source confirmation.
4. Joe’s Garage unit/address notation needs manual confirmation before changing any coordinates.
5. Banana Record’s current floor candidate remains 5F; flag the contradictory 2F sentence as stale page content.
6. No store JSON, map code, coordinates, main branch, or public deployment was changed. This is an audit-only report update.


## Ninth-pass review — primary-source access links and floor-level corrections — 2026-12-27

This pass opened current official access pages and followed their Google Maps links where available. It produced one exact direct Google Maps place coordinate and resolved an important floor-level conflict.

### Findings

| Store | Current primary-source finding | Map evidence / decision |
|---|---|---|
| Hachi Record Shop and Bar | Current official access page states 〒600-8118 京都市下京区平居町19 1・2階; 1F is the bar and 2F is the record shop. This supersedes the older RSD listing that labels the shop as 1F. | Official Google Maps link resolves to a place result with coordinate 34.9950157, 135.7663158, exactly matching the legacy coordinate. Strong place-pin match; record-shop floor is 2F, not 1F. Exact floor entrance still not visually certified. |
| Sixth Garden Records | Current official access page states 〒606-8392 京都市左京区聖護院山王町18 メタボ岡崎201, 2F, and provides a Google Maps link. | The shortened Google Maps URL could not be resolved by this web retrieval. Keep the official address/floor; no new numeric coordinate or entrance verification. |
| 100000tアローントコ | Current official page states 上本能寺前町485 モーリスビル2F, near Kyoto City Hall; it explicitly says the shop is on 2F and provides a Google Maps directions link. | The Google Maps destination URL is a directions URL by place name and exposes no numeric coordinate in the retrieved page. Keep 2F and current official address; no coordinate promoted. |
| トラドラレコード | Current official site confirms retail sales of LPs/12-inch records, EPs and CDs, and gives 〒604-8034 京都市中京区新京極通三条下る松ケ枝町456-6 YOGIビル3F. | Address, floor and shop eligibility are primary-source confirmed. No direct numeric place coordinate extracted in this pass. |
| Plastic Soul Records | Current official site confirms a used-record shop at 〒603-8401 京都市北区大宮上ノ岸町64-2, with in-store records and café space. | Address and shop eligibility confirmed. No direct numeric place coordinate extracted in this pass. |
| Meditations | RSD Japan listing confirms 春日ビル3F at 出水町253, but this is an older directory record. | Keep existing address/floor as a supported lead; current official Google Maps place pin not extracted in this pass. |

### Sources
- Hachi official access page: https://sakahachi.jp/hachi/
- Hachi official Google Maps destination: https://www.google.ca/maps/place/八/@34.9945727,135.7657443,19.16z/data=!4m8!1m2!2m1!1zaGFjaGkg5YWr!3m4!1s0x600108bbd601d57d:0xb80b01c7cd54e90f!8m2!3d34.9950157!4d135.7663158
- Sixth Garden official access page: https://sixthgarden.com/pages/anout
- 100000t official shop page: https://100000t.net/
- Toradra official site: https://toradra-record.com/
- Plastic Soul official site: https://www.plasticsoulrecord.com/
- Meditations RSD listing: https://recordstoreday.jp/storeinfo/meditations/

### Ninth-pass gate
1. Hachi's legacy coordinate is confirmed by the official Google Maps place result; update the normalized floor to 2F for the record shop and 1F for the bar in any future data migration.
2. Sixth Garden's official address and 2F are confirmed, but its shortened Google Maps link did not yield a retrievable coordinate; do not guess.
3. 100000t's official 2F and address are confirmed; its directions URL does not provide a numeric coordinate in this retrieval.
4. Toradra and Plastic Soul have current primary-source support for store eligibility, address and floor/address as applicable, but their exact map coordinates remain unverified.
5. No store JSON, map code, coordinates, main branch, or public deployment was changed. This remains an audit-only update.


## Tenth-pass review — official Google Maps destinations for priority stores — 2026-12-27

This pass followed the Google Maps links exposed by current official access pages / current shop guides for Vivrant Disc Store, JET SET Kyoto, ART ROCK NO.1 and SUPER MILK. The important outcome is that a Google Maps URL can itself be stale or merely a search query; it must not be treated as proof of a current storefront pin.

### Priority-store results

| Store | Primary-source / map-link result | Coordinate decision |
|---|---|---|
| Vivrant Disc Store | Current shop guide updated 2026-12-07 states 〒600-8031 京都市下京区貞安前之町586 寺町綾小路ビル4F. Its Google Maps link is a search URL for the full current address and shop name, not a coordinate-bearing place URL. Current Business listing independently matches the same address and 4F. Older Record Store Day Japan listing still points to the former Minami-ku address and must not be used. | Address and 4F confirmed. No exact numeric pin extracted from the official Google Maps search destination. Retain needs_review for entrance coordinate; discard the old Minami-ku address as stale. |
| JET SET Kyoto | Current shop guide updated 2026-12-07 states 下丸屋町410 ユニティー河原町ビル4F. Its Google Maps link is a search URL for the address + store name, not a coordinate-bearing pin. Current Business listing independently matches 4F. Older directory pages still show 6F, but current shop guide, current Business listing, RSD listing and other current store guides converge on 4F. | 4F confirmed as current floor. No numeric place coordinate extracted from the official destination; retain needs_review for entrance pin. Do not use 6F. |
| ART ROCK NO.1 | Current official page confirms 一之船入町374 アソルティ河原町二条ビル7F and identifies the building as the southwest corner of Kawaramachi Nijo intersection, south of the 7-Eleven. However, the Google Maps iframe embedded on the same official page resolves to center coordinates 35.0079113741, 135.7634049510 and a place ID different from the current business listing. That point is near the former Shirokabe-cho/FSS Building address, not the current Ichinofunairi-cho address. Current Business listing identifies the correct current address and 7F; OSM/Mapcarta has a current-address point near 35.0129, 135.76878. | Critical stale-map defect: quarantine the official-page iframe coordinates; do not use 35.007911, 135.763405. Keep current official address and 7F. Existing 35.0129,135.76878 is consistent with the current building area but remains only a building/place candidate, not a verified entrance pin. The official site needs its embedded map corrected by the shop. |
| SUPER MILK | Current official page confirms relocation to 富小路通六角下る 皇都ビル3F 302 and provides a Google Maps search URL for 皇都ビル, not a coordinate-bearing place pin. Current Business listing matches 〒604-8064 京都市中京区骨屋之町556 皇都ビル302号. | New address, floor and room confirmed. Old legacy coordinate remains quarantined. No replacement numeric coordinate extracted from the official map search destination. |

### Sources
- Vivrant current shop guide / Google Maps search link: https://horirecords.com/ja/record-shops/vivrant-disc-store
- Vivrant current Business listing: Google Business result for Vivrant Disc Store, 〒600-8031 京都市下京区貞安前之町586 寺町綾小路ビル4F.
- Vivrant outdated RSD listing: https://recordstoreday.jp/storeinfo/vivrant-disc-store/
- JET SET current shop guide / Google Maps search link: https://horirecords.com/ja/record-shops/jet-set-kyoto
- JET SET current Business listing: Google Business result for JET SET Kyoto Store, 〒604-8006 京都市中京区下丸屋町410 ユニティー河原町ビル4F.
- JET SET older 6F directory example: https://www.ekiten.jp/shop_1531601/
- ART ROCK official current page and embedded map: https://artrock-1.com/
- ART ROCK current Business listing: Google Business result for ART ROCK NO.1, 〒604-0924 京都市中京区一之船入町374 7F.
- ART ROCK OSM/Mapcarta current building-area point: https://mapcarta.com/N11761482215
- ART ROCK official 2022 relocation notice: https://artrock-1.com/2022/10/15/information-12/
- SUPER MILK official current page and map search link: https://super-milk.com/

### Tenth-pass gate
1. Vivrant and JET SET have current address/floor confirmation, but their Google Maps links are search URLs; exact numeric entrance coordinates remain unverified.
2. ART ROCK's official page contains a stale embedded map destination. Its map iframe coordinate 35.007911, 135.763405 is associated with the former location and must be quarantined. The current address is 一之船入町374 アソルティ河原町二条ビル7F.
3. SUPER MILK's new address and 3F 302 location are confirmed; old coordinate stays quarantined and no replacement is guessed.
4. Do not infer exact shop-floor entrance pins from building-level coordinates or search URLs.
5. No store JSON, map code, coordinates, main branch, or public deployment was changed. This is an audit-only update.


## Eleventh-pass review — additional embedded map coordinate comparison — 2026-12-27

This pass extracted coordinates from official or directory-linked Google Maps URLs for Hitozoku Record, DAVADA COFFEE & RECORDS and T&T RECORD, and checked the current official Face Records / Sixth Garden access links.

### Coordinate comparisons

| Store | Legacy coordinate | Linked Google Maps coordinate | Approx. delta | Assessment |
|---|---:|---:|---:|---|
| Hitozoku Record | 35.0071005804, 135.7680239153 | 35.007100580356926, 135.7680239152586 | effectively 0 m | Exact numeric match. The current official site has a Google Maps iframe and confirms the record shop address at 森川タバコ店2F, 271-4 北車屋町. This is strong address/place-point consistency, but the embedded map center is not independent proof of the 2F entrance. Keep needs_review until the exact store pin is visually checked. |
| DAVADA COFFEE & RECORDS | 34.9897, 135.7648 | 34.989043, 135.764019 | about 102 m | Noticeable discrepancy. The linked map URL uses a direct coordinate query; address sources converge on 材木町469-11. Neither point is certified as the storefront entrance. Keep both as comparison evidence; do not replace legacy coordinate automatically. |
| T&T RECORD | 35.0090, 135.7598 | 35.012901, 135.757858 | about 468 m | Large discrepancy. Album Sweet explicitly warns that some store coordinates use CSIS simple geocoding. The coordinate must be treated as a generic/geocoded point, not a storefront pin. Do not move the map marker based on it. Current address listing says KOGA FLAT 201, 蛸薬師町280. |

### Official map-link limitations

- Face Records Kyoto official page confirms Kyoto Takashimaya S.C. T8 4F and provides a shortened Google Maps URL. The short URL was not resolvable by this retrieval, so no coordinate is assigned from it.
- Sixth Garden official page confirms メタボ岡崎201 / 2F and provides a shortened Google Maps URL. The short URL was not resolvable by this retrieval, so no coordinate is assigned.
- Hitozoku official page exposes an iframe URL with coordinates 35.007100580356926, 135.7680239152586 and current business calendar entries. Its address is 森川タバコ店2F, 271-4 北車屋町.
- DAVADA directory map link exposes query coordinate 34.989043, 135.764019. The current address is 材木町469-11.
- T&T Album Sweet Google Map link exposes 35.012901, 135.757858, while the page explicitly states that some store coordinates use CSIS geocoding. Current business listing identifies KOGA FLAT 201 at 蛸薬師町280.

### Sources
- Hitozoku official site and map iframe: https://hitozoku.com/
- Hitozoku official map iframe URL: https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3267.984202209552!2d135.7680239152586!3d35.007100580356926
- DAVADA directory page and map link: https://recoya.net/en/stores/davada-coffeerecords/
- DAVADA map coordinate URL: https://maps.google.com/maps?q=34.989043%2C135.764019
- T&T RECORD Album Sweet page and map link: https://album-sweet.com/record-shops/1373
- Face Records Kyoto official access page: https://kyoto.facerecords.com/
- Sixth Garden official access page: https://sixthgarden.com/pages/anout

### Eleventh-pass gate
1. Hitozoku's official embedded map center exactly matches the legacy coordinate; this is a strong consistency result but still not a floor-entrance certification.
2. DAVADA has an approximately 102 m coordinate discrepancy; hold for manual Google Maps place-pin inspection.
3. T&T has an approximately 468 m discrepancy against a CSIS-warning directory map coordinate; do not change its marker based on this generic point.
4. Face Records and Sixth Garden shortened map links did not yield numeric coordinates; keep existing coordinates unverified.
5. No store JSON, map code, coordinates, main branch, or public deployment was changed. This remains an audit-only update.


## Twelfth-pass review — official Google Maps iframe extraction and primary-source reconfirmation — 2026-12-27

This pass followed map links directly from the current official TORADRA RECORD and PARALLAX RECORDS pages, and reconfirmed several important floor/address records against current primary sources.

### Direct Google Maps iframe findings

| Store | Existing legacy coordinate | Official Google Maps iframe | Delta / assessment |
|---|---:|---:|---|
| トラドラレコード (TORADRA RECORD) | 35.0075827667, 135.7655211766 | Map center 35.00758276668377, 135.76552117657164 | Effectively 0 m difference. Official site confirms the address 松ケ枝町456-6 YOGIビル3F and active in-store LP/12-inch, EP and CD sales. This is strong building/map-center agreement; the iframe does not separately certify the 3F shop entrance. |
| PARALLAX RECORDS | 35.0080492, 135.7672663 | Official iframe map center 35.0080054, 135.767289; Google Maps place URL's place coordinate 35.0080492, 135.7672663 | Place coordinate exactly matches legacy. The iframe center is about 5 m away. Official site confirms 2F, 407-1 Sakurano-cho, Shinkyogoku Utanokoji Building. Strongest map-place match; exact 2F doorway still not visually certified. |

### Primary-source reconfirmations

- TORADRA RECORD official site: store is at YOGI Building 3F, 456-6 Matsugae-cho; it sells approximately 5,000 LP/12-inch, 2,000 EP and 3,000 CDs in-store, with current December 2026 updates. The official page's Google Maps iframe center matches the legacy coordinate to rounding precision.
- PARALLAX RECORDS official map page: 2F, Shinkyogoku Utanokoji Building, 407-1 Sakurano-cho. Its official Google Maps place URL contains place coordinate 35.0080492,135.7672663, matching the legacy point exactly.
- TOWER VINYL Kyoto: current Tower Records Online page confirms 河原町オーパ5F, address 米屋町385 and approximately 16,000 records; OPA official page also confirms 5F. Distinguish it from regular TOWER RECORDS Kyoto on 9F.
- Banana Record Kyoto: current official Banana Record detailed page confirms Camera no Naniwa Kyoto 5F and address 奈良物町372; this is stronger than older 2F directory text.
- Face Records Kyoto: Takashimaya T8 official shop page confirms T8 4F and record-shop status.
- Sixth Garden: official access page confirms メタボ岡崎201 / 2F; no numeric coordinate extracted from its shortened map link.
- Meditations: current Hori shop guide updated 2026-12-07 confirms 春日ビル3F, 出水町253, but its Google Maps URL is a search query, not a numeric coordinate.

### Sources
- TORADRA official site and embedded Google Maps iframe: https://toradra-record.com/
- TORADRA official iframe URL: https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3267.964939554644!2d135.76552117657164!3d35.00758276668377!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x6001089399ddc8e3:0x74045ef5973c144b!2z44OI44Op44OJ44Op44Os44Kz44O844OJ!5e0!3m2!1sja!2sjp
- PARALLAX official map page: https://www.parallaxrecords.jp/index.php?id=10&language=en&main_page=page
- PARALLAX official Google Maps iframe URL: https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3267.9480557670854!2d135.76728899999998!3d35.0080054!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x6001089229681235:0xdb00bc7a932ef83f!2z44OR44Op44Op44OD44Kv44K544O744Os44Kz44O844OJ!5e0!3m2!1sen!2sjp
- TOWER VINYL official Tower Records page: https://cdfront.tower.jp/store/kinki/TOWER_VINYL_Kyoto
- Kawaramachi OPA official TOWER VINYL page: https://www.opa-club.com/kawaramachi/shop/6979
- Banana Record Kyoto official page: https://bananarecord.jp/shop_information/shop_kyoto
- Face Records Kyoto Takashimaya T8 official page: https://www.takashimaya.co.jp/kyoto/specialtystores/shop/10046/
- Sixth Garden official access page: https://sixthgarden.com/pages/anout
- Meditations current shop guide: https://horirecords.com/ja/record-shops/meditations

### Twelfth-pass gate
1. TORADRA RECORD's official map iframe center effectively matches its legacy coordinate; retain as a strong map/building-point match, not a floor-entrance certification.
2. PARALLAX RECORDS official Google Maps place coordinate exactly matches its legacy coordinate; retain as a high-confidence place pin candidate. Its official iframe center is approximately 5 m away.
3. TOWER VINYL 5F, Banana Record 5F, Face Records T8 4F and Sixth Garden 2F are reconfirmed by current primary sources.
4. Meditations' address/floor is confirmed, but the Google Maps URL remains a search query and does not supply a numeric point.
5. No store JSON, map code, coordinates, main branch, or public deployment was changed. This remains an audit-only update.


## Thirteenth-pass review — current official access links and map-link limitations — 2026-12-27

This pass rechecked current official access pages for Meditations, 100000t alonetoco, Sixth Garden, Plastic Soul Records and TORADRA RECORD, and compared their Google Maps destinations with the available map evidence.

### Findings

| Store | Primary-source confirmation | Google Maps result | Decision |
|---|---|---|---|
| Meditations | Current specialist shop guide (updated 2026-12-07) confirms 出水町253 春日ビル3F and the record-store business. | Official access link is a Google Maps search URL for the full address and shop name, not a numeric coordinate. | Keep current address/3F. No coordinate change; entrance pin remains needs_review. |
| 100000t alonetoco | Current official site confirms Morris Building 2F, 485 Kamihonnoji-maecho, and provides detailed photo-based directions from Zest Oike Exit 11 to the building and 2F shop entrance. | Official Google Maps link is a directions URL by shop name and exposes no numeric coordinate in retrieved page source. | Strong building/floor/access confirmation. Existing coordinate remains a candidate only; no entrance coordinate promoted. |
| Sixth Garden Records | Current official site confirms Metabo Okazaki 2F, room 201, 18 Shogoin Sannocho. | Official Google Maps link is a shortened goo.gl URL; the redirect was not accessible in this retrieval. | Address/floor confirmed. No coordinate inferred from the building address; needs_review remains. |
| Plastic Soul Records | Current official site confirms used-record shop at 64-2 Omiya Kaminokishicho, Kita Ward. | Official site provides bus/walking access directions but no numeric Google Maps coordinate in the retrieved page text. | Address and shop eligibility confirmed. Existing coordinate remains unverified. |
| TORADRA RECORD | Current official site confirms YOGI Building 3F, 456-6 Matsugaecho, and active LP/12-inch, EP and CD retail. | Official Google Maps iframe center is 35.00758276668377, 135.76552117657164, effectively matching legacy coordinate 35.0075827667, 135.7655211766. | Retain as high-confidence building/map-center match, not a separately verified 3F doorway. |

### Additional note on T&T RECORD
Current Google Maps business result identifies T&T RECORD at KOGA FLAT 201, 280 Takoyakushicho, and plus code 2Q75+44 Kyoto. This confirms the building/unit-level listing but the retrievable result did not expose a numeric coordinate. The previously recorded approximately 468 m discrepancy against Album Sweet's CSIS-warning coordinate remains unresolved; do not use that generic coordinate to move the pin.

### Sources
- Meditations current shop guide: https://horirecords.com/ja/record-shops/meditations
- Meditations official Google Maps search URL: https://www.google.com/maps/search/?api=1&query=京都府京都市上京区河原町丸太町上ル出水町253+春日ビル3F+Meditations
- 100000t official location and directions: https://100000t.net/en/home/
- 100000t official Google Maps directions URL: https://www.google.com/maps/dir/?api=1&destination=100000tアローントコ
- Sixth Garden official access page: https://sixthgarden.com/pages/anout
- Sixth Garden official shortened Google Maps URL: https://goo.gl/maps/rH52VZkH3gvrnnsn8
- Plastic Soul official site: https://www.plasticsoulrecord.com/
- TORADRA official site and Google Maps iframe: https://toradra-record.com/
- T&T RECORD current Google Maps business result: https://www.google.co.jp/maps?q=京都府京都市中京区室町通二条下る蛸薬師町280番地久我フラット201号

### Thirteenth-pass gate
1. Meditations, 100000t and Sixth Garden official map links are search/directions/shortened URLs that do not yield numeric coordinates through this retrieval; do not fabricate or infer exact entrance pins.
2. 100000t official photos and directions give unusually strong confirmation of the Morris Building 2F approach and shop floor; its legacy coordinate is not thereby entrance-certified.
3. Plastic Soul official address and eligibility are confirmed, but no exact coordinate is promoted.
4. TORADRA official iframe center remains effectively identical to legacy coordinate; classify as a high-confidence building/map-center point only.
5. T&T's current Google Maps listing confirms KOGA FLAT 201 but no numeric coordinate was extracted; the old 468 m discrepancy remains unresolved.
6. No store JSON, map code, coordinates, main branch, or public deployment was changed. This remains an audit-only update.


## Fourteenth-pass review — 24-store migration readiness classification — 2026-12-27

This pass assigns each of the 24 legacy records to a practical migration-readiness queue. It is a triage classification, not a verified promotion. The migration rule remains strict: exact current storefront pin, primary-source record, required fields, and all schema gates must be satisfied before public dataset migration.

### New evidence incorporated in this pass

- T&T RECORD's current Google Maps listing identifies KOGA FLAT 201, 280 Takoyakushicho, with phone 075-221-3350 and plus code 2Q75+44 Kyoto. Its current social profile has recent December 2026 opening notices. The address/business is supported, but the available map coordinates remain conflicting: the legacy point, the Album Sweet CSIS-warning point, and nearby address geocoding do not establish the shop entrance. Keep the point quarantined pending a visual place-pin check. Sources: https://www.google.co.jp/maps?q=京都府京都市中京区室町通二条下る蛸薬師町280番地久我フラット201号 ; https://teapawt.net/tandtrecord2024 ; https://album-sweet.com/record-shops/1373 .
- DAVADA COFFEE & RECORDS remains supported as an operating coffee and record shop at 469-11 Zaimokucho, Shimogyo Ward. Current listings confirm vinyl/CD retail and recent visitor activity; the two candidate coordinate points still differ by about 102 m. Keep the pin unresolved rather than choosing the generic directory coordinate. Sources: https://tasteofkansai.com/ja/cafe/davada-coffee-records/ ; https://recoya.net/ja/stores/davada-coffeerecords/ ; https://llamalabo.shop-pro.jp/?mode=sk .
- SIRPASS KYOTO's current public profile and recent posts primarily describe fashion/apparel, including clothing sales and collaborations. The reviewed evidence does not establish an ongoing record retail offer. It therefore remains in the eligibility hold queue, not the verified record-store set. Source: https://www.fashionshops10.com/JP/Kyoto-shi/102422255542992/Sirpass-Kyoto .

### Queue A — normalized business/address candidate; exact storefront pin still required (15)

These records have current business/address/floor or strong map-place evidence sufficient to prepare normalized draft records. They are not approved for public migration until the exact storefront/floor pin and remaining required fields are checked.

| Legacy ID | Store | Current migration note |
|---|---|---|
| tower-vinyl | TOWER VINYL京都店 | 5F confirmed; keep distinct from TOWER RECORDS Kyoto 9F. Existing/map coordinates are building-area only. |
| plastic-soul | Plastic Soul Records | Official address and used-record retail confirmed; exact entrance pin outstanding. |
| toradra | トラドラレコード | Official address/3F and official map center effectively match legacy point; 3F entrance still not visually certified. |
| art-rock | ART ROCK NO.1 | Current official address/7F confirmed; official embedded map is stale and quarantined. Use no old iframe point. |
| banana | バナナレコード京都店 | Current 5F is strongest supported floor; old 2F text is stale/conflicting. |
| hachi | Hachi Record Shop and Bar | Official access page distinguishes 1F bar and 2F record shop; official Google Maps place coordinate matches legacy point. |
| meditations | Meditations | Current address/3F confirmed; map URL is search-type, not an entrance coordinate. |
| face-records | Face Records 京都店 | Takashimaya T8 4F confirmed; exact in-building shop pin outstanding. |
| jeugia | JEUGIA [Basic.] | B1F confirmed; normalize address/building and verify current retail entrance. |
| parallax | PARALLAX RECORDS | Official place coordinate exactly matches legacy; 2F doorway still not visually certified. |
| 100000t | 100000tアローントコ | Official Morris Building 2F address and photo directions confirm shop approach; numeric entrance pin not extracted. |
| happy-jack | HAPPY JACK | Official address and 3F confirmed; omit room 302 unless owner confirms. |
| hitozoku | ヒト族レコード | Official address/2F and embedded map center exactly match legacy point; floor entrance still needs visual check. |
| sixth-garden | Sixth Garden Records | Official address, building and room 201/2F confirmed; short map URL not resolved. |
| pocoapoco | pocoapoco | Official address and ground-floor retail supported; unusual T2F notation needs owner confirmation before normalization. |

### Queue B — coordinate/address conflict, relocation, or current pin not safe to carry forward (8)

These records require a manual Google Maps place-pin / storefront check before their coordinates can be used in the migrated dataset.

| Legacy ID | Store | Blocking issue |
|---|---|---|
| jet-set | JET SET KYOTO | Current 4F supported, but legacy vs linked geocoder point differs about 81 m; official search URL exposes no exact pin. |
| vivrant | Vivrant Disc Store | Current Teramachi Ayanokoji Building 4F address supported; legacy vs directory point differs about 154 m. Official map link is a search URL. |
| workshop | WORKSHOP records | Address/3F supported, but current hours and exact building/entrance pin need primary-source confirmation. |
| joes-garage | Joe’s Garage | Address/floor supported by listings but unit/building notation differs; exact active storefront pin needs confirmation. |
| super-milk | SUPER MILK | Confirmed relocation to Koto Building 3F 302; old legacy coordinate is quarantined and no replacement coordinate is assigned. |
| tt-record | T&T Record | KOGA FLAT 201 current listing supported; legacy point and CSIS-warning directory coordinate conflict substantially. |
| davada | DAVADA COFFEE & RECORDS | Current shop/address and vinyl sales supported; candidate map points differ about 102 m. |
| prototype-records | PROTOTYPE RECORDS | Address/floor supported by a business listing, but current official source and exact entrance pin are not established. |

### Queue C — venue eligibility hold (1)

| Legacy ID | Store | Blocking issue |
|---|---|---|
| sirpass | SIRPASS KYOTO | Current public evidence is primarily apparel/fashion; ongoing record sales as a shop are not established. Keep out of the record-store migration until record inventory/sales and the relevant retail location are confirmed. |

### Final readiness count

- Queue A: 15 records — normalized draft-data candidates; still blocked from public migration by exact storefront pin / field-completeness gate.
- Queue B: 8 records — manual location reconciliation required before coordinate use.
- Queue C: 1 record — record-store eligibility not established.
- Fully verified for public migration: 0 / 24 under the strict DATA_MODEL gate.

This 15 / 8 / 1 split is a work-priority classification only. It does not change any record's formal needs_review status and does not imply the 15 Queue A points are entrance-verified.

### Fourteenth-pass gate
1. Prepare normalized draft data first for Queue A, but do not publish it or mark it verified.
2. Resolve Queue B with direct place-pin and storefront/entrance confirmation; never auto-select a coordinate from a generic geocoder or directory.
3. Keep SIRPASS out of the record-store dataset unless current record sales are independently confirmed.
4. Do not change any legacy coordinate in the live Kyoto map during this triage.
5. No store JSON was created, no store record was migrated, no map code or coordinates were changed, main remains unchanged, and no public deployment was made. This is an audit-only update.


## Fifteenth-pass correction — SIRPASS KYOTO record retail eligibility — 2026-12-27

The previous fourteenth-pass classification placed SIRPASS KYOTO in Queue C because the evidence reviewed at that time appeared apparel-led and did not establish ongoing record sales. This was too restrictive. The user has explicitly confirmed that SIRPASS KYOTO sells records. A current Google Business result also classifies it as a record store and describes vinyl records and cassettes, curated music selections, and listening before purchase. The current public shop profile confirms the operating business address as 〒600-8841 京都市下京区朱雀正会町12 and provides current shop updates and contact details.

Sources:
- Current Google Business result: https://www.google.com/maps/search/?api=1&query=SIRPASS+KYOTO
- Current public shop profile and updates: https://www.fashionshops10.com/JP/Kyoto-shi/102422255542992/Sirpass-Kyoto
- Shop online store: https://sirpass-stores.myshopify.com/

### Corrected decision

- Record-store eligibility: **CONFIRMED** for inclusion as a mixed fashion/music retail venue that sells records.
- Venue positioning: retain its fashion/culture identity as descriptive secondary tags; do not treat FASHION or CULTURE as primary music genres.
- Primary genre: still requires editorial classification from the actual record stock; do not infer a single primary genre from the store's fashion identity.
- Address: 〒600-8841 京都市下京区朱雀正会町12.
- Coordinate: legacy value 34.9903, 135.7437 was previously identified as an approximate area/representative point, not a storefront pin. Keep it quarantined until the actual shop entrance/place pin is checked.
- Formal status: needs_review remains until the exact storefront pin and all DATA_MODEL requirements are met.

### Superseding migration-readiness count

This correction supersedes the fourteenth-pass Queue C classification and count:
- Queue A: **16** records — normalized business/address candidates; exact storefront pin and remaining required fields still required.
- Queue B: **8** records — address/coordinate conflict, relocation, or pin reconciliation required.
- Queue C: **0** records — no current venue-eligibility hold remains among these 24 based on the evidence now available.
- Fully verified for public migration: **0 / 24**. SIRPASS's retail eligibility is confirmed, but its entrance coordinate is not.

No store JSON was created, no coordinates or map code were changed, main remains unchanged, and no public deployment was made. This is an audit-only correction.
