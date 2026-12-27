# TOKYO — First Store Research Candidates

Status: research shortlist only. These entries are **not live map pins**.
Checked: 2026-12-27

## Publication rule

Store identity and street address can be supported by the sources below, but exact storefront entrance coordinates have not yet been independently checked against the map. Therefore every candidate remains `needs_review`; do not publish a pin or mark the Tokyo city map live until the entrance-level coordinate is verified.

## Candidate shortlist

| Store | Area | Verified address | Editorial fit | Map status |
|---|---|---|---|---|
| BIG LOVE RECORDS | Jingumae / Harajuku, Shibuya | 3F-A, 2-31-3 Jingumae, Shibuya-ku, Tokyo 150-0001, Japan | Independent shop; curated new imports and Japan Editions. Genre mapping pending; do not force into one official genre. | needs_review — entrance pin pending |
| Face Records SHIBUYA | Udagawacho, Shibuya | Shin-Tokyo Building 301, 10-2 Udagawacho, Shibuya-ku, Tokyo 150-0042, Japan | Used records; official store describes jazz and soul originals through Japanese music. Candidate primary genres: JAZZ, SOUL; confirm full taxonomy before publishing. | needs_review — entrance pin pending |
| Flash Disc Ranch | Kitazawa / Shimokitazawa, Setagaya | Misuzu Building 2F, 2-12-16 Kitazawa, Setagaya-ku, Tokyo 155-0031, Japan | Used imported LPs and 7-inch singles; broad digging destination. Genre mapping pending. | needs_review — entrance pin pending |
| OH! GOD | Yutenji, Meguro | Yutenji Santa Building 201, 2-15-17 Yutenji, Meguro-ku, Tokyo 153-0052, Japan | Curated used records and domestic new releases. Officially lists SOUL, JAZZ, ROCK and related styles. | needs_review — entrance pin pending |
| Uptown Records Tokyo | Koenjikita, Suginami | Fudeno Building 402, 3-8-12 Koenjikita, Suginami-ku, Tokyo 166-0002, Japan | Experimental, synth, avant-garde, post-punk and Chinese underground music. Keep styles as secondary tags pending official-genre mapping. | needs_review — entrance pin pending |
| Kankyo Records | Kamiuma, Setagaya | Royal Arc Garden #107, 1-35-13 Kamiuma, Setagaya-ku, Tokyo 154-0011, Japan | Ambient-focused record, CD and cassette shop with a listening-space / design concept. AMBIENT remains a secondary tag. | needs_review — entrance pin pending |
| Taiyo Records & Delicatessen | Akagishita-machi, Shinjuku | 10-10 Akagishita-machi, Shinjuku-ku, Tokyo, Japan | Brazilian and Argentine music focus; Latin / Brazilian styles remain secondary tags unless mapped to an official primary genre. | needs_review — entrance pin pending |

## Source register

1. BIG LOVE RECORDS — official shop / address / hours: https://bigloverecords.jp/pages/about
2. Face Records — official store contact page / Shibuya address and access: https://www.facerecords.com/shop/contact_us.php/fsid/58119c2cc8de4461ba3abbcd278e7446
3. Flash Disc Ranch — shop contact / address / access instructions: https://cdsoftcase.com/en/contact/index.html
4. OH! GOD — official site / shop description and address: https://ohgod.jp/
5. Uptown Records — official store information: https://uptown-records.com/pages/about-uptown-records-tokyo-shanghai
6. Kankyo Records — official shop profile / address and listening concept: https://kankyorecords.com/?mode=f1
7. Taiyo Records — store profile / address and specialty: https://ellarecords.jp/en/blogs/record-store-map/taiyo-record

## Next verification steps

- Check each exact storefront entrance in Google Maps, not only the building or neighborhood.
- Record latitude / longitude, coordinate source, and precision for each approved pin.
- Confirm each store's current operating status and official social link immediately before launch.
- Apply the official nine-genre taxonomy only where the shop's own evidence supports it; retain other styles as secondary tags.
- Only after this review, create `world/data/stores/tokyo.json` and change Tokyo from Coming Soon to Live.


## Coordinate verification pass — 2026-12-27

This pass found public map-coordinate evidence for two candidate locations. Neither coordinate is approved as an entrance-level pin yet: both identify a mapped place/building point, and the shop's exact stairway/door or floor access must be checked visually before publication.

| Store | Candidate map coordinate | Evidence | Precision / status |
|---|---:|---|---|
| Flash Disc Ranch | 35.66068, 139.66838 | OpenStreetMap place record surfaced through Mapcarta; official shop directions confirm Misuzu Building 2F and the stairway between the game shop entrance and window. | Building/place point only; entrance alignment not independently confirmed. needs_review. |
| Kankyo Records | 35.639014, 139.670982 | Official Kankyo site confirms Royal Arc Garden #107; a published Google Maps URL in TURN Tokyo's profile resolves to these coordinates. | Map point/building location; #107 unit entrance not confirmed. needs_review. |

### Remaining five

- BIG LOVE RECORDS — exact street address and 3F-A unit confirmed on the official shop page; no reliable entrance coordinate extracted in this pass.
- Face Records SHIBUYA — official address confirms Shin-Tokyo Building 301; no reliable entrance coordinate extracted in this pass.
- OH! GOD — current business listing confirms Yutenji Santa Building 201; no reliable entrance coordinate extracted in this pass. The current Yutenji location is a 2026 move and should not be confused with the former Harajuku shop.
- Uptown Record Store — current listing confirms Fudeno Building 402; no reliable entrance coordinate extracted in this pass.
- Taiyo Records — current official/authoritative evidence for the previously recorded address was not located in this pass. Keep off-map until the address itself is reconfirmed.

### Decision

No coordinates from this pass are promoted to `verified`. Do not create public Tokyo pins yet. For multi-floor stores, the map marker should represent the correct building entrance at street level, while the record detail should specify the floor / unit. Confirming the exact entrance requires a visual Google Maps / Street View check or a user-provided pin screenshot, not address geocoding alone.

### Sources checked

- Flash Disc Ranch official directions: https://cdsoftcase.com/en/contact/index.html
- Flash Disc Ranch mapped point (OpenStreetMap): https://mapcarta.com/N3610234894
- Kankyo Records official access / unit address: https://kankyorecords.com/?mode=f1&tid=2
- Kankyo Records Google Maps coordinate link published by TURN Tokyo: https://turntokyo.com/tv/%E3%80%90dig-it-vol-1%E3%80%91%E9%9F%B3%E3%81%A8%E7%A9%BA%E9%96%93%E3%82%92%E6%8F%90%E6%A1%88%E3%81%99%E3%82%8B%E3%83%AC%E3%82%B3%E3%83%BC%E3%83%89%E3%82%B7%E3%83%A7%E3%83%83%E3%83%97%E3%80%90kankyo/
- BIG LOVE RECORDS official visit page: https://bigloverecords.jp/pages/about
- Face Records official Shibuya contact page: https://www.facerecords.com/shop/contact_us.php/fsid/43c39a93055bd68ae9b6d84742749dea
- OH! GOD official site: https://ohgod.jp/
- Uptown Records official information: https://uptown-records.com/pages/about-uptown-records-tokyo-shanghai
