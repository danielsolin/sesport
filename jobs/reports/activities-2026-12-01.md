# Activity Import Run Report — 2026-12-01

## Run summary

- Started at `2026-12-01 00:22:34 UTC` against the local `sesport` database.
- Snapshot: 100 visible, unprocessed broadcasts dated 1–6 December 2026.
- The starting snapshot had no activity-broadcast links.
- Final outcomes: 1 rejected and hidden; 99 unresolved, visible, and unprocessed.
- Database audit found all 100 starting IDs, no processed records, and no activity links.
- No activity, group, participant, source, or stream records were changed.
- No code, assets, schema, configuration, or deployment were changed.

## Rejection and organization markers

- Rejected and hid `64fa6df6-fd05-8d36-b3e0-990e5390d5a8`: a Danish cup fixture
  between Nykøbing FC and Brøndby IF, neither a Swedish club nor a national team.
  The official Brøndby notice and DBU fixture confirm the competition and matchup.
- Added organization markers to five new unresolved broadcasts:
  - Swimming: `6025e3c1-924b-763a-9d25-77cdd83519e5`.
  - World Snooker Tour: `b9832ba0-1f62-003f-9717-f54325169698`,
    `7270e3a3-ea48-a731-8ea2-8b1a0c8151d3`.
  - DP World Tour: `3345ca0e-22d6-ae3f-bd91-9f2d34feace4`,
    `367ab5d3-3497-9732-8167-cf9680023e9f`.
- Kept the 6 Dec EM qualifying draw unassigned because its competition is not
  established. It is the one unreviewed broadcast on the dashboard.

## New evidence and unresolved events

- Beaver Creek: the Swedish Ski Federation's 23 Nov selection confirms Felix Monsén
  for downhill and Super-G and William Hansson and Fabian Ax Swartz for giant slalom.
  TV.nu schedule listings conflict with the imported local windows; no segment has a
  reliable broadcast time mapping. No activities were created.
- Australian Open: Golf Australia's official R1/R2 order of play confirms Tobias
  Jonsson in both rounds. TV.nu schedule views disagree on a start time, and none of
  the feeds confirms player-following coverage. Later-round entry lists depend on cuts
  and were not available. No activities were created.
- Swimming: the official Swedish squad confirms entries at the short-course Worlds;
  the finalists in each daily session remain unknown.
- Snooker: WPBSA confirms the UK Championship draw took place, but the full official
  draw and broadcast session mapping could not be retrieved. Swedish entries remain
  unconfirmed.
- The 94 IDs still present from 30 Nov retain their previous source-backed reasons,
  unless new facts above updated them. See the [30 Nov report](activities-2026-11-30.md).
  These include the Champions Hockey League, sailing, handball, equestrian, biathlon,
  cross-country, cycling, and Nedbank.

## Research sources

The Danish Cup matchup is listed by Brøndby IF and DBU:
https://brondby.com/nyheder/herrer/2026/november/pokalkamp-mod-nykobing-fc-er-fastlagt
https://www.dbu.dk/resultater/pulje/508655/kampprogramFuld

World Aquatics' event page and Svensk Simidrott's official sources were checked:
https://www.worldaquatics.com/competitions/5052/world-aquatics-swimming-championships-25m-2026
Svensk Simidrott, “Landslagstrupp för VM 2026” (10 Nov 2026) and “VM i Peking”
(30 Nov 2026), published at svensksimidrott.se.

The Ski Federation notice was titled “Svenska landslaget till alpina världscupen i
Nordamerika” (23 Nov 2026), published on vasterbotten.skidor.com. TV.nu category and
direct event listings were compared:
https://www.tv.nu/sport/vintersport
https://www.tv.nu/s/p_1642467_20261204

Golf Australia's official Round 1/2 order of play and TV.nu schedule listings:
https://static.golf.com.au/clubs/1000/uploads/resources/r1-r2-order-of-play.pdf
https://www.tv.nu/sport/golf
https://www.tv.nu/sport/golf?datum=tisdag

