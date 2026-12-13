# Activity run report — 2026-12-13

## Run summary

- Started: 2026-12-13 03:21:10 UTC (04:21:10 Europe/Stockholm).
- Starting snapshot: 154 visible broadcasts; all were unprocessed.
- Final outcomes: 43 rejected, 21 processed and hidden, 90 unresolved and still visible.
- Database readback confirmed all 154 IDs exactly once and linked all 21 processed broadcasts.
- The 90 unresolved broadcasts remain visible and unprocessed with the reasons and
  organizations listed below.
- No code, assets, schema, configuration, or deployment were changed.

## Public card counts

Counts were checked on https://sesport.se.

| Public date | Before | After | Change |
| --- | ---: | ---: | ---: |
| 2026-12-12 | 8 | 8 | 0 |
| 2026-12-13 | 5 | 13 | +8 |

The Itapema quarterfinal joined an existing December 12 group card. On December 13,
new cards were added for WTT, Itapema, two floorball segments, Val d’Isère, Davos,
Titisee-Neustadt, and CHI Geneva. The biathlon men’s activity joined the existing
women’s group card. Davos’s four heat activities share one card.

## Dashboard

The authenticated dashboard check during the run showed no upcoming activity issues
and no open todos. A finalization login retry returned HTTP 500, so the earlier
successful dashboard read is the available check.

## Shared research

- WTT Finals: the Swedish federation confirms Truls Möregårdh plays Shunsuke Togami
  on Sunday 13 December at 06:30 Sweden time.
  Source: Swedish Table Tennis Association, Truls news, 13 December 2026.
  https://sbtf.se/landslag/truls-till-semifinal-utklassning-mot-ruibo-wen/
- Floorball: the IFF schedule places the men’s final on 13 December at 17:15 in Finland;
  the bronze match is Finland–Switzerland. The Swedish final roster is already linked
  to the existing event group.
  Source: IFF 2026 WFC match schedule, updated 27 October 2026.
- Itapema: official Volleyball World schedule confirms the Swedish pair in the quarterfinal
  and second semifinal. Medal matches depend on the semifinal result.
  Source: Volleyball World, Itapema 2026 schedule.
  https://www.volleyballworld.com/beachvolleyball/competitions/beach-elite/itapema-2026/schedule
- Val d’Isère: FIS run 1 list has Fabian Ax Swartz, Kristoffer Jakobsen, Gustav Wissting,
  and William Hansson. Run 2 depends on qualification.
  Source: FIS official start list, attachment eb3b93b0-2e16-4c82-aa57-0b8acd2d9834.
- Davos: FIS start lists confirm six Swedish women and six Swedish men. The men’s list
  includes two people without existing Person records.
  Sources: FIS official Davos sprint start lists, attachments 1e96df79 and f49328fb.
- Le Grand-Bornand: IBU’s provisional men’s mass start list names Samuelsson, Ponsiluoma,
  Brandt, and Nelin; the race starts at 14:45 local time.
  Source: IBU official C51D1 v2 start list, 12 December 2026.
  https://ibu.blob.core.windows.net/docs/2627/BT/SWRL/CP03/SMMS/C51D1_v2.pdf
- Titisee-Neustadt: FIS lists Frida Westman in the women’s large-hill start field.
  TV.nu and Viaplay list 11:50 local; the imported row renders one hour later.
  The activity uses the published local time; the broadcast row remains unchanged.
- CHI Geneva: the official schedule starts the Rolex Grand Prix at 14:45; Henrik von
  Eckermann is start number 12. His individual start time is not published.
  Source: CHI Geneva official start list for competition 20.
  https://www.chi-geneve.ch/en/Results/Start-List/Start-List.html?CompID=12127&EventID=383
- TV.nu’s CHI listing shows HBO Max at 14:40 and Viaplay at 14:45. Sendeplan lists
  Viaplay through 17:35 in Danish time, the same time zone as Sweden. Provider pages show
  13:40 and 13:45 without time zones; the activities use the Swedish schedule times.
- Ski Classics: official Bad Gastein men’s and women’s lists contain many Swedish athletes;
  the full participant records still need person-profile verification.
- Glasgow cyclocross: the official women’s list has no Swedes; David Risberg is on the men’s
  list but has no matching Person entity.
- Darts: the official PDC first-round schedule has no Swedish player in the five 19 December
  broadcasts. Swedish commentary alone does not establish a Swedish participant.

## Activity changes

