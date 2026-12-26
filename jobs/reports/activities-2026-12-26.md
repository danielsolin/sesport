# Activity run report — 2026-12-26

Started: 2026-12-26 03:17:22 UTC
Completed: 2026-12-26 04:27 UTC
Database: `sesport`, verified through `bin/dbc.sh`.

## Results

The starting snapshot contained 73 visible, unprocessed broadcasts with no activity
links. Final outcomes are 28 Rejected, 11 Processed, and 34 Unresolved. Each snapshot
ID has exactly one outcome, and all final database states match the checkpoint.

The run created two activity groups and ten published activities, and updated three
existing Junior-VM activities. All changes were application data. No code, assets,
schema, configuration, or deployment files changed.

## Created and changed activities

### Spengler Cup

- Created group `d2203178-5aec-40b4-ab5e-b7af24fadbbf` (`Spengler Cup`).
- Created activity `e1abc5a4-d5c8-48cf-8afc-ad5b76668084`,
  `Frölunda HC–US Collegiate Selects`, 26 Dec 2026, 20:05–22:05.
- Linked broadcast `31c0752b-748c-7936-afe8-160785ff1c18`.
- Linked all 21 Swedish players from Frölunda's current Spengler roster.
  Added Zigge Bratt, Adam Nömme, Liam Elofsson, and Liam Dower Nilsson with
  verified profiles, birthdates, Frölunda links, and formative clubs. Corrected
  Hanhals IF country to `se`.

### Junior-VM

Reused group `8f94f42e-c5ff-4ded-99c5-c1da7894f427`.
All five activities have 25 participants from the official provisional roster.
Public text states that the matchday roster is not yet published.

- `6ef12d39-f43e-464a-adb6-d4031c0013f3` — Sverige–Finland, 21:30–23:30,
  public date 2026-12-26. Broadcast `8fca7bd3-5dfb-9a34-a54c-073c55cfb3e0`.
- `cf2e2484-ec7e-4119-9022-95c65dfd20b3` — Slovakien–Sverige, 21:30–23:30,
  public date 2026-12-27. Broadcast `4e9b4228-ab51-d435-8fa7-2c815acb3d38`.
- `e192759d-7faa-487a-a7bc-65b5efe6d38e` — Sverige–Tyskland, 02:30–04:30,
  public date 2026-12-29. Broadcast `03e109a7-5331-dc38-80df-3ea6c62f28f0`.
- `5c648730-6ae3-49c3-b362-266d26d96b28` — USA–Sverige, SVT1 and SVT Play,
  02:15–05:15, public date 2026-12-31. Broadcasts
  `c867f7b1-9ca7-d730-bda9-183ef90050a6` and
  `4f81eac4-0f07-e633-87e7-3be470ab1dae` share this segment.
- `5420a73a-65d8-4da7-ab71-ff0cf3b84b89` — USA–Sverige, Expressen,
  02:30–04:30, public date 2026-12-31. Broadcast
  `9f51b63d-27ef-6536-8510-de0211c82b20`.

Updated provisional-roster text on existing activities:
`340c8d95-faaf-404f-8d9c-e0e395765537`,
`cef0226f-10a6-4c5d-934a-6db9487db3a4`, and
`2c28e669-a6ef-42c5-8e96-e0a6e06c174c`.

### Tour de Ski

Created group `7cedeb89-f7a0-419a-aae9-40b759cdbc20` (`Tour de Ski`),
covering 1–10 January 2027. Each activity is on public date 2027-01-01.

- `290dd103-698e-4871-af53-46d2500d8793` — Sprint, prolog, Viaplay,
  11:40–13:30. Broadcast `95afdf28-ac4d-8030-a654-513f92b0d368`.
- `ba9889c3-9eba-4c4f-8d37-a57837303c2b` — Sprint, prolog, Viaplay Sport,
  11:45–13:00. Broadcast `9a4c4d1f-5be4-fa3d-a9f9-589279e16a0d`.
- `d967f0dd-d219-4cb7-9794-cb7761d1c1c7` — Sprint, finaler, Viaplay,
  14:10–16:30. Broadcast `dc0dadcb-8c45-973c-8c0c-f14cede1194d`.
- `588100f1-3b01-4eb0-89dd-194e8323d9cc` — Sprint, finaler, Viaplay Sport,
  14:15–16:00. Broadcast `f6b627b9-e7bc-9639-87da-25dc8c918cee`.