WPBSA's event guide and World Snooker Tour pages were checked:
https://www.wpbsa.com/how-to-watch-the-leasing-options-uk-championship/
https://www.wst.tv/ukchampionship/

The EHF schedule, Sweden page, and TV.nu listing conflict on Sweden–Slovakia:
https://ehfeuro.eurohandball.com/news/en/womens-ehf-euro-2026-when-and-where-are-the-games/
https://ehfeuro.eurohandball.com/women/2026/teams/details/5EJiBmtSPlHgNU2Q-UbSAA/Sweden/
https://www.tv.nu/sport/handboll

The SSL Gold Cup's schedule, Swedish roster, and race page were compared:
https://usa.sslgoldcup.com/schedule/
https://copadomundodavela.com/nations/sweden
https://copadomundodavela.com/racing/18-finals-group-c-race-1-0

The FEI Stockholm page and IBU start lists were checked:
https://www.fei.org/events/2026_CI_0070/Stockholm
https://www.biathlonworld.com/startlist/BT2627SWRLCP02SWSP
https://www.biathlonworld.com/startlist/BT2627SWRLCP02SMPU

The FIS Trondheim 2026/27 competition attachment was checked on fis-ski.com
(attachment `1ac44067-5b46-4b36-bb3d-728c4c613f81`). The Superprestige calendar
confirms the Ruddervoorde date and race schedule:
https://www.superprestigecyclocross.be/nl/kalender/2026-2027/ruddervoorde

## Activity and public verification

No event had both confirmed Swedish participation and a reliable mapped broadcast
segment. No activity was created or changed, so activity-level checks in Steps 5–6 were
not applicable. The hosted schedule pages were checked after the broadcast updates;
activity cards were unchanged.

| Public date | Cards before | Cards after | Change |
| --- | ---: | ---: | ---: |
| 2026-12-01 | 1 | 1 | 0 |
| 2026-12-02 | 0 | 0 | 0 |
| 2026-12-03 | 0 | 0 | 0 |
| 2026-12-04 | 2 | 2 | 0 |
| 2026-12-05 | 3 | 3 | 0 |
| 2026-12-06 | 2 | 2 | 0 |

Grouped cards are counted once. The date navigation's higher numbers count Swedish
participants, not activity cards.

The authenticated dashboard reported no upcoming activity issues and no open todos.
It showed one unreviewed broadcast on 6 Dec, the unassigned draw above. No dashboard
data correction was supported by the available evidence.

## Final broadcast outcomes

700d1933-d753-fd31-ad6e-8858a1f8a550 — Unresolved: Swedish entries are confirmed, but finalists for
  each future session are unknown. Organization: Swimming.

766c2d6a-4df5-673d-9a0c-31ad25620e3a — Unresolved: Swedish entries are confirmed, but finalists for
  each future session are unknown. Organization: Swimming.

e9c916cd-76d6-7635-9bc2-ee6d4f398ec6 — Unresolved: Swedish entries are confirmed, but finalists for
  each future session are unknown. Organization: Swimming.

42703a77-48dc-b83c-9978-cd75a8fb099b — Unresolved: WPBSA confirms the draw was held, but the
  complete official draw and session mapping are unavailable; Swedish entry is unconfirmed.
  Organization: World Snooker Tour.

72473098-c1e2-f33b-b488-15492a0e78a2 — Unresolved: Swedish club is confirmed; complete matchday
  player lineups are unavailable. Organization: Frölunda HC.

0c2fd5da-5c0e-c830-a878-9c59adc93cb7 — Unresolved: Swedish club is confirmed; complete matchday
  player lineups are unavailable. Organization: Frölunda HC.

43805073-7a20-4e39-9437-0dd5a8278a28 — Unresolved: Swedish club is confirmed; complete matchday
  player lineups are unavailable. Organization: Frölunda HC.