### WTT Finals semifinal — 13 December

- Activity `22872620-bcf6-4450-9c0f-ee94376e7013` in existing group
  `ab0eff2b-64c9-4ea6-b5a8-02c12f8ea0eb`.
- Truls Möregårdh – Shunsuke Togami, 06:15–08:00, SVT Play.
- Truls Möregårdh linked as the Swedish participant; organization: Table Tennis.
- Broadcasts `43603a50-2b95-373e-ac4e-e232bd95c90c` and
  `b92f9b9b-7e1b-7636-be0b-0fcfe209641a` link to this activity.
- Direct SVT Play stream and SBTF event, participation, and start-time evidence saved.
- The WTT public card shows 06:15–08:00, the SVT Play link, and Truls at age 24.
- The date count changed from 5 to 6 cards.

### Itapema men’s quarterfinal — public date 12 December

- Activity `45040135-9f76-445e-8a89-380576ab4ec0` in existing group
  `d07e0200-0000-4000-8000-202612090002`: 22:55–00:10, SVT Play.
- Jacob Hölting Nilsson and Elmer Andersson are linked to the activity.
- Broadcast `bf0c4602-ae31-823e-97cc-4fd17ea6f7c7` links to it.
- Public page 12 December shows the quarterfinal time and SVT Play stream in the existing
  group card; its total remains 8 cards.

### Itapema men’s semifinal — 13 December

- Activity `c9661458-cf79-4524-b801-be872756e10f` in existing group
  `d07e0200-0000-4000-8000-202612090002`: 15:55–17:10, SVT Play.
- Jacob Hölting Nilsson and Elmer Andersson are linked to the activity.
- Broadcast `1a377006-d934-383e-9427-4e790b0c6eb0` links to it.
- Public page 13 December shows the titled card, time, stream, ages, and working profiles.
- The date count changed from 6 to 7 cards.

### Innebandy-VM men’s final — 13 December

- Activity `6810264f-66b0-43e3-ad0e-5072c70ceae3`: 16:05–17:55, SVT1 / SVT Play.
- Activity `72136b88-89c3-48df-9248-320b01cab9a3`: 17:55–18:45, SVT2 / SVT Play.
- Both activities use the existing group `3210bba5-efe6-4174-b081-31eb6c1d1e22` and link
  the 20-person Swedish final roster.
- Broadcast `6c751721-3e2a-b03f-b247-cef06b44441a` covers both segments and links to both.
  Each segment also links its two matching linear-channel broadcasts.
- The second activity title is `Final – fortsättning` so the two timed segments render separately.
- SVT and TV.nu confirm both windows. Public page 13 December shows two separate cards,
  segment-specific SVT links, and 20 profiles with ages on each card.
- The date count changed from 7 to 9 cards.


### Val d’Isère men’s slalom, first run — 13 December

- Activities `07dc71dc-339d-4e1d-8b02-bb63d2b71d3c` and
  `6502f968-5a8e-4e23-972c-716771f03da1` use the existing group
  `374d809f-96db-4fdd-ba49-16b2c62c73ee`.
- Both link Fabian Ax Swartz, Kristoffer Jakobsen, Gustav Wissting, and William Hansson.
- Viaplay covers 09:50–12:20; V Sport Vinter covers 09:50–11:50.
- Broadcasts `501b7df8-261f-7d30-92b0-1660093478d0`,
  `4234bb5f-bd7b-c735-a8f4-588a833e8a0e`, and
  `fd45d2d5-cef6-4e33-8131-d0a912606815` link to the matching activities.
- FIS and Svenska Skidförbundet confirm the start list and 09:50 Swedish start.
  TV.nu confirms the channels; Viaplay’s direct event page supplies the Viaplay link.
- No direct V Sport Vinter URL exists in activity sources or the channel catalog.
  The public page shows both schedule rows and the Viaplay link; V Sport Vinter is
  displayed without a link.
- Public page 13 December shows 10 cards, up from 9.


### Le Grand-Bornand men’s mass start — 13 December

- Activity `5f432495-6771-4d9e-8f15-857a30480871` uses the existing group
  `d07e0200-0000-4000-8000-202612100101` and links Sebastian Samuelsson, Martin
  Ponsiluoma, Viktor Brandt, and Jesper Nelin.
