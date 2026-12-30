# Activities run — 2026-12-30

Started at 2026-12-30 03:00:23 Europe/Stockholm. The database target was `sesport`.
The starting snapshot contained 133 visible, unprocessed broadcasts.

## Outcome audit

- 19 broadcasts were processed, linked, and hidden.
- 27 broadcasts were rejected and hidden; only `hidden_at` changed.
- 87 broadcasts remain visible and unprocessed with the organizations below.
- Reconciliation of all 133 snapshot IDs found no missing or invalid outcome.

## Published activities

### Spengler Cup

- Reused group `d2203178-5aec-40b4-ab5e-b7af24fadbbf`.
- Created `32583949-437b-4f6f-9391-3292fd6e782e`, Frölunda HC–Ilves,
  30 December, 15:00–17:00 CET, Sportbladet Plus.
- Linked broadcast `29997043-7a5c-a43b-991d-18148c4d2e7e` and copied 21 active
  Frölunda participants from the matching activity.
- The official Spengler schedule confirms the opponent and 15:10 faceoff.
  Official Frölunda roster and TV.nu evidence are saved. The public card shows
  the match, time, channel, participants, ages, and clubs.

### Superprestige Diegem

- Created group `57767fe1-232a-42dd-8c78-65793e1efa87`.
- Created four separate published race activities for distinct channel windows:
  - `742a3e53-bbcc-4ae6-8161-07f5573dbf6c` — women, Eurosport 1,
    18:25–19:30; broadcast `1e482e6d-f43a-5d32-8d9b-c2745d613c36`.
  - `2066eb81-5563-4243-9fc1-6337eb77b9c1` — women, HBO Max,
    18:27–19:30; broadcast `b7729b5f-4cf5-fc32-85a0-1665e4c90d92`.
  - `5fb54742-30f1-4caa-9451-8f9252848047` — men, Eurosport 1,
    19:55–21:15; broadcast `7d6370a4-2fc2-8b31-9b8c-432a48f161ef`.
  - `2526d334-995d-490c-be7c-9c1248e26626` — men, HBO Max,
    19:57–21:15; broadcast `3434bcc2-1cf2-1633-bbc1-a24052b15a8a`.
- Linked Thea Persson, Greta Andersson, and Ida Ullstrand to both women’s
  activities; linked Paul Greijus and Vilmer Ekman to both men’s activities.
- Official Superprestige start lists confirm all five Swedish entrants.
  TV.nu confirms each channel window. Direct HBO Max links and the Eurosport
  catalog fallback resolve on the public card.
- Added Greta Andersson, entity `d564eb7e-6eb0-49ad-811b-ea721a22ee8f`,
  birthdate 2009-10-15, with a dedicated CyclingFlash profile. Linked her
  Falu CK club and Team entity `d8d3e943-9a87-4dff-b960-bf5fabe0be0f`.

### Tour de Ski

- Reused group `7cedeb89-f7a0-419a-aae9-40b759cdbc20` and its confirmed
  Swedish roster of nine men and ten women.
- Created `9c0803b2-354d-4cb7-800b-b1276772e545` — 3 January, men’s 15 km
  freestyle pursuit, Viaplay, 15:25–16:50; broadcast
  `328fa23d-cb86-2e34-a45d-5e36a48a759d`.
- Created `d0fa1e42-06c4-4c42-acf1-245cca5f2fae` — 5 January, men’s 15 km
  classic mass start, Viaplay, 13:10–14:35; broadcast
  `0a5ee9e9-5ee4-1d3e-ba19-f2f3aeecf35e`.
- Created `f183ba3b-a3ab-464c-a140-2732b7543ff1` — same men’s event,
  Viaplay Sport, 13:15–14:00; broadcast
  `2090fa65-32c1-dc38-931f-8dfd7f45d964`.
- Created `a15c2e69-8176-4819-b183-ad0a53f06dca` — 5 January, women’s
  15 km classic mass start, Viaplay, 15:35–17:00; broadcast
  `d70fc5e0-e61c-f639-b0a9-c6d20cbb76fb`.
- Created `ec9a9de1-a18e-4715-8a73-a1e934bbd94b` — same women’s event,
  Viaplay Sport, 15:40–16:25; broadcast
  `74617364-7dc6-8d37-a62f-8d146d16a2c0`.
- Official Les Rousses and FIS schedules confirm race dates and starts.
  TV.nu confirms each broadcast window. Direct Viaplay links and the Viaplay
  Sport catalog resolve on the public pages.