64fa6df6-fd05-8d36-b3e0-990e5390d5a8 — Rejected and hidden: Danish domestic cup fixture between two
  Danish clubs; not in scope. Sources: Brøndby IF and DBU.

c4e8b289-78dc-d431-bbd9-11dcde5c113f — Unresolved: Swedish club is confirmed; complete matchday
  player lineups are unavailable. Organization: Skellefteå AIK.

f19bdd1b-3623-a534-953b-ab0fdda83976 — Unresolved: Swedish club is confirmed; complete matchday
  player lineups are unavailable. Organization: Skellefteå AIK.

795a00e8-9af8-373c-bdd1-8e77f8fa9ade — Unresolved: WPBSA confirms the draw was held, but the
  complete official draw and session mapping are unavailable; Swedish entry is unconfirmed.
  Organization: World Snooker Tour.

a84aa24d-4419-e63a-9481-7954921652ca — Unresolved: Swedish entries are confirmed, but finalists for
  each future session are unknown. Organization: Swimming.

6025e3c1-924b-763a-9d25-77cdd83519e5 — Unresolved: Swedish squad entries are confirmed, but
  finalists for this session are unknown. Organization: Swimming.

6b336fc0-c818-b33a-b2f1-04ac282b1468 — Unresolved: Swedish entries are confirmed, but finalists for
  each future session are unknown. Organization: Swimming.

b9832ba0-1f62-003f-9717-f54325169698 — Unresolved: WPBSA confirms the draw was held, but the
  complete official draw and session mapping are unavailable; Swedish entry is unconfirmed.
  Organization: World Snooker Tour.

9019fd9c-ead1-133c-94eb-6d65b958dd97 — Unresolved: Team Sweden is confirmed, but the official racing
  schedule and segment lineup are incomplete. Organization: Sailing.

7270e3a3-ea48-a731-8ea2-8b1a0c8151d3 — Unresolved: WPBSA confirms the draw was held, but the
  complete official draw and session mapping are unavailable; Swedish entry is unconfirmed.
  Organization: World Snooker Tour.

04fa35d3-62b5-5c3e-aa28-5f02d6df5fa4 — Unresolved: Golf Australia confirms Tobias Jonsson in rounds
  1 and 2, but the broadcast does not confirm player-following coverage; TV.nu schedule views
  conflict on the start time. Organization: DP World Tour.

3345ca0e-22d6-ae3f-bd91-9f2d34feace4 — Unresolved: Golf Australia confirms Tobias Jonsson in rounds
  1 and 2, but the broadcast does not confirm player-following coverage; TV.nu schedule views
  conflict on the start time. Organization: DP World Tour.

1aedbef2-b6ae-e530-bcef-001fc56c8ebe — Unresolved: Golf Australia confirms Tobias Jonsson in rounds
  1 and 2, but the broadcast does not confirm player-following coverage; TV.nu schedule views
  conflict on the start time. Organization: DP World Tour.

7241f139-e8c2-aa32-8d26-e800d172b505 — Unresolved: Golf Australia confirms Tobias Jonsson in rounds
  1 and 2, but the broadcast does not confirm player-following coverage; TV.nu schedule views
  conflict on the start time. Organization: DP World Tour.

367ab5d3-3497-9732-8167-cf9680023e9f — Unresolved: Golf Australia confirms Tobias Jonsson in rounds
  1 and 2, but the broadcast does not confirm player-following coverage; TV.nu schedule views
  conflict on the start time. Organization: DP World Tour.

0bee6724-6134-dc38-ae98-7ef63fae5e67 — Unresolved: Golf Australia confirms Tobias Jonsson in rounds
  1 and 2, but the broadcast does not confirm player-following coverage; TV.nu schedule views
  conflict on the start time. Organization: DP World Tour.