- The 14:45–15:30 segment carries SVT1 and SVT Play; the official SVT Play stream is linked.
- Broadcasts `3aac0920-2a23-2139-b5a6-46386cac4571`,
  `6833d368-9033-fa39-8b67-6d82d7cea7b4`, and
  `c105ae3f-996e-bb33-a204-e9512b0f58b9` link to the activity.
- SVT, TV.nu, and IBU confirm the segment, time, stream, and four Swedish starters.
- The public schedule groups the men’s row with the existing women’s event. It adds
  four people; the date remains at 10 cards.


### Davos women’s 5 km heat mass start — 13 December

- Four heat-specific activities use the existing group
  `c6a0981e-e938-480e-ac0d-04931ec3acba`:
  `59dc5c69-5a3c-48fe-aab4-2efb2f384354`,
  `aecf35d7-01a5-41f4-9cf2-9746754aaf84`,
  `c2a5a960-66a2-4f35-addd-1ddb05d42def`, and
  `e263ed95-c632-4b90-ae7f-aea89e2a7188`.
- Moa Ilar and Emma Ribom start in Heat 2 at 14:18; Linn Svahn starts in Heat 3 at
  14:36; Maja Dahlqvist, Johanna Hagström, and Jonna Sundling start in Heat 4 at 14:54.
- Heat 2 runs to 14:36 and Heat 3 to 14:54, using the next official heat start as an
  18-minute estimated end. Viaplay Heat 4 runs to 15:12; the Viaplay Sport segment ends
  with its broadcast at 15:00.
- The 13:55–15:30 Viaplay coverage maps to the three Swedish heats. The 14:00–15:00
  Viaplay Sport coverage maps to all three; heat 4 has its own shorter channel segment.
- Broadcasts `72f46fc6-b08b-303e-90f2-452847e58add`,
  `ad749c93-2f45-8734-aec4-a06ac017e5ca`, and
  `81e8f8cd-7bf6-8731-8380-9bce95252496` link to the matching heat activities.
- FIS confirms the complete start list and heat times; TV.nu and Svenska Skidförbundet
  confirm the channels. Viaplay’s direct event URL and the Viaplay Sport channel catalog
  resolve the public stream links.
- Public page 13 December shows all four heat rows and all six participants with ages,
  clubs, and profiles. The date count changed from 10 to 11 cards.

### Titisee-Neustadt women’s large hill — 13 December

- Activity `bcd9c82a-5918-4136-abd9-2f8e8f47c77d` is in group
  `8a96fba7-fac9-431b-97be-4b7f8658da5e` and links Frida Westman.
- The published activity is 11:50–14:00 on Viaplay, under Backhoppningslandslaget.
  FIS confirms Frida in the start list; TV.nu and Viaplay list the local broadcast at 11:50.
- Broadcast `41b55dc5-c167-203f-a5d9-9997a12714a5` links to the activity.
- The imported broadcast timestamp renders one hour later after applying its time zone.
  The activity follows the TV schedule; the original broadcast time was left unchanged.
- Public page 13 December shows the event, 11:50–14:00, Viaplay, Frida’s profile,
  age, and club. The date count rose from 11 to 12 cards.

### CHI Geneva Rolex Grand Prix — 13 December

- Activities `c25bb81c-382b-41cc-992a-f183e3381660` and
  `7858d78e-8f32-4b90-96b6-06db4959a3e1` use new group
  `2da3ff99-8896-4ba2-9421-b38d3b3c701c`.
- Both link Henrik von Eckermann and use the existing Equestrian tour organization.
  No matching equestrian NationalTeam entity exists.
- HBO Max covers 14:40–17:30; Viaplay covers 14:45–17:35. TV.nu confirms starts;
  Sendeplan independently confirms the Viaplay window in Danish time.
- Broadcasts `9583d80f-f662-303a-85d4-3670251b1b2f` and
  `9c809b38-98dc-3132-b62a-8b93639f057a` link to the matching activities.
- The official event starts at 14:45. Henrik is start number 12, but the official list
  provides no individual start time, so no detail activity was created.
- Provider pages show 13:40 and 13:45 without time zones; local schedule sources show
  14:40 and 14:45. The activities use the Swedish local broadcast windows.
- The old HBO Max redirect was replaced with the direct event URL:
  https://www.hbomax.com/se/en/sport/2026-12-13/894a97c0-935e-5929-9f3c-8dff41e68d92
  The public card renders both provider links, with correct times and participant data.
- The public page shows both channel windows, stream links, and Henrik’s age, club,
  and profile in one group card. The date count rose from 12 to 13 cards.

