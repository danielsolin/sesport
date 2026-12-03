# Activity run report — 2026-12-03

## Run

- Started: `2026-12-03 02:22:20 UTC`.
- Completed: `2026-12-03 03:32:54 UTC`.
- Starting snapshot: 209 visible, unprocessed broadcasts, all dates included.
- Final outcomes: 9 processed, 66 rejected and hidden, 134 unresolved.
- Reconciliation found all 209 snapshot IDs with no state or activity-link mismatches.
- The 134 visible unresolved rows have 117 organization markers; 17 remain unassigned.
- Application data and this report changed. No code, assets, schema, configuration, or
  deployment changed.

## Activities created or updated

All times are Swedish local time. Each processed broadcast is linked, marked processed,
and hidden. Existing activity data and participant links were reused where possible.

### Formula 2

- Existing group `Formel 2, Abu Dhabi`; its activities and participant data were reused.
- `f2d5d9f5-a8aa-43a2-8ac6-6561623d6b60`, 4 Dec, Träning, 08:05–08:55; broadcast
  `b8eae9c9-3f53-6f3b-9033-ee4a0920cd6f`.
- `e54bbdd0-551d-43b0-97b7-3535ee6d9a23`, 4 Dec, Kvalificering, 11:55–12:40;
  broadcast `f9b715cf-21b1-783f-a411-addf6e8afa51`.
- `8cbf8d6d-9b2e-4062-8991-dce107fa2324`, 5 Dec, Sprintlopp, 13:10–14:15;
  broadcast `916d749f-80ed-5e3a-a91c-5f021763d149`.
- Public cards show Dino Beganovic, age 22, Linköpings Motorsällskap, and the Viaplay
  stream. Counts stayed at 3 on 4 Dec and 4 on 5 Dec.

### Beaver Creek Super-G

- Existing activity `f9b52840-11e7-4e2c-8016-fa8beb39b3ce` in group
  `15ac149e-cd1a-4134-b35c-6ae3ca3d7abf`; 5 Dec, 18:20–20:00.
- Linked broadcast `abfbd3bf-271b-283e-8cd9-18e7dacfea6a` (V Sport Vinter).
- The public grouped card shows V Sport Vinter and Viaplay windows. Count stayed at 4.

### World Cup jumping, A Coruña

- Existing activity `2e53315d-7165-4099-9735-55d98cc9884a` in group
  `4bc74e46-d114-40d2-a19b-42ecd93b682c`; 6 Dec, 16:45–19:45.
- Linked broadcast `63acf719-63ae-dd37-a7f5-e28af1cea1ea` (TV4 Sportkanalen).
- The public card shows both TV4 windows and Henrik von Eckermann and Peder Fredricson.
  Count stayed at 5 before the WCC card was added.

### World Champions Cup

- Created group `198067a7-4327-48e4-a40d-a573d156e3ed`, 3–6 Dec, golf.
- All three activities use HBO Max. Exact TV.nu listings:
  3 Dec: https://www.tv.nu/s/p_1643681_20261203
  4 Dec: https://www.tv.nu/s/p_1643668_20261204
  6 Dec: https://www.tv.nu/s/p_1643674_20261206
- Created `b6f90442-01be-48f8-a513-e78993bfcc24`, Dag 1, 3 Dec, 15:30–22:00;
  broadcast `8a50999b-69db-093d-96f9-49c1034502bb`.
- Created `269f4af4-669c-40c2-9ce7-80d4738c5a92`, Dag 2, 4 Dec, 15:30–22:00;
  broadcast `946fa739-043a-5b30-88b5-8f67956735bd`.
- Created `1102c823-92c3-4504-9ac3-df2a09817e58`, Dag 3, 6 Dec, 15:30–17:00;
  broadcast `ce763a5b-ec2e-2431-a048-d8a34cf4a865`.
- Henrik Stenson is active in all three segments. Team roster, event schedule, exact TV.nu
  windows, and direct HBO Max links are saved.
- Updated Stenson’s profile URL to PGA Tour Champions and saved PersonFacts evidence.
  Existing birthdate, club, organization links, and tier_1 priority remain.