### Världscupen i Pokljuka

- Created group `130ab196-20d7-4af6-ae2c-9ad81903b4cc`, 2–3 January.
- Created four published race activities with the Swedish federation’s
  29 December selection marked provisional in public Swedish text:
  - `959232d4-af8a-43d2-8103-a23eaeedf753` — men’s sprint, 2 January,
    11:25–12:45; broadcasts `4f70d3eb-fa4d-7331-8833-33e3e9774a8c` and
    `273e6f97-b656-e93a-a54c-0c50296229a2`.
  - `9f31f8e1-e053-481d-a2e4-752d0ccdb3b8` — women’s sprint, 2 January,
    14:10–15:25; broadcasts `d6f6b5c2-ac26-6c39-9a1f-324225b91bf4` and
    `3a06d8d0-03fd-333b-a74b-ec67fa2e8eb8`.
  - `3fab2d13-f335-4ffa-9c24-db9a8fd0950d` — men’s relay, 3 January,
    11:35–12:55; broadcasts `37b99f95-ade7-4c30-b853-54a8abba462f` and
    `0da8ea3d-850f-5439-bb3e-1a63a548e9df`.
  - `7474e26a-2b06-4c6d-821e-5b1bde70bdea` — women’s relay, 3 January,
    14:15–15:30; broadcasts `01d327dc-29c3-3b3c-943f-5f1bf8aea210`,
    `c0387a4b-6114-3333-90fd-b1a8a2f02e15`, and
    `27a53d9f-561a-c437-bb46-8751399beb73`.
- Linked six selected men to both men’s activities and six selected women
  to both women’s activities. The official Pokljuka programme and federation
  selection are saved as group evidence. TV.nu evidence and direct SVT Play
  stream links are saved per activity; SVT1 resolves through the channel catalog.
- DB readback confirms six people per race, all links, birthdates, and profiles.
  The public cards show both SVT channels, exact windows, names, ages, clubs,
  and the provisional roster note.

## Participant profile updates

- Updated Anna Magnusson’s profile to her official IBU athlete page.
- Updated Martin Ponsiluoma’s profile to his official IBU athlete page and
  linked his current Tullus SG team. His existing Tullinge SK club link remains.
- Person facts evidence was saved for both IBU profiles and Martin’s club.

## Public card counts

| Date | Before | Final | Explanation |
| --- | ---: | ---: | --- |
| 2026-12-30 | 2 | 4 | Added Spengler Cup and Diegem group cards. |
| 2027-01-02 | 1 | 2 | Added the Pokljuka group card. |
| 2027-01-03 | 1 | 2 | Tour row stayed in its card; Pokljuka added one card. |
| 2027-01-05 | 0 | 1 | Added the Tour de Ski group card. |

All four hosted date pages returned HTTP 200. Grouped cards were counted once.
On Pokljuka pages, all 12 participant names and the SVT1/SVT Play links render.

## Rejected broadcasts

Each ID below was hidden under the stated Step 2 reason.
Domestic, generic-programme, and foreign-fixture decisions follow the snapshot
metadata and linked context. Official PDC results confirm Swedish exits; the
official Championship League field confirms no Swedish entrant.

### Domestic Swedish league events — domestic competitions

- 213a48a4-ba18-d236-b532-2991ddff2c20
- a9038c42-4236-fc3b-a7f1-e141c653a207
- d6b6493a-ce4e-a43e-a349-8ac211dd279d
- dd1cc2f7-49db-c130-b62a-8950c724fda4
- e12feb1e-9d34-4139-8b00-090865180213
- 01c9f38d-9251-e938-8e41-86f1c99ff5ef
- 7d104a50-6505-1630-9666-49be6892c404

### Generic studio, highlights, and recaps — no live event segment

- 336e855c-4c28-9534-a3fa-1dfd49bd8170
- 33b54ee8-dbb0-bb31-9c1f-671d13f4c2e5
- 77f9acf4-1b75-e33e-8b26-7b4be9e27f69
- a3b6693f-9d38-403f-a1cc-d706299069e1
- 3d89ac57-da86-8630-b747-e04558afd121
- b28eed17-1bc0-463f-b630-51e34026a0f9
- c1d4b8b6-eddf-1136-8827-f74d7ba1a54c
- 324affbe-6aaa-1c39-9a7d-59311d9c3cff

