# Activity run report — 2026-12-29

## Run summary

- Start: 2026-12-29 01:34:58 Europe/Stockholm.
- Database: `sesport`, verified through `bin/dbc.sh` and `.env`.
- Snapshot: 118 visible broadcasts, all unprocessed and without activity links.
- Final outcomes: 18 rejected and hidden; 21 linked, processed and hidden; 79 unresolved,
  visible and unprocessed.
- All 79 unresolved broadcasts now have an organization marker. The final state audit found no
  unexpected rows.
- Created 12 published activities in four new event groups. Updated five existing activities
  through broadcast links or participant corrections.
- Step 3 refreshed `updated_at` on the 18 hidden rows and 21 initially marked rows. The two
  later Alpine marker fixes also refreshed it.

## Activity changes and public verification

### Gosau — 2026-12-29

- Created group `137e7bd2-a8d6-4fab-8f59-abbc7a9ec725`.
- `fa0f7ddf-f107-47c2-953b-4c5b5a97c00c` — Viaplay, slalom run 1; broadcasts
  `2a03d143-f97a-7630-b91e-b7f691570afd` and `95dc4cec-b465-583e-b884-8ab2c6294ad0`.
- `8035b8a4-cf86-41be-900d-caa616600f73` — V Sport Vinter, run 1; broadcasts
  `9281e36b-d57a-923b-b844-d9571a136a68` and `d607a7c0-1713-1e33-a00e-fb7b0cd0b9c5`.
- `b692bf65-64db-4aa0-a080-d1e23037afe5` — Viaplay, run 2; broadcasts
  `51faf753-5752-b032-b6cf-8bd850b82b51` and `e5f929b7-8a79-9933-9eae-a4ee28b4770e`.
- `98569a4c-2b6b-42b8-a703-1d9910566d40` — V Sport Vinter, run 2; broadcasts
  `3df107f5-8d3e-d730-84f4-d7358ddec5a9` and `b6582b16-ea34-ff3f-afb2-69dc9173dc96`.
- The FIS start list confirms Anna Swenn-Larsson, Hanna Aronsson Elfman, Cornelia Öhlund and Moa
  Landström. FIS run times are 10:00 and 13:00; TV broadcast ranges remain separate.
- The public Gosau card shows four schedule rows and all four participants with ages, clubs and
  profile links.

### Bormio — 2026-12-29

- Created group `05620baf-fb51-49c8-8d87-3766afd12069`.
- `78bf48d9-ba28-4f93-a9a5-edb4e0de0144` — Viaplay, 11:20–14:00; broadcast
  `a17e1b82-ceee-653c-b839-4d73637c5350`.
- `6291a5c1-81b2-4c0b-9997-62d5b66beb66` — Viaplay Sport, 11:20–13:00; broadcast
  `d1fcd387-ef9b-6038-8264-61511cc35c35`.
- The FIS start list confirms Felix Monsén for Sweden, bib 38; the official event schedule gives
  the 11:30 race start. The public card shows both broadcast ranges and Felix with age, club and
  profile link.

### Besançon — 2026-12-29

- Created group `6eb12549-49fa-4457-b80a-304f37a0bd88`.
- `c1397d5a-7ddf-4e5d-b2fe-a93da3572ad8` — women, Eurosport 2, 13:30–15:00; broadcasts
  `646802b2-09d2-d63d-a4db-081ca6ef9ff6` and `a0d950ca-ca6c-fa35-b6f3-39e50386fdc0`.
- `95b0d5e6-a031-4844-bd55-3e5f9eae4a38` — men, HBO Max and Eurosport 2, 15:00–16:30; broadcasts
  `013a89b5-999f-253b-976b-4dfe73d3fecb` and `95b7ba95-5348-f137-aa20-a6542ce21374`.
- Official UCI entries confirm Ida Ullstrand and David Risberg. The public card shows each
  participant, age, club and profile link. The prior HBO Max event link returned 404, so the
  active provider catalog fallback is used.

### Mechelen — 2026-12-30

- Created group `2623c067-e76b-44c9-90e6-19251e1f1ee9`.
- `b6b39d53-6280-4dd4-8b70-6088dd59d702` — Sjuan, 14:45–18:00; broadcasts
  `8e04d95a-e8a3-6336-913d-2f15939ed32c` and `f9165310-07a7-ec3b-a5ea-a64ac127a25e`.
- `b0013eaa-f3f4-46ee-94fa-e0f01ed4fba1` — TV4 Play, 14:45–17:20; broadcast
  `fd48296d-0b9a-4a3a-af1b-bc8204f9268c`.