- Public counts changed 1→2 on 3 Dec, 3→4 on 4 Dec, and 5→6 on 6 Dec.

### Valencia Marathon

- Created `7bedea57-3696-4a33-8e6e-68d7ba6fd336` in existing group
  `e3acb697-d0da-43fc-aba4-53ae6b824edc` (`Maraton i Valencia`).
- 6 Dec, 08:00–10:45, HBO Max; broadcast
  `79ee97da-259f-4732-8d32-e9fa3b90f481`. The existing Eurosport 2 segment ends at
  11:00, so the two ranges remain separate.
- Copied all eight active Swedish participants. The official entry list, exact TV.nu listing,
  and direct HBO Max link are saved.
- The direct HBO Max URL is saved on the activity. The public grouped card shows both
  ranges, all eight names, ages, clubs, and profiles. Count stayed at 6.
  Stream: https://play.hbomax.com/video/watch/b070dba5-5c1b-51e8-b1cf-4c4e8defb5f1

## Public calendar counts

Counts on `https://sesport.se/?date=YYYY-MM-DD`; grouped cards count once.

| Public date | Before | After | Change | Explanation |
| --- | ---: | ---: | ---: | --- |
| 2026-12-03 | 1 | 2 | +1 | World Champions Cup |
| 2026-12-04 | 3 | 4 | +1 | World Champions Cup; F2 reused a card |
| 2026-12-05 | 4 | 4 | 0 | F2 and Super-G reuse existing cards |
| 2026-12-06 | 5 | 6 | +1 | WCC adds one card; A Coruña and Valencia reuse groups |

The affected public pages were retrieved again after changes. Both Valencia broadcast rows
appear in one grouped card; its public card count did not increase.

## Rejected broadcasts

Every listed ID is hidden, unprocessed, and has no activity link. The initial 65
rejections changed only `hidden_at`. One additional item was rejected after a complete
official OKTAGON card was found; that transaction also changed only `hidden_at`.

### R01 (13)

The complete current UK Championship draw has no Swedish player; the participant-specific
Williams–Wilson broadcast is also outside scope.
IDs:
- `0eacdaff-27b4-a131-a070-c7eeca4803a6`
- `15270dd6-8efa-e43f-93df-e988f23912ef`
- `8009ec1f-b18a-9233-8315-1d26e5f29035`
- `8d08b13f-c639-1c3f-87b1-0756ae1b7f33`
- `b29b6488-312f-d137-a03b-9bcec4677543`
- `bd220b29-58ca-9f37-a0c4-64212bc5363c`
- `5102a441-36df-c733-bc91-b89566ad1611`
- `e2e39564-40d4-1037-8ed7-c203b51bf12d`
- `7eab26c0-37b9-a230-b320-4b7d9162e2f2`
- `1aad5afb-f23a-6c38-adee-60b247b8c060`
- `9f7b162a-6d22-8f38-81f4-3cde85972432`
- `81a4938e-a8ec-6231-bbf6-b2234146adcc`
- `099c0553-2d60-3132-b9b4-cf2920a09575`

### R02 (4)

The complete official 2026 Hero World Challenge field has no Swedish player.
IDs:
- `32ec7984-52e6-cd3a-aea5-cc76f70c819c`
- `9787f36a-7994-093c-b019-27ad553381f4`
- `e006c867-8429-da3b-abd1-60d0b7550c4d`
- `55b9473b-7d20-a835-9205-c52552b005bd`

### R03 (7)

The complete official 2026 Formula 1 driver roster has no Swedish driver.
IDs:
- `4e7e0240-1a47-a731-9cd4-bf589b3f9fc9`
- `fa70cc49-7ab1-fa3e-96a4-a73301d19b47`
- `28a9bbbb-3797-1537-8dc3-31aaa0849f1a`
- `b391d0b8-7132-173e-9845-b5378e5bd7d2`
- `274f266a-5aca-b13e-bbe5-25a1168ae866`
- `727f67d6-5552-0531-9283-9a31cef0abf6`
- `0b3da2d7-81da-ee39-acc0-bbe3f623217e`