### Foreign-team fixtures — Swedish players do not make a foreign fixture eligible

- 09e91311-638f-f43f-8aa9-ccca74219aee
- a3cce1a0-3861-3f3f-9223-78f1f7dd8761
- 6b2aaec8-e8f4-3431-98ef-a594fa3b10ed
- 0714a613-29d3-7136-804c-555804452144
- 3de66120-9d76-d43a-8232-dc563bb4f32b
- c079e41c-ca10-b03b-86ae-4be6037f97a0

### World Darts Championship semifinals — Swedish players had exited

- ab033370-b8f7-c33d-b8d8-8f4562a231f4
- 1449557c-cbde-e63b-9804-bc20cf0d8b4c

### Championship League Snooker Group 3 — official field had no Swedish entrants

- 40bb3b40-b932-2e39-8c5a-543d440a25d3
- 55f9289f-6365-dc35-8d48-7b798492086f
- ee9828be-6a0d-3139-a651-dd950f9e94d6
- f9585f90-368d-6c3e-bcc5-092881d98ef6

## Unresolved broadcasts

These IDs remain visible and unprocessed. Known organizations are assigned.

### Alpina Landslaget

FIS confirms Kranjska Gora and Flachau schedules, but complete official entries
were unavailable. IDs `c44d01de` and `c3127a09` are Flachau GS listings.

- 34e6e25a-b8dc-1930-9c3e-95ab4e0e4ab0
- 534264f7-0a28-1e32-8398-fc682181cd33
- 60ace3dc-03bb-cf36-b493-7ba9c145b222
- 61b8beb2-50c6-1d3d-82e4-6a0979a8f133
- 7695a8f5-4b73-6b3b-838a-45ec0437231c
- 99c546e5-1532-de36-9b2e-173fb0985d7b
- ad5d9ef4-f231-493d-aa91-49c82a02e76e
- c3127a09-a049-5d3c-939e-5dbd90073090
- c44d01de-6c1e-3e32-8133-6e399ece8d7e
- dbc3f5d6-9407-1c3c-a160-11780202ffba
- def14093-1180-3636-aa94-3750074543d0
- e6a33e2b-345a-e53c-8756-fdd4b6e86575
- ed5540f4-e8c5-bf36-ab17-cff4f307cf62
- ef8dfcf3-63f0-4f3e-8f92-cda685cddc68
- f5ad6bfd-9d6c-2c34-bfcc-64c94b5bec12
- f8837254-ac73-3930-bb2f-90b207e46bae

### Backhoppningslandslaget

Official Four Hills standings confirm Frida Westman remains in the series.
Complete venue start lists for these rows were unavailable.

- 2f55de6b-19bc-893d-aaea-02686ede0ed3
- 494b794a-16c1-a238-a43a-0146fba7d9ee
- 53faa192-94e2-8738-ad26-356ed9ba69e0
- 544238ff-7a72-b836-a20e-1967867a5a10
- 6a3b620f-5853-363c-8aaa-abd9e792c0ff
- a7a4a877-7ad3-b930-a7d6-968c4ae49478
- d44fbe15-1a76-f639-8803-071bd58157b1
- e183155b-9193-803f-9cc3-b420bee7b8d6
- e7e98c5f-d2e3-5133-b602-ec5cb4b69e2f
- eaccc550-8e67-a83a-9fee-593a56899aa8
- f2ea4b61-8fd3-0e37-9a50-db83c3be8c18
- f904642b-df0a-213d-a104-2df2a32cdf14
- fa6e7637-9cc0-493f-b792-ac417ed1d1d7

### Basketball

NBA placeholders do not identify a fixture or a Swedish participant.

- 1fc3004a-1df3-fb36-bc9c-ccb00dc086be
- ec2f8e16-6d59-5a30-a290-b7d5241aec01

### Billiards

The WNT event has a 128-player field, but no complete entry list establishes
Swedish participation.

- 148a7c7f-e806-a032-aed8-84d547cbd847

### Cycling

Baal entries are incomplete, Gullegem names are partial, Zonhoven entries are
pending, and the remaining listings do not establish Swedish participation.

