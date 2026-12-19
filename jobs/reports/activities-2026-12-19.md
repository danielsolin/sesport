# Activities — 2026-12-19

Run started: 2026-12-19 01:11:33 UTC. Snapshot captured at 01:13:15 UTC.
Database: `sesport`, accessed with `bin/dbc.sh`.

The starting snapshot contained 142 visible broadcasts across 19–25 Dec, including
previously processed rows. Final outcomes are 22 Rejected, 7 Processed, and 113
Unresolved. Database read-back confirms each snapshot ID has exactly one expected
state: all 22 rejected rows are hidden; all 7 processed rows are linked to exactly
one matching activity, processed, and hidden; all 113 unresolved rows remain visible
and unprocessed, with an organization marker. Nineteen known organization markers
were added to unresolved rows. Rejected rows were changed only in `hidden_at`.

## Processed broadcasts and activity changes

### Val Gardena downhill — 19 Dec

- Reused group `e6161226-1216-4261-8000-000000000002`.
- Created published `Störtlopp` activity `90ecccef-c39a-4a91-b907-148822257a2c`,
  Viaplay, 11:50–14:15 CET.
- Created published `Störtlopp` activity `6d9996ab-0199-4bd0-a292-b9f295d5e719`,
  Viaplay Sport, 11:50–13:30 CET.
- Both activities link Felix Monsén. The complete FIS downhill start list includes
  him; the official event start is 12:00 CET.
- Processed and hid broadcasts:
  - `b233259f-edf2-a43d-afbe-72f79ed5a894`
  - `19aef2fa-c4bc-a230-8ae5-3b09cbef2ea2`
  - `9d73f25d-d94f-c838-bb44-fe2b381ac248`
- FIS programme, the complete start list, TV.nu ranges, and the direct Viaplay link
  are saved on the activities.

### London International Horse Show — 20 Dec

- Reused group `8df31b6a-2d50-2e2d-8a9d-0f921d12b0ea`.
- Updated Sjuan activity `198bd79a-26ba-044d-6791-2ab33b3e7423` to channel
  `Sjuan`, retaining 15:20–18:00 CET.
- Created published TV4 Play activity `8fc4dc09-98de-4ce0-b8e1-b8198055ccf8`,
  15:20–17:45 CET. Both activities link Amanda Landeblad.
- Processed and hid current TV4 Play broadcast
  `190e853f-d175-c13f-b37d-6f8d5d471b4c`.
- Moved the existing processed and hidden TV4 Play broadcast
  `abdd9f8d-3411-2b3f-a2d6-7e3217b46ea0` to the new TV4 Play activity.
- The Sjuan and TV4 Play ranges remain separate because their listings end at
  different times. The group still renders as one public card.

### Antwerp cyclocross — 19 Dec

- Created group `7fe19f2f-00e0-4efe-ac76-90ee5e85cf40` and published activity
  `24096008-8af1-4dc2-9fab-20738d9ff280`, `Damer`, 13:30–15:00 CET.
- Linked Ida Ullstrand (SWE). The complete official women’s start list names her;
  her birth date, current CK Hymer team, and documented Kolmårdens club are saved.
- Processed and hid broadcasts:
  - `1173ba06-2175-f533-9872-385f4cbb48f9` — HBO Max.
  - `f703ff85-1b8b-8239-9908-8ab4921002be` — Eurosport 2.
- Direct HBO Max event URL returned 404. Removed that stale activity link; the public
  card now resolves HBO Max through the active channel catalogue URL, HTTP 200.

### Koksijde cyclocross — 20 Dec

- Created group `e5e7c13c-5931-48ee-a23a-114b8ed96645` and published activity
  `2881d532-e98f-4986-b0d2-9bb154fac033`, `Damer`, 13:30–15:00 CET.
- Linked Ida Ullstrand (SWE), confirmed in the complete official women’s start list.
- Processed and hid HBO Max broadcast `755652d5-e58d-6435-a436-a4ac6e27acc5`.
- Direct HBO Max event URL returned 404. Removed that stale activity link; the public
  card resolves the provider through the active Max channel catalogue, HTTP 200.