### Unresolved organization markers — 13 December

- `95b5126a-740a-4933-a6bd-7baf93564878` remains visible and unprocessed. Its known
  organization, Cycling, is now saved on the broadcast.
- `a193c183-b38b-d238-9c97-451fc90e83f6` remains visible and unprocessed. Its known
  organization, Sailing, is now saved on the broadcast.

## Broadcast outcomes

- bf0c4602-ae31-823e-97cc-4fd17ea6f7c7 — Processed: Linked to activity
  45040135-9f76-445e-8a89-380576ab4ec0; hidden and marked processed.
- 43603a50-2b95-373e-ac4e-e232bd95c90c — Processed: Linked to activity
  22872620-bcf6-4450-9c0f-ee94376e7013; hidden and marked processed.
- b92f9b9b-7e1b-7636-be0b-0fcfe209641a — Processed: Linked to activity
  22872620-bcf6-4450-9c0f-ee94376e7013; hidden and marked processed.
- 6969a92a-d466-053c-aa75-cb1909f1fbf2 — Rejected: Official FIL start lists show no Swedish
  entries in the identified luge event.
- bdc20254-1629-fc33-85c5-9def6ce93946 — Unresolved: Official Ski Classics lists confirm Swedish
  entries, but the complete person records are not ready; organization: Längdlandslaget.
- 9d18f013-e136-a231-ae4d-c1f77f5d84b0 — Unresolved: Official Ski Classics lists confirm Swedish
  entries, but the complete person records are not ready; organization: Längdlandslaget.
- fdb62130-fd32-6131-bb9b-eb82106152e9 — Unresolved: Official Ski Classics lists confirm Swedish
  entries, but the complete person records are not ready; organization: Längdlandslaget.
- 2eb13589-8360-483b-80c1-fc8b22a15ff7 — Rejected: Official FIL start lists show no Swedish
  entries in the identified luge event.
- fbe68cd7-137b-a03b-bee9-d33a0dc3ac4b — Unresolved: Official Ski Classics lists confirm Swedish
  entries, but the complete person records are not ready; organization: Längdlandslaget.
- 4f745990-d521-1339-b057-6b8b5819888a — Unresolved: Official Ski Classics lists confirm Swedish
  entries, but the complete person records are not ready; organization: Längdlandslaget.
- fc45e484-6311-543a-9a1a-cc30a194b3d7 — Unresolved: Official Ski Classics lists confirm Swedish
  entries, but the complete person records are not ready; organization: Längdlandslaget.
- 5b2e6926-76ec-b132-8f0a-5179683e3f39 — Unresolved: Swedish golfers remain in the field;
  round-four participant details and segment mapping need verification; organization: DP World
  Tour.
- 7a31dc0a-f019-5f3f-9420-dd4d5ca9ebdf — Unresolved: Swedish golfers remain in the field;
  round-four participant details and segment mapping need verification; organization: DP World
  Tour.
- fff74c4a-0572-103b-aaa3-f2ec559b8114 — Unresolved: Swedish golfers remain in the field;
  round-four participant details and segment mapping need verification; organization: DP World
  Tour.
- 17f355d3-5160-3c3b-88ec-3909050bf1e7 — Rejected: Official FIS mixed-team start list has no
  Swedish team.
- 501b7df8-261f-7d30-92b0-1660093478d0 — Processed: linked to activity
  07dc71dc-339d-4e1d-8b02-bb63d2b71d3c; hidden and marked processed.
- 4234bb5f-bd7b-c735-a8f4-588a833e8a0e — Processed: linked to activity
  6502f968-5a8e-4e23-972c-716771f03da1; hidden and marked processed.
- fd45d2d5-cef6-4e33-8131-d0a912606815 — Processed: linked to activity
  6502f968-5a8e-4e23-972c-716771f03da1; hidden and marked processed.
- b2a4c222-8f87-b639-ab5c-a859147d2dfe — Rejected: Official FIL start lists show no Swedish
  entries in the identified luge event.
- 687aed90-25de-3030-bca2-d5d01a1d43a0 — Rejected: Complete official snowboardcross start lists
  have no Swedish entries.
- 0bd39e32-05fe-ea30-90ab-3d3cf1aa6d3c — Unresolved: Start list has six Swedes, but two required
  Person profiles are missing; organization: Längdlandslaget.
- 430c3adb-4cab-4b3b-9fe2-766af5368864 — Unresolved: Start list has six Swedes, but two required
  Person profiles are missing; organization: Längdlandslaget.