- 1b8d91c9-1d24-4133-904f-7722dd1b6288
- 2fd6c6bc-fa6e-033a-94bb-2a04dac4553d
- 3be57e87-1423-3734-8eef-db40e4b5dbbf
- 605733bd-5d60-4631-a2ec-2c0c900fbe5a
- 7ef182d0-f664-833b-bf83-7811ae39edc7
- 927f4a7f-3403-2d30-8d68-9f107e85e29a
- 96c80b73-906a-3f3f-a83c-57a55de88270
- 98fcf267-6c95-613a-8822-2deea5062d33
- a425043a-b3de-7e38-981f-adaefb80f221
- c4eca900-e9f7-953a-9479-d7eb9044d942
- e6607086-3d8f-4330-9f68-605a102c8d3a
- f3add7b9-652c-cc3b-b7a3-e93f37dc0f2c

### Ishockeylandslaget (U20 H)

Future playoff rows do not identify Sweden’s exact matchup or eventual
qualification.

- 0c401c27-23c7-c23c-b29c-3ba5074bbea8
- 1d21fc94-4019-593f-8546-ef736f4b85bc
- 3ebca906-7fc4-0b30-8853-7cd4aa5e58b1
- 46b49ab0-ad94-2433-896c-a2a909dce161
- 47e88bbb-694e-9a37-9d2c-731dc11864d8
- 4fe4ef4f-7ab2-483d-80e6-821161568296
- 5fc99eb4-c8c5-8432-85cb-6923a1f2ac2b
- 64bc33e1-cc1e-fa34-95ed-ee9db5fcbf69
- 6bcaedbf-65e9-a63a-aa24-d342f291cf44
- 74793c59-ce36-6b34-b6fd-1b8daff42e9a
- 813c1450-ba76-3935-b199-8bf701afc3e7
- 8daa2c93-1d17-1c3f-b9b6-a11ead496849
- 92cb0401-1be5-8f30-853c-99bfc1102392
- 955e350f-c94b-a434-925f-e464622c05f5
- 95769694-c787-243d-9f93-543910ac2710
- a57344f1-55c3-1a3a-a643-6e5c60ce3864
- a585dcee-7b65-e53f-a95b-0bc9db6db5de
- aeb52dbc-d9e8-783c-bdf6-6e2dfde5dd0b
- c1b5066e-0697-f33f-ba0e-f003dda09221
- c77450a2-fd39-4930-b8aa-e36f1b58ed01
- cd5b7eaf-31d5-9136-9028-e4f63d2603bc
- d09f727b-84d8-5a33-b7bb-8be9439a8526
- e62a30c5-d767-df3d-9be2-b0c58568f73d
- f793135c-d198-a536-88e7-732ac35d0f02
- fd22e9e9-84e0-1434-bb8b-71fdb4048ed8

### Tennis

Brisbane’s announced field includes Swedish doubles player André Göransson,
but its order of play cannot map these blocks to his match. Hong Kong mapping
is also pending.

- 1077c3a1-35c5-4436-89c5-90d6ed123e3e
- 1d713a17-73bf-143f-bb30-ea572b78c055
- 24245aec-6d17-8d36-bdfe-7f0f2aff43f7
- 3231f1a3-3f2c-5435-bfd3-efb3e1866a15
- 3666ff0e-441a-5234-9d6e-6677e8da3665
- 4b75ad35-2d41-8431-93e1-994c4e7df150
- 4c905279-6085-aa3a-8ac2-c112c61b7316
- 53d236c3-6cb0-b333-afdf-b7ce464ee0f9
- 57a9c1c1-23bd-fa33-999f-45d9b2d38ef9
- 7afbd6ff-ce39-c63c-8ad0-624eb6508927
- 83fc87a2-f59e-ba34-aa5d-65c680be1261
- 862422a0-c40e-1a30-b0dd-b4a77b460f22
- 975f7443-64da-af37-b9e6-f57db954b986
- d355b91a-3305-9d37-984f-2287698ace9c
- de6bd9e6-251f-4d3a-af44-d6e6dc43b504
- eb74da13-f1a2-c73d-a144-58e047549f72
- f117acfc-7192-5634-9fc3-a6b7e9b215c0
- f7caa22a-552a-a632-b043-98bd9891ad69

## Dashboard and validation

- `https://sesport.se/Admin/Dashboard` reports no upcoming activity issues and
  no open todos. No dashboard corrections were needed.
- The public pages were checked at `https://sesport.se` for all four affected
  dates. Schedule rows, provider links, participant details, group cards, and
  public provisional text match the saved records.
- No code, schema, asset, configuration, or deployment changes were made.
  No automated tests or builds were run.