07afe8ea-8411-f53b-86f1-412f1e8959b8 — Unresolved: Golf Australia confirms Tobias Jonsson in rounds
  1 and 2, but the broadcast does not confirm player-following coverage; TV.nu schedule views
  conflict on the start time. Organization: DP World Tour.

1622d98e-0a79-863d-9fd9-d4d3cd8e746b — Unresolved: Official field and a third-party Swedish player
  listing conflict; no complete official field. Organization: DP World Tour.

1db143b5-f403-dd3b-9107-8fce685025aa — Unresolved: Official field and a third-party Swedish player
  listing conflict; no complete official field. Organization: DP World Tour.

7797f90f-f62b-983e-bc5e-bcd4b6d01714 — Unresolved: Official field and a third-party Swedish player
  listing conflict; no complete official field. Organization: DP World Tour.

e417d883-2b40-2d3f-8e53-3a433f4c3ba3 — Unresolved: Swedish entries are confirmed, but finalists for
  each future session are unknown. Organization: Swimming.

5f68e120-7705-b03b-b7f7-35bfa2309a80 — Unresolved: Swedish entries are confirmed, but finalists for
  each future session are unknown. Organization: Swimming.

b9c5472f-e5ef-6b3f-adfa-4e42106d662f — Unresolved: Team Sweden is confirmed, but the official racing
  schedule and segment lineup are incomplete. Organization: Sailing.

32f5fd2f-982b-8838-b7eb-8670cd5e03b8 — Unresolved: FEI event entry list is incomplete; class start
  lists do not identify all Swedish starters. Organization: Equestrian.

d1a10f3e-9c06-333a-8241-c5b0c30b5ac3 — Unresolved: Official Swedish selection confirms Beaver Creek
  competitors, but TV.nu listings conflict with the imported local broadcast windows. Organization:
  Alpina Landslaget.

0891cc0a-0b68-663b-95d4-8a457aee4c34 — Unresolved: Official Swedish selection confirms Beaver Creek
  competitors, but TV.nu listings conflict with the imported local broadcast windows. Organization:
  Alpina Landslaget.

5b7e414f-9102-a231-b778-ba7da24325e1 — Unresolved: FEI event entry list is incomplete; class start
  lists do not identify all Swedish starters. Organization: Equestrian.

f2d668b9-d8e0-283b-9c37-58e259292293 — Unresolved: Golf Australia confirms Tobias Jonsson in rounds
  1 and 2, but the broadcast does not confirm player-following coverage; TV.nu schedule views
  conflict on the start time. Organization: DP World Tour.

6bc051d7-8329-b13b-b43c-a6f0e90c9627 — Unresolved: Golf Australia confirms Tobias Jonsson in rounds
  1 and 2, but the broadcast does not confirm player-following coverage; TV.nu schedule views
  conflict on the start time. Organization: DP World Tour.

837281a1-079d-3c36-9c98-2e45fb66662f — Unresolved: Golf Australia confirms Tobias Jonsson in rounds
  1 and 2, but the broadcast does not confirm player-following coverage; TV.nu schedule views
  conflict on the start time. Organization: DP World Tour.

dcee3081-e279-e136-89f6-682ebd43f3ef — Unresolved: FIS Trondheim start list and official Swedish
  selection are not published. Organization: Längdlandslaget.

aebdb1d1-3a04-3233-84d8-f838e79770c1 — Unresolved: FIS Trondheim start list and official Swedish
  selection are not published. Organization: Längdlandslaget.

47856f26-85e7-e23c-9076-a1332023583a — Unresolved: Official field and a third-party Swedish player
  listing conflict; no complete official field. Organization: DP World Tour.

d79954c2-0f22-c431-b915-46858314d571 — Unresolved: Official field and a third-party Swedish player
  listing conflict; no complete official field. Organization: DP World Tour.

2d894f6c-5ea3-ed35-a40a-3a1ff1a454c3 — Unresolved: IBU start list is not announced; the current
  Swedish roster does not confirm entries. Organization: Skidskyttelandslaget.