- FEI class 08 is scheduled at 15:00. The Swedish Equestrian Federation names Henrik von
  Eckermann and Thomas Ryan as the Swedish jumpers at Mechelen; both are linked to each channel
  activity.
- Henrik von Eckermann changed from `tier_1` to `tier_0`. FEI shows his 2025 World Cup Final
  fourth place, 2026 Geneva Grand Prix fifth place and current world rank 29. Two
  ParticipantStarEvidence sources were saved.
- The public card shows both channel ranges and both riders with ages, clubs and profile links;
  Henrik’s star marker is visible.

### Tour de Ski — 2027-01-01

- Reused existing activity `d967f0dd-d219-4cb7-9794-cb7761d1c1c7` — Viaplay, 14:10–16:30; linked
  broadcast `db2dfc93-9984-f13a-9370-4450c9912505`.
- Reused existing activity `588100f1-3b01-4eb0-89dd-194e8323d9cc` — Viaplay Sport, 14:15–16:00;
  linked broadcast `e778008d-0e30-d43f-b1a1-082c72f9d2d8`.
- The two activities retain the 19-athlete roster and the existing Tour de Ski group. The public
  card remains grouped with one card and correct prologue and final schedule rows.

### Tour de Ski — 2027-01-02

- Corrected existing women’s activities `44aa2584-ee33-46c4-84c4-3320efaca18d` and
  `10e95a3a-853e-4756-b15a-98973a84b48e` to the 10 Swedish women each.
- Corrected existing men’s activity `fcb1fc07-78d2-4183-85fb-be88df9fee0b` to the 9 Swedish men.
- Created Viaplay activity `5c420703-81cf-49a1-a1f8-0ef14c244d9f`, 13:45–16:00, for the men’s 20
  km classic mass start. It links broadcast `9c92b2e5-be9f-dd35-9ebe-108157afdac5` and all nine
  men.
- The official Swedish Tour roster and Les Rousses schedule support the participant and race
  lists. The public card remains one grouped card with four schedule rows and correct women’s
  and men’s lists.

### Tour de Ski — 2027-01-03

- Created Viaplay activity `c657fef9-2360-4606-8340-a206973b6270`, 13:15–14:40, for the women’s
  15 km freestyle pursuit. It links broadcast `f3a9e3bd-ef79-733b-9d06-2eb5800c6584` and the 10
  Swedish women.
- The official event schedule starts the women’s race at 13:15. The public page shows the new
  Viaplay row alongside the existing Viaplay Sport women’s and men’s rows in one group card.

## Public card counts

| Public date | Before | After | Change |
| --- | ---: | ---: | --- |
| 2026-12-29 | 1 | 4 | Three grouped event cards added |
| 2026-12-30 | 1 | 2 | Mechelen grouped card added |
| 2027-01-01 | 1 | 1 | Existing Tour de Ski group reused |
| 2027-01-02 | 1 | 1 | New activity inside existing group |
| 2027-01-03 | 1 | 1 | New activity inside existing group |
Each page returned HTTP 200 on https://sesport.se. Tour de Ski schedule changes do not add a
card because each date remains one grouped card.

## Rejected broadcasts

### World Darts Championship — 6

All four Swedish entrants were eliminated before the remaining scheduled broadcasts. Evidence:
PDC field and match results, plus Swedish exit reporting.
- IDs: `09fd8cd6-72b4-b13c-b64d-870931ca766a`, `37546fd1-fa7a-7e30-9f31-b9d134bab692`,
  `3a0a19ea-2ea3-c23c-b848-789272047722`, `899f5c42-31ae-be39-a24d-d023c5e2c5c1`,
  `c1020dfd-c61f-ad33-b24d-8e9139d2bc93`, `fe576535-c314-6a37-9c29-cef7d0d4cbc9`

### Championship League Snooker — 4

The official Group 2 roster lists no Swedish entrant.
- IDs: `0108265d-d210-c032-8fe6-75fa2cefb36d`, `51607833-65ec-663b-b4f8-fd7e75f73ef7`,
  `677d11bd-531e-fb34-9bc9-4ff243525592`, `c53eea7d-ece6-9733-bad9-7ca506d3bf7d`

### Domestic harness racing — 1

Grand Slam 75 is a domestic Swedish racing programme.
- IDs: `11b5ecf2-7329-153c-84dd-736242657661`

### Domestic racing recap — 1

V64 Svepet is a domestic Swedish harness racing recap.
- IDs: `61d25967-7ab3-613c-986e-8eaf942976d6`

### Standalone studio and recap — 3