All four activities have the 19 athletes selected by the Swedish Ski Association.
Added Elina Rönnlund and Jesper Persson with dedicated FIS profiles, current club
links, and Längdlandslaget links. Added cross-country club records for IFK Umeå,
Ulricehamns IF, and Rehns BK. Corrected four relevant club country IDs to `se`.
FIS states only the new Persons’ birth years, so the stored 1 January dates are
placeholders; this is recorded in their `PersonFacts` evidence.

## Rejected broadcasts

All listed broadcasts were unprocessed and had no activity links. Only `hidden_at`
was changed.

- 16 foreign-team Junior-VM fixtures; no Sweden fixture was named:
  `e52ff001-5845-bc31-8ff8-444b434f7664`,
  `152e48ee-9f4f-af39-a5f9-ad0a8cdf0559`,
  `c6618d67-066b-1a35-91b4-e10d10108dac`,
  `06efc2fb-b4a0-a33e-8b2a-b950f01e5299`,
  `fafb13f2-0bad-7d34-808e-4f7b8f403d2c`,
  `bbac4755-3e6d-c336-bfbf-4e792dd193e1`,
  `fbbeb25c-24b3-a332-b08d-439d023fd02e`,
  `b54d214f-04a2-b631-8f86-2f7623570373`,
  `c5bebcbf-3714-a434-939e-923b59e8a6df`,
  `b05beeaf-4948-9c31-a088-ba8bb0b8540d`,
  `b7c7254a-1d18-bc35-8ff1-abf2a48c55cd`,
  `d539236d-d94c-6634-b54b-26709102e561`,
  `bc0a8ea5-1390-3e3b-b8db-a2d811fc79ba`,
  `e763b5c6-c86b-2239-89a0-92c277f5e9cf`,
  `ce28b54f-7402-ed33-96d1-6a2feca8faab`,
  `bfb7b693-bb2d-4f35-a3bc-f1a3511c624a`.
- Six PDC quarter-final broadcasts; all four Swedish entrants had been eliminated:
  `3cf26399-3029-623a-94bd-43b0ecc3922b`,
  `691c044c-b402-0635-9db2-9782692a63dd`,
  `a41e7036-db00-e13a-a80b-3e713476f7d6`,
  `278c5dec-63ad-963f-8ad7-8de8bcf6c252`,
  `4448e308-1639-b23b-b8af-f6c25178ead4`,
  `e3125334-b4cc-0635-9b6f-fe783c5deb61`.
- Four studio broadcasts:
  `6b19db53-0a2f-3433-81c8-bef56ab9c987`,
  `9d8d805c-8f96-3837-a15f-03845d20c247`,
  `822654b2-f696-e93c-b78c-5fd249e35131`,
  `3c64ca89-30de-2e34-870b-51610d276740`.
- Generic NHL recap `2e858c81-3e8d-113e-b83d-9dec3e7a6a40` and foreign NBA
  fixture `bca9fe3e-2c23-b731-b1dc-1156582481ba`.

## Unresolved broadcasts

All 34 remain visible, unprocessed, and unlinked. Organization markers are set on all
34: Alpina Landslaget on 12, Backhoppningslandslaget on 9, and Cycling on 13.
Eleven missing organization markers were added in guarded updates: five ski-jump
broadcasts and six cycling broadcasts.

- Alpine: complete event-specific start lists were unavailable.
  Organization: Alpina Landslaget.
  `7bad0b7f-0ed3-f334-9eb3-fd288ed2cb41`,
  `b558579c-e0a2-6d3f-a678-e5ece7c91f2b`,
  `4f0da539-936f-153d-b73a-c43967644d10`,
  `b3e6695e-fff9-db3e-899b-f1e7f7679755`,
  `910425e2-8db9-653f-92f8-013724973692`,
  `f8fb5add-fc47-9b35-b551-9b5bec5f32ba`,
  `2a03d143-f97a-7630-b91e-b7f691570afd`,
  `d607a7c0-1713-1e33-a00e-fb7b0cd0b9c5`,
  `a17e1b82-ceee-653c-b839-4d73637c5350`,
  `d1fcd387-ef9b-6038-8264-61511cc35c35`,
  `3df107f5-8d3e-d730-84f4-d7358ddec5a9`,
  `51faf753-5752-b032-b6cf-8bd850b82b51`.