- 7640899c-c018-9031-9e97-e1130b999764 — Unresolved: Start list has six Swedes, but two required
  Person profiles are missing; organization: Längdlandslaget.
- 3c375b72-1390-fd32-a13c-ceee45915d3f — Rejected: Official FIS mixed-team start list has no
  Swedish team.
- b2a9dff0-16c4-f234-85bc-95b9e358ace6 — Rejected: Floorball bronze match is Finland–Switzerland,
  outside Swedish scope.
- f2ab1242-ffb9-ff3d-a0ba-555c34f7b715 — Unresolved: Run 2 qualification is not known yet;
  organization: Alpina Landslaget.
- 41b55dc5-c167-203f-a5d9-9997a12714a5 — Processed: linked to activity
  bcd9c82a-5918-4136-abd9-2f8e8f47c77d; hidden and marked processed.
  Frida Westman is on the official women’s large-hill start list.
- d52c3d1c-33b5-7432-af92-8b37cf1bca39 — Unresolved: Run 2 qualification is not known yet;
  organization: Alpina Landslaget.
- 29c2ba1a-63ec-ff31-b952-7d61e04b9447 — Unresolved: Run 2 qualification is not known yet;
  organization: Alpina Landslaget.
- 445b08f0-0947-2c34-8b44-8fb4b161f9ae — Unresolved: Truls’s later final depends on the semifinal
  result; organization: Table Tennis.
- d9fccb21-c454-ee3a-bfa9-6b462e9e9ff9 — Rejected: These windows cover the women’s Glasgow race;
  the official entry list has no Swedes.
- 0d77f140-f208-d234-918d-0d3fcd1b5f51 — Rejected: These windows cover the women’s Glasgow race;
  the official entry list has no Swedes.
- 42b81329-7143-d336-964b-0867cb8d146f — Unresolved: Exact UTS match and Swedish participant are
  not confirmed; organization: Tennis.
- 72f46fc6-b08b-303e-90f2-452847e58add — Processed: linked to activities
  `59dc5c69-5a3c-48fe-aab4-2efb2f384354` and
  `aecf35d7-01a5-41f4-9cf2-9746754aaf84`, plus
  `c2a5a960-66a2-4f35-addd-1ddb05d42def`; hidden and marked processed.
- ad749c93-2f45-8734-aec4-a06ac017e5ca — Processed: linked to activities
  `59dc5c69-5a3c-48fe-aab4-2efb2f384354` and
  `aecf35d7-01a5-41f4-9cf2-9746754aaf84`, plus
  `e263ed95-c632-4b90-ae7f-aea89e2a7188`; hidden and marked processed.
- 81e8f8cd-7bf6-8731-8380-9bce95252496 — Processed: linked to activities
  `59dc5c69-5a3c-48fe-aab4-2efb2f384354` and
  `aecf35d7-01a5-41f4-9cf2-9746754aaf84`, plus
  `e263ed95-c632-4b90-ae7f-aea89e2a7188`; hidden and marked processed.
- d300134a-85bb-163a-ad92-9b1ac357ae0a — Rejected: These windows cover the women’s Glasgow race;
  the official entry list has no Swedes.
- 9583d80f-f662-303a-85d4-3670251b1b2f — Processed: linked to activity
  c25bb81c-382b-41cc-992a-f183e3381660; hidden and marked processed.
  Henrik von Eckermann is on the official Rolex Grand Prix start list.
- 1444fc8d-f7da-e732-9d67-ad3142145acc — Unresolved: Current ISU entries have not been verified;
  organization: International Skating Union.
- 3aac0920-2a23-2139-b5a6-46386cac4571 — Processed: linked to activity
  5f432495-6771-4d9e-8f15-857a30480871; hidden and marked processed.
- 6833d368-9033-fa39-8b67-6d82d7cea7b4 — Processed: linked to activity
  5f432495-6771-4d9e-8f15-857a30480871; hidden and marked processed.
- c105ae3f-996e-bb33-a204-e9512b0f58b9 — Processed: linked to activity
  5f432495-6771-4d9e-8f15-857a30480871; hidden and marked processed.
- 9c809b38-98dc-3132-b62a-8b93639f057a — Processed: linked to activity
  7858d78e-8f32-4b90-96b6-06db4959a3e1; hidden and marked processed.
  Henrik von Eckermann is on the official Rolex Grand Prix start list.