- Two Eurosport 2 rows remain unresolved: their time ranges match the event, but
  both titles still say `Ostrava` and may be replays.

### PNC Championship Round 1 dashboard correction — 19 Dec

- Updated existing activity `ecc74e55-4f25-4581-a2b5-1c9515fe38ce`.
- Removed the obsolete note that start times would be published later. Added
  Annika Sörenstam at 16:15 CET and Henrik Stenson at 17:20 CET, linked to the
  official PGA TOUR tee-times page.
- No activity card was added or removed. The public date still has six cards.

## Rejected broadcasts (22)

Each listed row was hidden after the cited complete list, result, or fixture context
showed it outside this job’s scope.

### St. Moritz women’s Super-G — no Swedish entrant in the complete FIS list (3)

- `f496ccaa-2b73-773e-8af4-6fe52c750286`
- `1a5250de-7022-5836-a865-63151aa06e14`
- `1f7662fb-cfa9-c539-961d-76786e0ed815`

### Ramsau Nordic combined — complete FIS lists have no Swedish entrants (4)

- `6f17dfad-52d9-983f-8958-bdb4c0bd28b8`
- `d2ab7800-9b74-933a-8b72-d5582c59af6c`
- `8c27311d-61bc-613e-bdcc-05952c63e4a3`
- `e29d66fb-d3ee-8d3a-8758-d5ca5d9d7e50`

### Scottish Open final — complete 2026 draw has no Swedish entrant (2)