Tiki-Taka, Hockeyklubben and Generation xG are standalone studio programmes.
- IDs: `06d2f179-8199-793c-b85f-b8026ec13ec7`, `4591bc78-0234-ed35-825f-05f784d1816d`,
  `7fe4cdb6-de23-bd35-a13b-e274b713a4ca`

### TGL — 1

The Bay Golf Club–New York Golf Club is a foreign-team fixture.
- IDs: `b578466a-7427-5b39-9bda-1b200b6fc349`

### Swiss National League — 2

Lausanne–ZSC Lions is a foreign-team fixture in the Swiss domestic league.
- IDs: `8a2677e0-5385-4030-823f-3c83bbc66e32`, `ab150603-9486-eb37-be92-17feb3e3eec0`

## Unresolved broadcasts

All remain visible and unprocessed. The listed organization markers are present in the database.
Reasons for carried items are retained from the prior run; current evidence did not resolve
them.

### Alpina Landslaget — 10

Complete FIS start lists remain unavailable for Kranjska Gora; the women’s GS field is also
unconfirmed.
- IDs: `34e6e25a-b8dc-1930-9c3e-95ab4e0e4ab0`, `60ace3dc-03bb-cf36-b493-7ba9c145b222`,
  `61b8beb2-50c6-1d3d-82e4-6a0979a8f133`, `ad5d9ef4-f231-493d-aa91-49c82a02e76e`,
  `c3127a09-a049-5d3c-939e-5dbd90073090`, `c44d01de-6c1e-3e32-8133-6e399ece8d7e`,
  `def14093-1180-3636-aa94-3750074543d0`, `ed5540f4-e8c5-bf36-ab17-cff4f307cf62`,
  `ef8dfcf3-63f0-4f3e-8f92-cda685cddc68`, `f8837254-ac73-3930-bb2f-90b207e46bae`

### Backhoppningslandslaget — 10

An official entry or start list was unavailable at run time.
- IDs: `2f55de6b-19bc-893d-aaea-02686ede0ed3`, `494b794a-16c1-a238-a43a-0146fba7d9ee`,
  `53faa192-94e2-8738-ad26-356ed9ba69e0`, `544238ff-7a72-b836-a20e-1967867a5a10`,
  `72f5084e-5193-fe39-bdfc-b8c0f4888625`, `a7a4a877-7ad3-b930-a7d6-968c4ae49478`,
  `d44fbe15-1a76-f639-8803-071bd58157b1`, `eaccc550-8e67-a83a-9fee-593a56899aa8`,
  `f2ea4b61-8fd3-0e37-9a50-db83c3be8c18`, `f904642b-df0a-213d-a104-2df2a32cdf14`

### Basketball — 1

The generic NBA broadcast slot does not identify a fixture or Swedish participation.
- IDs: `ec2f8e16-6d59-5a30-a290-b7d5241aec01`

### Cycling — 18

Other elite cyclo-cross lists remain incomplete. Two Besançon women-labeled 15:00 rows conflict
with the official women’s schedule.
- IDs: `1b8d91c9-1d24-4133-904f-7722dd1b6288`, `1e482e6d-f43a-5d32-8d9b-c2745d613c36`,
  `253bb54d-6b96-7d31-8e02-b037e3d7f80c`, `2fd6c6bc-fa6e-033a-94bb-2a04dac4553d`,
  `3434bcc2-1cf2-1633-bbc1-a24052b15a8a`, `3be57e87-1423-3734-8eef-db40e4b5dbbf`,
  `605733bd-5d60-4631-a2ec-2c0c900fbe5a`, `7d6370a4-2fc2-8b31-9b8c-432a48f161ef`,
  `7ef182d0-f664-833b-bf83-7811ae39edc7`, `927f4a7f-3403-2d30-8d68-9f107e85e29a`,
  `96c80b73-906a-3f3f-a83c-57a55de88270`, `98fcf267-6c95-613a-8822-2deea5062d33`,
  `a425043a-b3de-7e38-981f-adaefb80f221`, `a82072a7-37c0-f33d-ae22-d40a40964af5`,
  `b7729b5f-4cf5-fc32-85a0-1665e4c90d92`, `c4eca900-e9f7-953a-9479-d7eb9044d942`,
  `e6607086-3d8f-4330-9f68-605a102c8d3a`, `f3add7b9-652c-cc3b-b7a3-e93f37dc0f2c`

### Ishockeylandslaget (U20 H) — 19