- 9b0d6319-15d4-1334-8b1d-7ad83307b1f9 — Rejected: Official Itapema semifinal schedule has no
  Swedish pair in this match.
- ddcc1ab0-1fa4-b932-8a1f-6cc89e4b032a — Unresolved: David Risberg is on the official men’s list,
  but lacks a verified Person profile; organization: Cycling.
- 95b5126a-740a-4933-a6bd-7baf93564878 — Unresolved: David Risberg is on the official men’s list,
  but lacks a verified Person profile; organization: Cycling.
- c55689db-f300-fd33-a07f-628c57beda54 — Rejected: Official FIS men’s large-hill start list has no
  Swedish entries.
- 1a377006-d934-383e-9427-4e790b0c6eb0 — Processed: Linked to activity
  c9661458-cf79-4524-b801-be872756e10f; hidden and marked processed.
- 14d3407e-b649-3c36-8298-72bce5c97192 — Processed: Linked to activity
  6810264f-66b0-43e3-ad0e-5072c70ceae3; hidden and marked processed.
- a993e0d2-f639-9f36-b0a5-831a3ce654fb — Processed: Linked to activity
  6810264f-66b0-43e3-ad0e-5072c70ceae3; hidden and marked processed.
- 6c751721-3e2a-b03f-b247-cef06b44441a — Processed: Linked to activity
  6810264f-66b0-43e3-ad0e-5072c70ceae3; hidden and marked processed.
- a193c183-b38b-d238-9c97-451fc90e83f6 — Unresolved: Final-series race and Swedish team
  participation remain unverified; organization: Sailing.
- bfe0aec1-bc23-d234-bbd3-70879603c0fd — Processed: Linked to activity
  72136b88-89c3-48df-9248-320b01cab9a3; hidden and marked processed.
- 716c19ed-e798-7633-8d51-be8a7b486d32 — Processed: Linked to activity
  72136b88-89c3-48df-9248-320b01cab9a3; hidden and marked processed.
- 8b02755f-6abb-c33c-9e15-d3f54d7f6bff — Unresolved: Q-School field and Swedish participation have
  not been verified; organization: PGA Tour.
- 3a786358-9145-b73e-8574-84fa99c65bff — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Alpina Landslaget.
- db9a0713-eba9-0134-9769-674bb71bebc9 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Alpina Landslaget.
- daa6ab12-203c-4d3a-924b-78364f7b007c — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Alpina Landslaget.
- 41545f1c-d4fa-0e3a-9933-81dd9511cbe9 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Snowboardlandslaget.
- 2d184071-20bf-2b33-a50c-0006d23e3fbb — Unresolved: Medal match depends on the semifinal result;
  organization: Beach Volleyball.
- 2a7c6b8c-61f9-ab39-97f8-86bb381694aa — Unresolved: Medal match depends on the semifinal result;
  organization: Beach Volleyball.