### R04 (1)

The complete official UFC Fight Night card has no Swedish fighter.
IDs:
- `5e2832cc-bd26-8c32-89fd-28adaed8c32a`

### R05 (1)

The official complete 13-bout OKTAGON 99 card lists no Swedish fighter. Organization remains
Mixed Martial Arts.
IDs:
- `41b78bc6-f3c6-ce3f-8bfc-be2694b1e044`

### R06 (24)

This is a foreign-team fixture; foreign-team fixtures are outside scope.
IDs:
- `07f715ce-0d8b-5031-af48-4424c1b70dbd`
- `3435b529-cde3-533f-bd07-1ab90dfa35b3`
- `3987fa06-d761-113f-bef6-06c3bdb617e0`
- `c9103560-d261-bd3b-be8c-3db66a3d27ed`
- `a5c74d8d-8b53-093f-b4c5-ebd4e2b92df6`
- `f9287c6a-f145-113e-bebb-59553cf9ba87`
- `1fa025e0-3d1b-d739-8cd3-b2ac3b0bd883`
- `d18c5a91-7c10-1d3f-a5cf-61f1e6a03715`
- `e666143a-1943-e03d-b047-5dda324b7e3a`
- `f8fd3c01-5009-b335-80d5-de6f10901606`
- `8dafb077-8af4-1439-b553-0a0dc9944413`
- `e38a8bb8-60fc-353f-865b-dde0e5677084`
- `a0c63d16-3fa8-583a-beb6-85e2efdfc4a7`
- `ec66e606-02cd-0835-a5ac-63b1ca6e938d`
- `01f91314-5084-d03f-b15a-4fb7d6e03e81`
- `273a948e-cc8e-813b-9c24-b9015a8d5d60`
- `596009b2-f258-2636-8033-1a75458fab24`
- `d7e76a2c-f9a1-ed3d-89d9-ec63def4014a`
- `08b1accf-18d7-7539-88fc-83f8a166ae3e`
- `21a41ddf-4c4e-ef3c-aed3-bc93eb130710`
- `3abc3e6b-ed80-2e31-8f33-c0835e86131e`
- `880fe405-6032-2534-960d-a757dbb334e7`
- `aecba278-200b-9935-948b-676b577af679`
- `bd98877e-2e3f-dd3e-9ace-2941d4481956`

### R07 (8)

This is a generic studio, recap, highlight, or unidentified placeholder listing.
IDs:
- `c0df7633-84e4-3835-a856-ef74c4ff34b6`
- `80bc4152-b194-5239-8fa0-8fc928ad57ba`
- `46073b35-f9a5-693c-b4bd-033a977f3020`
- `0b260759-0041-803d-a113-dfb922b91b20`
- `9aa0714d-f82a-a83d-9891-f89161f7b57d`
- `7119969f-6289-fd37-944b-86450cade0e4`
- `a54810c1-f18e-0337-bdd5-84b2ec3b41db`
- `dd6ef1d0-9c46-2d31-98f0-20834e37980b`

### R08 (3)

This is a domestic Swedish competition, outside this import scope.
IDs:
- `3933f806-06d6-4436-9be0-0dee777074bf`
- `2c0de385-a951-6e30-8f52-161b12746c53`
- `64dd23ae-82ef-293c-9ba6-01c08a614056`

### R09 (4)

The official complete eight-player Next Gen ATP Finals field has no Swede.
IDs:
- `29f42d12-fc23-fd31-b31d-b40c1a766cf8`
- `64134a80-5db5-0b39-810f-34f0d2c92678`
- `1a7ca723-7b73-cc3f-b9de-5e7797994ddb`
- `4bde2f80-ee81-2c31-a8a9-21d52d29efc1`

### R10 (1)

UCI Gala is a standalone awards ceremony, not a competition.
IDs:
- `ad0cb074-febf-623a-9fea-28c3041a4ef1`

Evidence links for the competition-specific findings:

- F1: [official driver roster](https://www.formula1.com/en/drivers).
- Hero World Challenge: PGA Tour 2026 field.
  https://www.pgatour.com/tournaments/2026/hero-world-challenge/R2026478/field
- Next Gen ATP Finals: official field.
  https://www.nextgenatpfinals.com/en/news/next-gen-atp-finals-2026-history-draw-schedule
- UFC: [official event card](https://www.ufc.com/event/ufc-fight-night-december-05-2026).
- OKTAGON 99: [official card](https://oktagonmma.com/en/events/oktagon-99-dortmund/).
- UK Championship: the current complete draw was checked in Sky Sports;
  [WPBSA event page](https://www.wpbsa.com/events/uk-championship-2026/).
- UCI Gala: official press release.
https://www.uci.org/pressrelease/2026-uci-cycling-gala-partners-revealed/3s6xkZcmFmBJbsE497WgYr

## Unresolved broadcasts

All 134 IDs below remain visible and unprocessed. Each group gives the reason and the
organization set on the broadcasts, or states that no organization was established.

### U01

Current Golf Australia first- and second-round lists confirm Christofer Blomstrand, Adam
Wallin, and Sebastian Söderberg. DP World Tour confirms the general world-feed times, but
the imported listings do not identify whether the featured coverage follows their groups.
Later-round entries depend on cuts.
Organization: DP World Tour.
IDs:
- `04fa35d3-62b5-5c3e-aa28-5f02d6df5fa4`
- `1aedbef2-b6ae-e530-bcef-001fc56c8ebe`
- `3345ca0e-22d6-ae3f-bd91-9f2d34feace4`
- `0bee6724-6134-dc38-ae98-7ef63fae5e67`
- `367ab5d3-3497-9732-8167-cf9680023e9f`
- `7241f139-e8c2-aa32-8d26-e800d172b505`
- `07afe8ea-8411-f53b-86f1-412f1e8959b8`
- `5f3ad90a-2eff-e93a-ab11-33737cf6e081`
- `6bc051d7-8329-b13b-b43c-a6f0e90c9627`
- `f2d668b9-d8e0-283b-9c37-58e259292293`
- `837281a1-079d-3c36-9c98-2e45fb66662f`
- `7ef30fd4-5894-5633-9f0d-498c01d835a3`
- `c608dde9-fac6-ec3b-bc23-b898d4c89452`
- `f91abc30-f81a-453c-860a-2d6b3f880469`
- `dd38eddb-1164-6233-9b62-4f47ccc8e6c8`
- `6b978d7f-b230-8838-9c72-4e1815ff6e57`
- `b7aeb496-d1af-d93e-82c4-49272e8a3c11`
- `a7891a87-2db8-5f3f-995b-5ed645eb4bbe`

### U02

Official field and a third-party Swedish player listing conflict; no complete official
field.
Organization: DP World Tour.
IDs:
- `1622d98e-0a79-863d-9fd9-d4d3cd8e746b`
- `1db143b5-f403-dd3b-9107-8fce685025aa`
- `7797f90f-f62b-983e-bc5e-bcd4b6d01714`
- `47856f26-85e7-e23c-9076-a1332023583a`
- `d79954c2-0f22-c431-b915-46858314d571`
- `6895044d-c2fb-6030-9e26-6ed6f68f5817`
- `e3e2adb5-fdc5-8732-ae32-ad32664d1e5b`
- `79f8bf7f-bf05-0533-9ad8-a529c863457c`
- `9ac9a76e-a2cd-203c-b97b-f29809fd7e88`

### U03

The official field and a third-party Swedish-player listing conflict; no complete official
field was confirmed.
Organization: DP World Tour.
IDs:
- `2b0e47e8-247b-5531-9295-56b697fe04e4`
- `c96c8cc4-067b-5934-b2b7-79fa413c249a`

### U04

The Swedish squad is official; finalists for the future session are unknown.
Organization: Swimming.
IDs:
- `5f68e120-7705-b03b-b7f7-35bfa2309a80`
- `bab9aaff-96e8-1f36-a88a-38312b9697e9`
- `1b75d02c-60f5-4f30-83ed-abfb65e687dc`
- `518ce780-c044-683a-9922-68123aff3ae3`
- `f72283df-dc40-c83b-913f-b4773e2e5a12`
- `8d1505c8-d348-a036-804f-d210e1398321`
- `fd544a73-6e0a-1d38-a56c-d3071d70eaa5`

### U05

Swedish squad is official; finalists for the future session are unknown.
Organization: Swimming.
IDs:
- `e417d883-2b40-2d3f-8e53-3a433f4c3ba3`
- `05435b9e-b37d-d337-8ea2-a3f3e85ceba8`
- `3ce8078a-f671-1339-9b94-c8a58bf46124`
- `c57a13e8-dc39-5f32-a6f7-12cf4c345340`

### U06

Official WST schedule places the Scottish Open on 14–20 December, while this listing is
dated 3 December; the event mapping conflicts.
Organization: World Snooker Tour.
IDs:
- `a81e4d5e-ac9b-323d-9acc-734e6a6a4b24`

### U07

Team Sweden is confirmed, but the official racing schedule and segment lineup are
incomplete.
Organization: Sailing.
IDs:
- `b9c5472f-e5ef-6b3f-adfa-4e42106d662f`
- `bd8800f7-55cf-8d32-8e94-46284550309f`
- `18ad4ef5-d58e-5739-98ab-869dbfd47256`

### U08

FEI event entry list is incomplete; class start lists do not identify all Swedish starters.
Organization: Equestrian.
IDs:
- `32f5fd2f-982b-8838-b7eb-8670cd5e03b8`
- `5b7e414f-9102-a231-b778-ba7da24325e1`
- `e234021b-1888-da39-a488-43b5490bdd81`
- `25bbf827-d987-2737-b4c3-f8f54d6eed9d`
- `5b798293-dce9-9235-ac3a-0a0d001f131b`
- `98d195a9-1af4-833a-b93f-a0f1080c051b`

### U09

The listing does not identify which Innsbruck World Cup event is shown; event and Swedish
participation are unverified.
Organization: not established.
IDs:
- `52333c63-4951-403b-afce-f758aa23c9d6`
- `9bdc2cfa-3f2c-833c-adf8-ce0aee5cb4ff`
- `4371fcc8-1ae1-463e-9104-450703fa42cc`

### U10

FIS Trondheim start list and official Swedish selection are not published.
Organization: Längdlandslaget.
IDs:
- `dcee3081-e279-e136-89f6-682ebd43f3ef`
- `aebdb1d1-3a04-3233-84d8-f838e79770c1`
- `e34cc94b-ce5d-ff3d-8ccb-5703d500325c`
- `15b64b2e-52d8-9632-bd02-49d5f7ad7e0d`
- `5cdd4947-80ba-d33b-8986-6d4c0e435b7c`
- `2da07391-daa3-943b-9290-10dcc6d0d543`
- `b2c0f661-c478-4030-b83a-a7a4cba08cb3`

### U11

FIS schedule and the Swedish squad are known, but the race start list is not confirmed.
Organization: Längdlandslaget.
IDs:
- `8de057a0-1353-143a-9208-0d74aa8e98b1`
- `544ccd74-064f-d232-a2c1-72ebcdf4d544`
- `078e84cb-c918-293a-859e-b363b1aed382`
- `8fce2755-9d70-f834-bcf0-5a219897d583`
- `d77dcbf7-e9c9-193e-957c-f3c8541890b3`
- `00185367-9152-9731-9011-678cc64db436`
- `8d2b40e5-e746-e03d-b81b-b45f9030c61b`
- `296f9e8d-8034-6335-aa1b-fea0471987f1`
- `dba2fdd6-6b6d-3131-b9ca-68504a4ee5c4`

### U12

The official Nedbank field page does not expose a complete 2026 entry list. Secondary
tee-time reports name Swedish players, so participation needs authoritative confirmation.
Organization: DP World Tour.
IDs:
- `8e5ad6f0-d7e9-3734-a390-148cfcc7856b`
- `cdf3bfe7-a172-ee38-a983-5a533a284e55`

### U13

FIS event is confirmed; Swedish entries are unconfirmed.
Organization: not established.
IDs:
- `75ffaa99-02ac-ff31-9d55-3fc3085ebabf`
- `859a5f1d-5fcd-4e3c-9d18-51831f1ff2a3`
- `c09b9389-dbe9-083f-a3a2-4d2d69e78f97`
- `fbeebe4b-c099-1f3a-b116-bf7d6e93ce10`

### U14

IBU start list is not announced; the current Swedish roster does not confirm entries.
Organization: Skidskyttelandslaget.
IDs:
- `2d894f6c-5ea3-ed35-a40a-3a1ff1a454c3`
- `ce2763c5-237c-7933-8c72-e2dcdecd550c`
- `2d04174b-753e-6934-99fc-f0afa2fa6366`
- `cd7d4bfe-970d-403c-ae33-707d6b7eb87e`
- `7a1a9e42-69b2-f338-94d8-d155013d5b0a`
- `b8dc894a-6c66-1b30-8c6e-c794d06fc189`
- `843faaa6-2ee6-373b-9328-a9bf37387f0b`
- `8b19665f-68e4-743c-b5dc-27133a0a7ab8`

### U15

The Swedish team is selected, but the IBU start list is not announced.
Organization: Skidskyttelandslaget.
IDs:
- `cfa4df4b-0be2-763c-b27f-ac4a2acd6c80`
- `e73aae7e-b1f1-223c-b726-9ec5e327edd3`
- `22233999-eda1-4138-a2ab-88663efb70f0`
- `06839da7-5ab2-3e35-b217-84a5a9e944d1`

### U16

FIS event is confirmed; Swedish entries are unconfirmed.
Organization: Längdlandslaget.
IDs:
- `be4d4253-3016-f831-8eb4-8f4d41b85c1a`
- `e0518db8-f05e-f03d-9454-7084fff1e1b3`
- `330cc8a7-e83c-4d34-9ad8-dad239521b03`
- `47a73e7d-2932-e934-b3e6-895b8430cd0a`

### U17

Official WST schedule places the Scottish Open on 14–20 December, while this listing is
dated 4 December; the event mapping conflicts.
Organization: World Snooker Tour.
IDs:
- `bdd32419-3f46-d530-a245-6ca4794cb751`

### U18

The generic Snooker listing does not identify a competition or session.
Organization: World Snooker Tour.
IDs:
- `c86e4fa5-258b-ea39-afc9-308b2ba46085`

### U19

Complete official participant list for the broadcast class is unavailable.
Organization: Equestrian.
IDs:
- `a76af36f-c48b-103f-b799-bd3fb1a93031`

### U20

FIS event is confirmed; Swedish event entries are unconfirmed.
Organization: Backhoppningslandslaget.
IDs:
- `8b093ef1-64e9-d634-b2e1-37d30bca643f`
- `a887cf11-befe-e732-b9a5-772767822d5a`
- `fab20069-aa39-053b-8043-76e3e7db52e8`
- `c678fea9-3830-0a34-96a6-7ea6143a3f26`
- `84b15c47-0c7f-2535-9cf4-e7ac4a01c0b7`
- `b4f14092-f642-b538-a834-e2cc1a1b3e63`

### U21

ISU event is confirmed; Swedish entries are unconfirmed.
Organization: not established.
IDs:
- `4ef451c1-d492-b734-9a41-07f7c73203b5`
- `5df03b11-82de-0a33-9a56-d70f250de948`
- `de60daef-4b60-663f-81dd-af04c52ae62c`
- `b83621ec-1c40-e23c-94f1-5e759a00dff9`
- `87eecd50-2ed4-6230-9681-f48f9215d02d`

### U22

FIS event is confirmed; Swedish entries are unconfirmed.
Organization: Snowboardlandslaget.
IDs:
- `edbedbc3-4e3c-9c31-824a-f806af069efa`
- `815153a8-7905-fc37-908e-e30aa1083fe9`
- `942de0d1-eb9d-d535-8db3-c7df5a79cf31`

### U23

FIS event is confirmed; Swedish entries are unconfirmed.
Organization: Freeskilandslaget.
IDs:
- `8e54b013-3930-563c-96cf-187355d0670a`

### U24

The Swedish squad is known, but finalists for this future World Aquatics session are not yet
confirmed.
Organization: Swimming.
IDs:
- `16bd3047-a5a3-e03d-b087-cabb752507f2`

### U25

Official WST schedule places the Scottish Open on 14–20 December, while this listing is
dated 5 December; the event mapping conflicts.
Organization: World Snooker Tour.
IDs:
- `d52800af-efde-2636-b553-9946ef0c1073`

### U26

FEI start list has no confirmed participant entries yet.
Organization: Equestrian.
IDs:
- `0af73a0b-1dbc-3333-8711-00c1996e8713`

### U27

The Swedish players are confirmed for rounds 1–2, but the cut and final-round entry are not
known.
Organization: DP World Tour.
IDs:
- `51363dc1-1cb1-4a32-b341-d85da066fee4`

### U28

The official event schedule conflicts with the broadcast date.
Organization: not established.
IDs:
- `527702d0-b44a-0b3b-bdf8-37b5f51310f4`

### U29

IBU start list is not announced; the current Swedish relay roster is unconfirmed.
Organization: Skidskyttelandslaget.
IDs:
- `2890bf45-7653-4636-87ff-cef0ecab382e`
- `3bc39bbf-cf38-d132-901f-6d1e0de04514`
- `abc9b2ca-dd1c-1c38-862b-ab78ba131fe7`
- `cf5fc873-8653-783d-a811-537e3c3fcb9e`

### U30

The Swedish team is selected, but the relay lineup is not announced.
Organization: Skidskyttelandslaget.
IDs:
- `4e7a693c-2d43-b13d-bd31-472e98536051`
- `f7043f4b-11b9-2934-b8ff-d0938ff89eba`

### U31

Complete official start list has not been published.
Organization: Cycling.
IDs:
- `d92034ec-28af-af3e-ac10-8312d2f0bea9`
- `06e7159a-c4aa-e835-b56a-c6d61e7cd8cb`

### U32

The Superprestige event date is confirmed, but an official start list is not yet available.
Organization: Cycling.
IDs:
- `1db931bd-989f-183a-9b05-33189731616a`

### U33

Official WST schedule places the Scottish Open on 14–20 December, while this listing is
dated 6 December; the event mapping conflicts.
Organization: World Snooker Tour.
IDs:
- `8ce2b0db-839a-3938-9b27-e01cf1de0e5a`

### U34

FEI event entry list is incomplete; the Grand Prix start list is unavailable.
Organization: Equestrian.
IDs:
- `9a47535c-2097-d830-9d12-f038e037b507`

### U35

The listing names Sweden but the fixture, team, opponent, and competition remain TBA.
Organization: not established.
IDs:
- `63a7711d-a8f9-0a3c-b928-deb0cf80361c`
- `99a43b28-0813-4134-9007-4a23d3cf0837`

### U36

SVT confirms this WTT session, but no official order of play confirms Truls Möregårdh in it.
Organization: Table Tennis.
IDs:
- `2b088b4f-035f-b137-9612-a7dbfd5f7609`
- `ce546059-78c9-0737-b437-685110e903e9`

### U37

The Shoot Out dates are confirmed, but the complete official draw and Swedish entries are
not yet available.
Organization: World Snooker Tour.
IDs:
- `5910881e-17e9-1d32-8c82-fe9ce895e7c9`
- `2177debe-3262-6f3a-9a3e-275d71541b00`

### U38

Official WST schedule places the Scottish Open on 14–20 December, while this listing is
dated 9 December; the event mapping conflicts.
Organization: World Snooker Tour.
IDs:
- `c4adfa7f-3224-e63e-a8b2-1c4f5068f28a`

### U39

The listing is only a placeholder for a future Sweden football broadcast; the match is not
identified.
Organization: not established.
IDs:
- `518be7a4-4ef1-8a39-82d7-d2ceb5daa2f3`
- `891c5b3c-0e8d-6430-b414-f2fa8908a63f`

## Organization markers added

Step 2 added 15 known organization markers to otherwise unresolved broadcasts:

### World Snooker Tour (8)
- `a81e4d5e-ac9b-323d-9acc-734e6a6a4b24`
- `bdd32419-3f46-d530-a245-6ca4794cb751`
- `c86e4fa5-258b-ea39-afc9-308b2ba46085`
- `d52800af-efde-2636-b553-9946ef0c1073`
- `8ce2b0db-839a-3938-9b27-e01cf1de0e5a`
- `5910881e-17e9-1d32-8c82-fe9ce895e7c9`
- `c4adfa7f-3224-e63e-a8b2-1c4f5068f28a`
- `2177debe-3262-6f3a-9a3e-275d71541b00`

### DP World Tour (3)
- `8e5ad6f0-d7e9-3734-a390-148cfcc7856b`
- `cdf3bfe7-a172-ee38-a983-5a533a284e55`
- `51363dc1-1cb1-4a32-b341-d85da066fee4`

### Swimming (1)
- `16bd3047-a5a3-e03d-b087-cabb752507f2`

### Cycling (1)
- `1db931bd-989f-183a-9b05-33189731616a`

### Table Tennis (2)
- `2b088b4f-035f-b137-9612-a7dbfd5f7609`
- `ce546059-78c9-0737-b437-685110e903e9`

## Prior unresolved IDs absent from this snapshot

These six IDs were not visible in the starting snapshot and received no changes:

- `6025e3c1-924b-763a-9d25-77cdd83519e5`
- `6b336fc0-c818-b33a-b2f1-04ac282b1468`
- `7270e3a3-ea48-a731-8ea2-8b1a0c8151d3`
- `9019fd9c-ead1-133c-94eb-6d65b958dd97`
- `a84aa24d-4419-e63a-9481-7954921652ca`
- `b9832ba0-1f62-003f-9717-f54325169698`

## Dashboard and remaining attention

- Authenticated `https://sesport.se/Admin/Dashboard` using `Admin__Password` from `.env`.
- Dashboard result: one activity issue and no open todos.
- `Dag 1` (`b6f90442-01be-48f8-a513-e78993bfcc24`) is flagged for a missing participant
  start time. The official WCC sources give event and broadcast windows, not Stenson’s
  pairing or tee time: [WCC schedule](https://worldchampionscup.com/broadcast-schedule/).
- [TVMatchen](https://www.tvmatchen.nu/sport/golf/world-champions-cup-2026/) also reports
  that Stenson’s start time and playing partner are not confirmed. No unsupported time was
  added; this remains unresolved for a later update.

## Current research sources

- World Champions Cup roster and format:
  [team list](https://worldchampionscup.com/2026-teams/) and
  [format](https://worldchampionscup.com/how-it-works/).
- World Champions Cup broadcast schedule:
  https://worldchampionscup.com/broadcast-schedule/
- Stenson profile:
  https://www.pgatour.com/pgatour-champions/player/21528/henrik-stenson
- Australian Open first-round list:
  https://www.golfaustralia.com.au/news/australian-open-first-round-tee-times-630780
- Australian Open second-round list:
  https://www.golfaustralia.com.au/news/australian-open-second-round-tee-times-630845
- DP World Tour broadcast schedule:
  https://www.europeantour.com/dpworld-tour/volvo-china-open-2026/tv-schedule
- Valencia TV.nu listing:
  https://www.tv.nu/s/e_5007195_20261206
- Valencia official elite entry list:
  https://www.valenciaciudaddelrunning.com/en/listado-atletas-entry-list-del-maraton-valencia-2026/
- HBO Max official sports release:
  https://press-spain.max.com/post/destacados-de-hbo-max-deportes-del-2-al-9-de-diciembre
- WTT: SVT 2026 broadcast schedule:
  https://www.svt.se/sport/bordtennis/sa-sander-svt-bordtennis-2026

No automated tests or builds were run; no source code changed. `git diff --check` and the
100-character line limit are checked before commit.