ce2763c5-237c-7933-8c72-e2dcdecd550c — Unresolved: IBU start list is not announced; the current
  Swedish roster does not confirm entries. Organization: Skidskyttelandslaget.

05435b9e-b37d-d337-8ea2-a3f3e85ceba8 — Unresolved: Swedish entries are confirmed, but finalists for
  each future session are unknown. Organization: Swimming.

1b75d02c-60f5-4f30-83ed-abfb65e687dc — Unresolved: Swedish entries are confirmed, but finalists for
  each future session are unknown. Organization: Swimming.

e34cc94b-ce5d-ff3d-8ccb-5703d500325c — Unresolved: FIS Trondheim start list and official Swedish
  selection are not published. Organization: Längdlandslaget.

bd220b29-58ca-9f37-a0c4-64212bc5363c — Unresolved: WPBSA confirms the draw was held, but the
  complete official draw and session mapping are unavailable; Swedish entry is unconfirmed.
  Organization: World Snooker Tour.

cd7d4bfe-970d-403c-ae33-707d6b7eb87e — Unresolved: IBU start list is not announced; the current
  Swedish roster does not confirm entries. Organization: Skidskyttelandslaget.

2d04174b-753e-6934-99fc-f0afa2fa6366 — Unresolved: IBU start list is not announced; the current
  Swedish roster does not confirm entries. Organization: Skidskyttelandslaget.

a76af36f-c48b-103f-b799-bd3fb1a93031 — Unresolved: Complete official participant list for the
  broadcast class is unavailable. Organization: Equestrian.

bd8800f7-55cf-8d32-8e94-46284550309f — Unresolved: Team Sweden is confirmed, but the official racing
  schedule and segment lineup are incomplete. Organization: Sailing.

e234021b-1888-da39-a488-43b5490bdd81 — Unresolved: FEI event entry list is incomplete; class start
  lists do not identify all Swedish starters. Organization: Equestrian.

2883ee44-5a0d-3e35-a0c6-886aa4a17e1e — Unresolved: Official Swedish selection confirms Beaver Creek
  competitors, but TV.nu listings conflict with the imported local broadcast windows. Organization:
  Alpina Landslaget.

5102a441-36df-c733-bc91-b89566ad1611 — Unresolved: WPBSA confirms the draw was held, but the
  complete official draw and session mapping are unavailable; Swedish entry is unconfirmed.
  Organization: World Snooker Tour.

25bbf827-d987-2737-b4c3-f8f54d6eed9d — Unresolved: FEI event entry list is incomplete; class start
  lists do not identify all Swedish starters. Organization: Equestrian.

c608dde9-fac6-ec3b-bc23-b898d4c89452 — Unresolved: Later-round entry lists depend on cuts and are
  not published; Swedish participation and player-following coverage cannot yet be confirmed.
  Organization: DP World Tour.

7ef30fd4-5894-5633-9f0d-498c01d835a3 — Unresolved: Later-round entry lists depend on cuts and are
  not published; Swedish participation and player-following coverage cannot yet be confirmed.
  Organization: DP World Tour.

dd38eddb-1164-6233-9b62-4f47ccc8e6c8 — Unresolved: Later-round entry lists depend on cuts and are
  not published; Swedish participation and player-following coverage cannot yet be confirmed.
  Organization: DP World Tour.

6895044d-c2fb-6030-9e26-6ed6f68f5817 — Unresolved: Official field and a third-party Swedish player
  listing conflict; no complete official field. Organization: DP World Tour.

e3e2adb5-fdc5-8732-ae32-ad32664d1e5b — Unresolved: Official field and a third-party Swedish player
  listing conflict; no complete official field. Organization: DP World Tour.

15b64b2e-52d8-9632-bd02-49d5f7ad7e0d — Unresolved: FIS Trondheim start list and official Swedish
  selection are not published. Organization: Längdlandslaget.