Generic quarterfinal, semifinal and final placeholders do not identify Sweden’s exact matchup.
- IDs: `0c401c27-23c7-c23c-b29c-3ba5074bbea8`, `1d21fc94-4019-593f-8546-ef736f4b85bc`,
  `3ebca906-7fc4-0b30-8853-7cd4aa5e58b1`, `46b49ab0-ad94-2433-896c-a2a909dce161`,
  `47e88bbb-694e-9a37-9d2c-731dc11864d8`, `4fe4ef4f-7ab2-483d-80e6-821161568296`,
  `64bc33e1-cc1e-fa34-95ed-ee9db5fcbf69`, `6bcaedbf-65e9-a63a-aa24-d342f291cf44`,
  `74793c59-ce36-6b34-b6fd-1b8daff42e9a`, `92cb0401-1be5-8f30-853c-99bfc1102392`,
  `955e350f-c94b-a434-925f-e464622c05f5`, `95769694-c787-243d-9f93-543910ac2710`,
  `aeb52dbc-d9e8-783c-bdf6-6e2dfde5dd0b`, `c77450a2-fd39-4930-b8aa-e36f1b58ed01`,
  `cd5b7eaf-31d5-9136-9028-e4f63d2603bc`, `d09f727b-84d8-5a33-b7bb-8be9439a8526`,
  `e62a30c5-d767-df3d-9be2-b0c58568f73d`, `f793135c-d198-a536-88e7-732ac35d0f02`,
  `fd22e9e9-84e0-1434-bb8b-71fdb4048ed8`

### Skidskyttelandslaget — 9

A complete Swedish race or relay lineup was unavailable.
- IDs: `01d327dc-29c3-3b3c-943f-5f1bf8aea210`, `0da8ea3d-850f-5439-bb3e-1a63a548e9df`,
  `273e6f97-b656-e93a-a54c-0c50296229a2`, `27a53d9f-561a-c437-bb46-8751399beb73`,
  `37b99f95-ade7-4c30-b853-54a8abba462f`, `3a06d8d0-03fd-333b-a74b-ec67fa2e8eb8`,
  `4f70d3eb-fa4d-7331-8833-33e3e9774a8c`, `c0387a4b-6114-3333-90fd-b1a8a2f02e15`,
  `d6f6b5c2-ac26-6c39-9a1f-324225b91bf4`

### Tennis — 12

The Brisbane and Hong Kong draws and qualifier mapping were pending.
- IDs: `1077c3a1-35c5-4436-89c5-90d6ed123e3e`, `1d713a17-73bf-143f-bb30-ea572b78c055`,
  `3231f1a3-3f2c-5435-bfd3-efb3e1866a15`, `4b75ad35-2d41-8431-93e1-994c4e7df150`,
  `4c905279-6085-aa3a-8ac2-c112c61b7316`, `53d236c3-6cb0-b333-afdf-b7ce464ee0f9`,
  `57a9c1c1-23bd-fa33-999f-45d9b2d38ef9`, `862422a0-c40e-1a30-b0dd-b4a77b460f22`,
  `d355b91a-3305-9d37-984f-2287698ace9c`, `de6bd9e6-251f-4d3a-af44-d6e6dc43b504`,
  `eb74da13-f1a2-c73d-a144-58e047549f72`, `f7caa22a-552a-a632-b043-98bd9891ad69`

## Evidence and operational notes

- Gosau and Bormio: official FIS start lists, official Bormio schedule and TV.nu broadcast
  ranges.
- Besançon: official UCI event schedule and separate women’s and men’s entry lists. The two
  15:00 women-labeled rows remain unresolved because their time conflicts with the women’s race.
- Mechelen: FEI class 08 schedule and athlete results, Swedish Equestrian Federation weekly
  roster, TV.nu and provider pages.
- Tour de Ski: Swedish Ski Association’s 19-athlete roster, official Les Rousses schedule, TV.nu
  and verified provider pages.
- Rejected Darts rows: PDC confirmed the event field and match outcomes. The official Snooker
  Group 2 roster has no Swedish player. Domestic, studio and foreign-fixture rejections follow
  the broadcast titles and event listings.
- Carried unresolved findings are described in [the 2026-12-28
  report](activities-2026-12-28.md).
- A final audit found two new women’s Kranjska Gora slalom broadcasts missing an organization
  marker. A guarded update set Alpina Landslaget on both; all 79 unresolved rows now have an
  organization.
- The first Gosau transaction rolled back on a generated participant-type field; corrected SQL
  committed successfully with no partial rows.
- The first Jan 1 Tour de Ski link transaction rolled back when an organization guard failed; a
  corrected retry used each existing activity’s organization and committed.
- The authenticated Admin Dashboard at https://sesport.se/Admin/Dashboard showed “No upcoming
  activity issues.”