- `cad0f876-398c-403d-b355-7ca5de180018`
- `919c6219-f660-ad30-8e97-046d84355fda`
- The [official 2026 draw](https://www.worldsnooker.com/tournaments/scottish-open/)
  has no Swedish entrant.

### EHF Women’s Euro medal matches — Sweden was eliminated earlier (3)

- `448aa65f-9783-9334-aff4-3bddf611e2dd`
- `c9a2b93b-ed35-be37-beea-0702d40b00e9`
- `e80fbd4a-a235-123e-a9ff-abbb3712067e`
- The [EHF eliminated teams list](https://ehfeuro.eurohandball.com/women/2026/teams/)
  confirms Sweden had exited before the medal matches.

### Foreign club and league fixtures — no Swedish club or national team (3)

- `3782190c-1215-4032-b601-f60f5cf2f94d` — TPS–Kärpät.
- `8579f201-21bf-8338-a962-47d1b7a1b3e3` — Sporting–Estoril.
- `24748760-898a-223d-9e2b-5eb8a97e4089` — Italian Super Cup final.

### Foreign WTGL fixture (1)

- `e4f3bf43-2055-1a39-a3eb-13741b0c1f2e` — Los Angeles Golf Club–Motor City.

### Foreign NBA fixtures (5)

- `771c557a-e1fa-8237-8959-6cf9c413cbe8`
- `47ae048e-20f3-293c-bd23-83175440236c`
- `12181f39-9c68-7b30-b050-4683e1994e37`
- `095ae240-66e6-b137-a9f4-d86143ab6dd9`
- `04fdf482-3f20-b83d-a2ac-d0b11e3eb5c6`

### Studio preview (1)

- `ba89abb3-8efc-2e30-9e47-62b3478ffe94` — Premier League Preview.

## Unresolved broadcasts (113)

All remain visible and unprocessed. The organization counts below account for all
113 rows. Nineteen missing organization markers were filled during this run.

| Organization | Rows | Remaining evidence gap |
| --- | ---: | --- |
| PDC / WDF | 27 | Official draw does not map Swedish players to the listed session. |
| Alpina Landslaget | 23 | Complete Swedish start lists remain unverified. |
| Cycling | 18 | Entry lists or exact broadcast mappings remain uncertain. |
| International Luge Federation | 10 | Entries or session mapping remain unverified. |
| European Shooting Confederation | 6 | Swedish entries or event mapping remain unverified. |
| Längdlandslaget | 6 | Complete entries, segment mapping, or person records remain uncertain. |
| Luge Federation | 5 | Complete Swedish entry list or session mapping remains unverified. |
| World Snooker Tour | 4 | Swedish participation or match mapping remains unverified. |
| WTGL | 3 | Team or Swedish player participation is not confirmed. |
| ESC | 2 | Complete Swedish entry list or exact event mapping is unverified. |
| Skeletonlandslaget | 2 | Complete Swedish entry list or exact event mapping is unverified. |
| Skicrosslandslaget | 2 | Broadcast dates conflict with the official FIS programme. |
| Snowboardlandslaget | 2 | Complete official Swedish entry list remains unverified. |
| Freeskilandslaget | 2 | Complete Swedish entry list or exact event mapping is unverified. |
| FIS | 1 | Complete official Swedish entry list remains unverified. |

Cycling conflicts needing later review:

- Koksijde women `2e434265-bcd8-3b34-8465-57e77fe34f31` and men
  `7ba94e2d-7292-b831-9e7d-b7c5bf35b3b8` retain `Ostrava` in their titles.
- Antwerp Eurosport 2 rows `c2a1f685-b615-fe3c-8a49-1f9e82e60390`,
  `c876c698-e172-b934-986e-bceeb3444844`, and
  `71dea643-47a9-e53b-9c73-a4fc8f4240f2` have late or brief windows without a
  confirmed live mapping.

## Public and admin verification

| Public date | Before Step 4 | Final | Explanation |
| --- | ---: | ---: | --- |
| 19 Dec | 4 | 6 | Val Gardena and Antwerp added one card each. |
| 20 Dec | 5 | 6 | Koksijde added one card; London remains one grouped card. |

- [19 Dec public page](https://sesport.se/?date=2026-12-19) and
  [20 Dec public page](https://sesport.se/?date=2026-12-20) returned HTTP 200.
- Antwerp shows Ida’s age, club, working profile link, and Swedish flag. The flag
  asset returned HTTP 200. Koksijde shows the confirmed HBO Max segment.
- London shows separate Sjuan 15:20–18:00 and TV4 Play 15:20–17:45 schedule rows.
- PNC Round 1 displays the sourced 16:15 and 17:20 start times.
- The authenticated Admin Dashboard shows no upcoming activity issues, open todos,
  current AI alerts, or pending, running, or failed imports. The latest broadcast
  import completed with 9 rows.

## Evidence sources

Official event and broadcast sources were saved on the corresponding activities.
Complete start lists, participation records, and profiles use the matching source
types in the database.

Source kinds include `ActivityEvidence`, `ParticipationEvidence`,
`ParticipantStartEvidence`, `PersonFacts`, and `StreamLink`.

- [FIS Val Gardena programme](https://www.fis-ski.com/DB/general/event-details.html?eventid=62941)
- [FEI London schedule](https://www.fei.org/events/2026_CI_0034/London-Excel)
- [LHS masterlist](https://londonhorseshow.com/wp-content/uploads/Showjumping-27112026.pdf)
- [TV4 20 Dec schedule](https://www.tv4.se/tabla/2026-12-20)
- [Antwerp programme](https://www.ucicyclocrossworldcup.com/en/calendar/2026-2027/antwerpen-2)
- [Koksijde programme](https://www.ucicyclocrossworldcup.com/nl/kalender/2026-2027/koksijde-3)
- [TV.nu Antwerp HBO listing](https://www.tv.nu/s/p_1645020_20261219)
- [TV.nu Antwerp Eurosport listing](https://www.tv.nu/s/e_5031060_20261219)
- [TV.nu Koksijde HBO listing](https://www.tv.nu/s/p_1645027_20261220)
- [Ida Ullstrand profile](https://cyclingflash.com/profile/ida-ullstrand)
- [CK Hymer women’s team](https://ckhymer.com/dam-elit/)
- [SCF](https://scf.se/cykelcross/wp-content/uploads/sites/4/2021/11/Resultat-CX-SM.pdf#page=10)
- [PGA TOUR R1](https://www.pgatour.com/tournaments/2026/pnc-championship/S2026600/tee-times)
- [Max sports catalogue](https://www.max.com/se/sv/sports)