3ce8078a-f671-1339-9b94-c8a58bf46124 — Unresolved: Swedish entries are confirmed, but finalists for
  each future session are unknown. Organization: Swimming.

f72283df-dc40-c83b-913f-b4773e2e5a12 — Unresolved: Swedish entries are confirmed, but finalists for
  each future session are unknown. Organization: Swimming.

b8dc894a-6c66-1b30-8c6e-c794d06fc189 — Unresolved: IBU start list is not announced; the current
  Swedish roster does not confirm entries. Organization: Skidskyttelandslaget.

7a1a9e42-69b2-f338-94d8-d155013d5b0a — Unresolved: IBU start list is not announced; the current
  Swedish roster does not confirm entries. Organization: Skidskyttelandslaget.

5cdd4947-80ba-d33b-8986-6d4c0e435b7c — Unresolved: FIS Trondheim start list and official Swedish
  selection are not published. Organization: Längdlandslaget.

7eab26c0-37b9-a230-b320-4b7d9162e2f2 — Unresolved: WPBSA confirms the draw was held, but the
  complete official draw and session mapping are unavailable; Swedish entry is unconfirmed.
  Organization: World Snooker Tour.

8b19665f-68e4-743c-b5dc-27133a0a7ab8 — Unresolved: IBU start list is not announced; the current
  Swedish roster does not confirm entries. Organization: Skidskyttelandslaget.

843faaa6-2ee6-373b-9328-a9bf37387f0b — Unresolved: IBU start list is not announced; the current
  Swedish roster does not confirm entries. Organization: Skidskyttelandslaget.

0af73a0b-1dbc-3333-8711-00c1996e8713 — Unresolved: FEI start list has no confirmed participant
  entries yet. Organization: Equestrian.

ee4c30b2-08ca-263e-a0f0-91bbaf816715 — Unresolved: Official Swedish selection confirms Beaver Creek
  competitors, but TV.nu listings conflict with the imported local broadcast windows. Organization:
  Alpina Landslaget.

18ad4ef5-d58e-5739-98ab-869dbfd47256 — Unresolved: Team Sweden is confirmed, but the official racing
  schedule and segment lineup are incomplete. Organization: Sailing.

9f7b162a-6d22-8f38-81f4-3cde85972432 — Unresolved: WPBSA confirms the draw was held, but the
  complete official draw and session mapping are unavailable; Swedish entry is unconfirmed.
  Organization: World Snooker Tour.

5b798293-dce9-9235-ac3a-0a0d001f131b — Unresolved: FEI event entry list is incomplete; class start
  lists do not identify all Swedish starters. Organization: Equestrian.

b7aeb496-d1af-d93e-82c4-49272e8a3c11 — Unresolved: Later-round entry lists depend on cuts and are
  not published; Swedish participation and player-following coverage cannot yet be confirmed.
  Organization: DP World Tour.

6b978d7f-b230-8838-9c72-4e1815ff6e57 — Unresolved: Later-round entry lists depend on cuts and are
  not published; Swedish participation and player-following coverage cannot yet be confirmed.
  Organization: DP World Tour.

a7891a87-2db8-5f3f-995b-5ed645eb4bbe — Unresolved: Later-round entry lists depend on cuts and are
  not published; Swedish participation and player-following coverage cannot yet be confirmed.
  Organization: DP World Tour.

9ac9a76e-a2cd-203c-b97b-f29809fd7e88 — Unresolved: Official field and a third-party Swedish player
  listing conflict; no complete official field. Organization: DP World Tour.

79f8bf7f-bf05-0533-9ad8-a529c863457c — Unresolved: Official field and a third-party Swedish player
  listing conflict; no complete official field. Organization: DP World Tour.

2da07391-daa3-943b-9290-10dcc6d0d543 — Unresolved: FIS Trondheim start list and official Swedish
  selection are not published. Organization: Längdlandslaget.