- d0d9de9d-68f4-913f-a671-25efb1af3c70 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 4d4017f4-8ea4-8f36-8c97-33a7dd9fd972 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Champions Hockey League.
- 195a36b1-65bf-9f36-83cc-6c56c6d6b9dc — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Skellefteå AIK.
- 098bdfc1-3673-a632-9f29-50c2f2c5f248 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Frölunda HC.
- a387c889-9072-2a3f-a40b-7f19fe0d13ae — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Champions Hockey League.
- 6677765c-2090-2938-882a-a763ec6f2fe3 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- c6119480-e355-ab39-9c08-ff904e96b6d9 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: BK Häcken.
- c3ae284e-d923-0639-bbbf-461a82868082 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Alpina Landslaget.
- 660e06b9-4656-7034-a579-1059e86be259 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Alpina Landslaget.
- 475609f5-c173-a735-9b1e-503b817e8bc6 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Snowboardlandslaget.
- 7ad8f097-2e29-5c33-8885-aeb54ed9b99d — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Snowboardlandslaget.
- b1b51f30-c468-c534-acef-cc90547d8f35 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- ea40bb34-631f-793f-81b1-e5bb50e707ea — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 1cd69300-d5a7-9e3e-87f4-cbd02f17b424 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 13e4f70f-9eda-5835-ab6b-aee8f5c02da6 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- b6220c75-baa1-7a3c-87bd-f2d7d5b0633d — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- db6337ca-8ef0-f231-ba63-0ce6013186e7 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 44e28421-000c-c439-8855-4bbcdc78d288 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 18f27244-ac83-ed3b-9331-df0f7a373c55 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 74764202-af17-7836-badb-a8d4a28a1c10 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Alpina Landslaget.
- 8890b6a6-0b8f-063f-b99f-c9d729c3724d — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Alpina Landslaget.
- d702e4a7-9560-1736-bda8-2fec1aa403ad — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Alpina Landslaget.
- 02fcaca9-aebb-933f-8997-45f870d4875b — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Alpina Landslaget.
- 12971a54-81b1-8f35-983f-fa4eec6942ad — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- dad30e75-e22a-2f3e-8718-f10cc6cc6ccc — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 7ccc1555-bf55-3230-9693-bc7c7250b931 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: World Snooker Tour.
- d9c933b6-141b-5136-be0a-d3e4678f5d2b — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: World Snooker Tour.
- 74c67bf8-73a8-713e-9822-651d69255394 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 0e2839ab-f537-2c33-937d-5f199d72a413 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- f60c6278-8a8d-bf38-8267-ec801f66b529 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: Backhoppningslandslaget.
- a3fd6921-a362-e130-898c-154775a93d86 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: PGA Tour Champions.
- 3354b4eb-42d2-b837-a0f3-9fa2cbe68390 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: World Snooker Tour.
- 6156bd90-2f3b-a03d-acf4-5c7d21f11c02 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 491c9260-52bc-2c3f-b426-fe3efec427b2 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 3c269f38-6a63-0d36-9106-866a74e53048 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- ec16c14e-87b3-7f3d-b1f3-0379f893ed9b — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- c7e15d22-5f3e-ba34-ba55-103acca4b734 — Rejected: Generic final listing has no identified sport,
  event, or participant context.
- 6f17dfad-52d9-983f-8958-bdb4c0bd28b8 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- df3da9cf-ca16-9d39-8678-1e3df378b187 — Rejected: Generic final listing has no identified sport,
  event, or participant context.
- 28acf2f1-f278-b531-ab8e-2b36ef86d7cd — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 13fc2356-4000-623e-8115-bebd4dd650d2 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- d2ab7800-9b74-933a-8b72-d5582c59af6c — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- b3cc262d-fd16-9c3a-b84d-b0af5c78adba — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 9de76570-f42b-d130-95a7-cb104a269ba6 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- fe1b44b5-3ac9-5a3d-983c-e9877f46d53f — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- f496ccaa-2b73-773e-8af4-6fe52c750286 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 1f7662fb-cfa9-c539-961d-76786e0ed815 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- ff9b4e96-dbf7-d530-80e7-d20698c0845a — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- b233259f-edf2-a43d-afbe-72f79ed5a894 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 9d73f25d-d94f-c838-bb44-fe2b381ac248 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 20ccb064-58b5-f033-b481-f6c8ee7ffc24 — Rejected: Foreign-team fixture with no Swedish team
  named.
- 0f03510f-c566-ec34-b8c9-a5883940de8c — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 1ff8f5b1-e4aa-7839-b43f-1e7852c5fe3c — Rejected: Studio or highlights programme, not a sporting
  event.
- 7683506a-f4eb-cb35-bdcc-76e25d6104cd — Rejected: Foreign-team fixture with no Swedish team
  named.
- 1f296d9e-4dcd-a93b-8eed-0277d0b7c204 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 1173ba06-2175-f533-9872-385f4cbb48f9 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 1c7b0296-a5a8-9b3b-9f07-f001c84abeaf — Rejected: PDC’s complete first-round schedule lists no
  Swedish player in these sessions.
- 4e1a85a2-a0e5-5931-b655-5df622719ad8 — Rejected: PDC’s complete first-round schedule lists no
  Swedish player in these sessions.
- c03224ab-6a61-ee38-b398-1771d5dc416b — Rejected: Foreign-team fixture with no Swedish team
  named.
- 01b172b3-3602-e03f-bfcb-22b57513ad29 — Rejected: Domestic Swedish league fixture outside the
  event feed scope.
- 32780734-6eb8-1035-be39-85b694049d9f — Rejected: Domestic Swedish league fixture outside the
  event feed scope.
- cfe3c1fd-cdc5-b63e-9276-a7fade16d1f8 — Rejected: Domestic Swedish league fixture outside the
  event feed scope.