- Ski jumping: the FIS Oberstdorf page has no start list for the women’s 28 December
  events. The earlier FIS start list found was for Engelberg on 19 December and does
  not establish Oberstdorf participation. Seven other listings lack a complete stage
  list or exact Swedish participation mapping. Organization: Backhoppningslandslaget.
  `164e2f39-77ca-2d30-b1fd-cbd44a78f34f`,
  `7fceca89-6780-e93f-adc7-a54909e40929`,
  `fe27edb2-fe60-013b-9681-795481ed73dd`,
  `72f5084e-5193-fe39-bdfc-b8c0f4888625`,
  `494b794a-16c1-a238-a43a-0146fba7d9ee`,
  `f904642b-df0a-213d-a104-2df2a32cdf14`,
  `eaccc550-8e67-a83a-9fee-593a56899aa8`,
  `53faa192-94e2-8738-ad26-356ed9ba69e0`,
  `a7a4a877-7ad3-b930-a7d6-968c4ae49478`.
- Mechelen: no source maps a Swedish rider to the 15:00 World Cup class.
  Organization: Cycling.
  `8e04d95a-e8a3-6336-913d-2f15939ed32c`,
  `f9165310-07a7-ec3b-a5ea-a64ac127a25e`,
  `fd48296d-0b9a-4a3a-af1b-bc8204f9268c`.
- Besançon: the official schedule is available, but a complete accessible start list
  is not. Organization: Cycling.
  `646802b2-09d2-d63d-a4db-081ca6ef9ff6`,
  `013a89b5-999f-253b-976b-4dfe73d3fecb`,
  `95b7ba95-5348-f137-aa20-a6542ce21374`.
- Diegem: the organizer still lists all start lists as pending.
  Organization: Cycling.
  `1e482e6d-f43a-5d32-8d9b-c2745d613c36`,
  `b7729b5f-4cf5-fc32-85a0-1665e4c90d92`,
  `7d6370a4-2fc2-8b31-9b8c-432a48f161ef`,
  `3434bcc2-1cf2-1633-bbc1-a24052b15a8a`.
- 1 January cyclocross: three broadcasts carry conflicting Oudenaarde metadata, so
  the actual event and any Swedish entry cannot be mapped. Organization: Cycling.
  `605733bd-5d60-4631-a2ec-2c0c900fbe5a`,
  `7ef182d0-f664-833b-bf83-7811ae39edc7`,
  `3be57e87-1423-3734-8eef-db40e4b5dbbf`.

## Public verification

Counts are grouped cards retrieved from `https://sesport.se/?date=YYYY-MM-DD`.

| Public date | Before | After | Change |
| --- | ---: | ---: | --- |
| 2026-12-26 | 2 | 3 | +1 Spengler Cup |
| 2026-12-27 | 2 | 2 | JVM shares existing grouped card |
| 2026-12-28 | 0 | 0 | No confirmed activity |
| 2026-12-29 | 1 | 1 | JVM shares existing grouped card |
| 2026-12-31 | 0 | 1 | Overnight USA–Sverige JVM card |
| 2027-01-01 | 0 | 1 | Tour de Ski grouped card |

Rendered pages show the Spengler event, the JVM provisional-roster note, and the
Tour de Ski group with four separate schedule rows and correct channel links. The
Tour de Ski card displays all 19 selected athletes with ages, clubs, and profile
links. Each of the 19 linked profile URLs returned HTTP 200.

The authenticated Admin Dashboard at `https://sesport.se/Admin/Dashboard` showed
“No upcoming activity issues,” “No open todos,” and no current AI alerts.

## Evidence

- [Spengler Cup roster](https://www.spenglercup.ch/en/team/spengler-cup/frolunda-hc)
  and [official schedule](https://www.spenglercup.ch/de/das-turnier/spiele-tabellen).
- Swedish Ice Hockey Association JVM roster (swehockey.se) and SVT broadcast
  schedule (svt.se).
- The Swedish Ski Association’s 22 December 2026 Tour de Ski roster article,
  “Längdlandslaget förbereder sig för Tour de Ski — 19 aktiva tävlar med siktet
  mot Alpe Cermis” (vasterbotten.skidor.com), and the
  [TV.nu schedule](https://www.tv.nu/sport/langdskidakning/liga/tour-de-ski?visaAlla=true).
- FIS athlete profiles for Elina Rönnlund (competitor 183869) and Jesper Persson
  (competitor 212002) establish their birth years and clubs. The official FIS
  Oberstdorf 2026 event page (event 63030) has no women’s start list.
- The PDC’s “2026/27 Paddy Power World Darts Championship field confirmed” and
  Aftonbladet’s “Jeffrey de Graaf utslagen i dart-VM” establish the Swedish
  entrants’ exit before the quarter-finals.