c57a13e8-dc39-5f32-a6f7-12cf4c345340 — Unresolved: Swedish entries are confirmed, but finalists for
  each future session are unknown. Organization: Swimming.

fd544a73-6e0a-1d38-a56c-d3071d70eaa5 — Unresolved: Swedish entries are confirmed, but finalists for
  each future session are unknown. Organization: Swimming.

2890bf45-7653-4636-87ff-cef0ecab382e — Unresolved: IBU start list is not announced; the current
  Swedish relay roster is unconfirmed. Organization: Skidskyttelandslaget.

3bc39bbf-cf38-d132-901f-6d1e0de04514 — Unresolved: IBU start list is not announced; the current
  Swedish relay roster is unconfirmed. Organization: Skidskyttelandslaget.

b2c0f661-c478-4030-b83a-a7a4cba08cb3 — Unresolved: FIS Trondheim start list and official Swedish
  selection are not published. Organization: Längdlandslaget.

d92034ec-28af-af3e-ac10-8312d2f0bea9 — Unresolved: Complete official start list has not been
  published. Organization: Cycling.

81a4938e-a8ec-6231-bbf6-b2234146adcc — Unresolved: WPBSA confirms the draw was held, but the
  complete official draw and session mapping are unavailable; Swedish entry is unconfirmed.
  Organization: World Snooker Tour.

abc9b2ca-dd1c-1c38-862b-ab78ba131fe7 — Unresolved: IBU start list is not announced; the current
  Swedish relay roster is unconfirmed. Organization: Skidskyttelandslaget.

cf5fc873-8653-783d-a811-537e3c3fcb9e — Unresolved: IBU start list is not announced; the current
  Swedish relay roster is unconfirmed. Organization: Skidskyttelandslaget.

c5122ed3-06f2-9335-bc05-59e2c6bf4d1a — Unresolved: Official match time conflicts with the listed TV
  windows; coverage cannot be mapped safely. Organization: Handbollslandslaget (D).

06e7159a-c4aa-e835-b56a-c6d61e7cd8cb — Unresolved: Complete official start list has not been
  published. Organization: Cycling.

ce075268-6630-b133-b7c2-db02873fc13f — Unresolved: Official match time conflicts with the listed TV
  windows; coverage cannot be mapped safely. Organization: Handbollslandslaget (D).

27f2e2f8-d7d2-ac39-83bb-52eb5db84642 — Unresolved: FEI start list has no confirmed participant
  entries yet. Organization: Equestrian.

9a47535c-2097-d830-9d12-f038e037b507 — Unresolved: FEI event entry list is incomplete; the Grand
  Prix start list is unavailable. Organization: Equestrian.

72f18e90-e66a-8239-9538-b17fd0995783 — Unresolved: FEI event entry list is incomplete; the Swedish
  rider's class entry is unconfirmed. Organization: Equestrian.

07245640-0fea-af3f-a74b-220253886dc4 — Unresolved: Official Swedish selection confirms Beaver Creek
  competitors, but TV.nu listings conflict with the imported local broadcast windows. Organization:
  Alpina Landslaget.

67ded370-c3d6-e83d-aecb-760be4803f42 — Unresolved: A draw programme is not a scheduled competition;
  Swedish participation is unconfirmed. Organization: (not established).

98d195a9-1af4-833a-b93f-a0f1080c051b — Unresolved: FEI event entry list is incomplete; class start
  lists do not identify all Swedish starters. Organization: Equestrian.

099c0553-2d60-3132-b9b4-cf2920a09575 — Unresolved: WPBSA confirms the draw was held, but the
  complete official draw and session mapping are unavailable; Swedish entry is unconfirmed.
  Organization: World Snooker Tour.

0744be9b-ed7e-143d-8c8c-a604a50bba51 — Unresolved: Official Swedish selection confirms Beaver Creek
  competitors, but TV.nu listings conflict with the imported local broadcast windows. Organization:
  Alpina Landslaget.