- 4c512b54-4612-6831-b549-30be8035650c — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 0a7542f9-880c-0a30-839f-fe1d22a8eb5d — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- c2a1f685-b615-fe3c-8a49-1f9e82e60390 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 8c27311d-61bc-613e-bdcc-05952c63e4a3 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 664ca3a7-f4e0-b53b-9dcb-549f9f2bcd82 — Rejected: Domestic Swedish league fixture outside the
  event feed scope.
- c4bb2269-4692-6031-b1e2-af5625470461 — Rejected: Foreign-team fixture with no Swedish team
  named.
- 363832e6-eed9-9832-9fb5-9f685a590b45 — Rejected: Studio or highlights programme, not a sporting
  event.
- e29d66fb-d3ee-8d3a-8758-d5ca5d9d7e50 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- da3ad334-12b4-5f31-8db9-b299ad1909d6 — Rejected: Foreign-team fixture with no Swedish team
  named.
- 3f979a10-52e8-e53f-9139-391bb10c571e — Rejected: Foreign-team fixture with no Swedish team
  named.
- acd8341e-5d16-9b35-9620-32e6b7ad2574 — Rejected: Foreign-team fixture with no Swedish team
  named.
- 9628043b-9c9e-1230-9c4a-2eac324aff83 — Rejected: Domestic Swedish league fixture outside the
  event feed scope.
- f161e5c7-14f1-3439-8ba9-12c2e7d7e477 — Rejected: Domestic Swedish league fixture outside the
  event feed scope.
- f62f374a-ffd8-d434-9f19-aef0e481cf73 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 71dea643-47a9-e53b-9c73-a4fc8f4240f2 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- d5b4af58-c328-7c37-bb78-fc2f8c476446 — Rejected: Domestic Swedish league fixture outside the
  event feed scope.
- 3f38a4b3-ca19-603d-921f-948e62f44898 — Rejected: Domestic Swedish league fixture outside the
  event feed scope.
- 295e64f6-1e8d-ad3d-8ce1-5ba3cb491e4b — Rejected: Domestic Swedish league fixture outside the
  event feed scope.
- fc7043c2-d493-f43b-af88-9e4f550a3fd6 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 56751239-caee-2b3a-9c74-90ea498c8ba5 — Rejected: Domestic Swedish league fixture outside the
  event feed scope.
- d4d81831-b46e-d337-b106-dd3c9f7715ef — Rejected: Domestic harness racing recap, not an
  international event.
- 94f7c3d5-0809-8235-977c-616d31671350 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 39a0ce77-cadd-c130-8531-031f0fe0db44 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 062d22ca-5505-2834-ba1d-2729cc3dfbf5 — Unresolved: Event or Swedish participation is not
  conclusively resolved; organization: not identified.
- 913c9d71-ec5c-4533-92f6-616cdae68d85 — Rejected: PDC’s complete first-round schedule lists no
  Swedish player in these sessions.
- 86187f98-1e1a-e73e-ba5b-d9f2f3e7a75d — Rejected: PDC’s complete first-round schedule lists no
  Swedish player in these sessions.
- dd0ae28c-a4a5-a439-8ad9-8dd6492cebe7 — Rejected: PDC’s complete first-round schedule lists no
  Swedish player in these sessions.
- 7435783d-f8d8-bd30-ae05-5a7b5b824fd4 — Rejected: Studio or highlights programme, not a sporting
  event.
- 5214cdd4-1f14-6331-9c69-0ea0ecb6d6bb — Rejected: Foreign-team fixture with no Swedish team
  named.
- dcd73bfe-d506-0737-a927-726ef87e4122 — Rejected: Foreign-team fixture with no Swedish team
  named.
- 188a71b9-5a8d-5b31-9704-97ce98a7a6f0 — Rejected: Domestic Swedish league fixture outside the
  event feed scope.

## Follow-up notes

- V Sport Vinter has no direct URL in activity sources or the channel catalog. Its
  schedule row is public but has no stream link; the Viaplay row is linked.
- Titisee-Neustadt sources list 11:50 local. The imported timestamp renders one hour
  later with its stored time zone. The activity uses 11:50; the broadcast timestamp
  was left unchanged.
- CHI Geneva provider pages show 13:40 and 13:45 without time zones, while local
  schedule sources show 14:40 and 14:45. The activities use Swedish local times.
  Henrik’s official start number is 12, but no individual start time is published.
- The HBO Max activity and broadcast links were updated to the direct, date-specific
  Geneva event page. The public card shows the corrected link.
- Two unresolved broadcasts gained known organization markers: Cycling and Sailing.
