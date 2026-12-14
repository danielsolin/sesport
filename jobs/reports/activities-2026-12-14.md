# Activity run report — 2026-12-14

## Run

- Started: 2026-12-14 02:42:44 UTC (03:42:44 Europe/Stockholm).
- Database: `sesport` on `127.0.0.1:15285`, read from `.env` via `bin/dbc.sh`.
- Starting snapshot: 120 visible broadcasts; all were unprocessed.
- Final outcomes: 41 rejected, 8 processed, 71 unresolved.
- A read-back matched all 120 starting IDs to exactly one outcome. No status
  mismatches or extra visible IDs were found.
- No code, assets, schema, configuration, or deployment were changed.

## Created or changed activities

All times are Europe/Stockholm. The 9 activity rows were published, grouped,
linked to their source broadcasts, and read back with an event source and a
direct provider stream link.

### Handbolls-EM

- Reused group `bf03b54e-1e33-4a66-bf07-fe6108882fca`.
- `Frankrike–Sverige`: activity `a264fae4-8b39-4b21-8b87-59a8dd8a0d60`,
  15 Dec 17:55–19:30, Viaplay Sport; broadcast
  `53a66733-bc68-d331-8b4c-334a56488346`.
- `Polen–Sverige`: activity `99c8aeda-00a3-4cbe-a382-6a46569d557d`,
  16 Dec 20:25–22:00, Viaplay Sport; broadcast
  `f34c365c-8071-de32-9ba1-6b042c9fd072`.
- Both activities link the latest official 18-player Swedish EM roster as
  provisional participants. Public Swedish descriptions say the match squad
  will replace it when published.

### Lyon–BK Häcken

- Activity `4b091cda-0bde-406b-8825-c21205bad35e` in existing group
  `0114eabb-fe44-4af2-b45d-851d3d0ac468`; group end date extended to 16 Dec.
- 16 Dec 20:55–23:00, TV4 Play; broadcast
  `c6119480-e355-ab39-9c08-ff904e96b6d9`.
- Linked 14 current Swedish members of BK Häcken's official squad.
- The exact TV4 listing was not present on TV.nu; the time follows the ingested
  broadcast window. The activity retains that source and the TV4 stream link.

### F1H2O in Sharjah

- Created group `ad4898c3-77c7-4ab2-b1e2-92c2af63dcaf` and championship
  organization `a1949b83-bf47-4164-8e4a-62f7352f8eae`.
- `Kval`: activity `fdc25113-25a2-49bf-addf-5e1d14a336a3`,
  19 Dec 07:05–08:05; broadcast
  `3c269f38-6a63-0d36-9106-866a74e53048`.
- `Sprintlopp 1`: activity `3e8e6331-4004-4a20-aad2-e848cef43c91`,
  19 Dec 12:10–12:25; and `Sprintlopp 2`: activity
  `aa0cf9d0-cffa-45fc-adfa-b1a0b038357b`, 12:50–13:05. Both link broadcast
  `0f03510f-c566-ec34-b8c9-a5883940de8c`.
- `Grand Prix`: activity `99e8db68-4788-436f-b155-9a1e20730a56`,
  20 Dec 12:00–13:15; broadcast
  `2a3c1a82-ece2-0935-97a7-291aa7d0c836`.
- All four activities link Jonas Andersson and Erik Stark as active
  participants and Team Abu Dhabi as their team. Added Jonas's boat-racing
  profile and updated the team and driver profiles from official F1H2O sources.

### PNC Championship

- Created group `75055ee2-68b2-48bc-a9df-4233b526b4f3`.
- `Rond 1`: activity `ecc74e55-4f25-4581-a2b5-1c9515fe38ce`,
  19 Dec 19:00–20 Dec 00:00, HBO Max; broadcast
  `94f7c3d5-0809-8235-977c-616d31671350`.
- `Rond 2`: activity `a4d6e786-2a5f-40f3-92bc-3156a6f74b0a`,
  20 Dec 17:30–22:30, HBO Max; broadcast
  `f1bc35f4-7960-2531-bdf8-5e796c479334`.
- Both rounds link Annika Sörenstam and Henrik Stenson. Added Annika's
  person profile, birthdate, Bro-Bålsta Golfklubb link, and sourced facts.
- The official field did not publish player start times, so no detail activities
  were added. The Pro-Am broadcast remains unresolved; official pairings were
  unavailable.

## Research and saved facts

- EHF schedule, Handbollslandslaget roster, and TV.nu schedule support the
  handball fixtures and provisional participants.
- UEFA's fixture release, the BK Häcken squad, and the TV.nu event page support
  Lyon–BK Häcken and its Swedish roster.
- The official F1H2O Sharjah schedule, driver profiles, and team roster support
  event times and participants. UAE schedule times were converted to Stockholm.
- PGA Tour Champions field and preview pages support the PNC entries; TV.nu's
  golf schedule supports both broadcast ranges.
- Official full draws for the Scottish Open and PDC day 6 ruled out Swedish
  participation in those specific broadcasts.
- Sources and evidence types are saved on the corresponding activities,
  broadcasts, participants, and person facts.
- Research did not support changing code or assets. No relevant data problem
  was left for operator correction.

## Verification

- Read back all 9 tracked activities, their group, date, time, channel,
  organization, participant links, source links, and broadcast status.
- All tracked activities were published and have at least one Swedish person.
  Participant totals are 18 per handball match, 14 for Lyon, and 2 per other
  activity. All displayed people have ages, clubs, and profile links.
- Direct requests to `https://sesport.se/?date=YYYY-MM-DD` returned HTTP 200.
  Rendered cards showed the expected event and segment titles, times, channels,
  people, and links on affected dates.
- Public cards before and after processing:

  | Date | Before | After |
  | --- | ---: | ---: |
  | 2026-12-14 | 0 | 0 |
  | 2026-12-15 | 2 | 2 |
  | 2026-12-16 | 1 | 2 |
  | 2026-12-17 | 0 | 0 |
  | 2026-12-18 | 0 | 0 |
  | 2026-12-19 | 0 | 2 |
  | 2026-12-20 | 0 | 2 |

- The 16 Dec increase is one card: the two additions are displayed in the
  existing Handbolls-EM group and the new Champions League group. The 19 and
  20 Dec increases are the new F1H2O and PNC group cards. Card counts count
  groups, not individual activities.
- Authenticated `https://sesport.se/Admin/Dashboard/Index`: no upcoming activity
  issues, no open todos, and no current AI alerts. Latest broadcast import was
  completed; dashboard showed 100 imported.

## Final outcomes

### Rejected — 41 hidden, unprocessed

Reason: the complete official Scottish Open draw contained no Swedish players.

- `c0009966-5463-ee3b-84c0-09223ca21e15`
- `d0d9de9d-68f4-913f-a671-25efb1af3c70`
- `6677765c-2090-2938-882a-a763ec6f2fe3`
- `b1b51f30-c468-c534-acef-cc90547d8f35`
- `ea40bb34-631f-793f-81b1-e5bb50e707ea`
- `44e28421-000c-c439-8855-4bbcdc78d288`
- `18f27244-ac83-ed3b-9331-df0f7a373c55`
- `7ccc1555-bf55-3230-9693-bc7c7250b931`
- `d9c933b6-141b-5136-be0a-d3e4678f5d2b`
- `3354b4eb-42d2-b837-a0f3-9fa2cbe68390`
- `4c512b54-4612-6831-b549-30be8035650c`
- `0a7542f9-880c-0a30-839f-fe1d22a8eb5d`
- `062d22ca-5505-2834-ba1d-2729cc3dfbf5`
- `bfae19b7-0a73-8035-9f82-ad382572ca48`
- `008f1828-3339-b83f-a936-a75e3ad77ed6`
- `b404d83f-ef1d-8b3f-bfa8-c235fc667731`

Reason: foreign fixtures or Finnish domestic hockey; no Swedish national team,
club, or athlete was identified in the broadcast context.

- `2343a4e7-d717-0937-838f-7010fe1af2a9`
- `a91b7019-4ec6-2d3c-80a8-2cdd6623e841`
- `564bbc75-cd0e-a933-a8ac-281da5bab48c`
- `f087812c-dc28-903c-8b24-a0bf3f308f34`
- `73c6a92c-e241-f53a-8ebc-e25290ceb65c`
- `6c8d3f6e-e8d3-0b3e-a5f6-985098c68802`

Reason: domestic Swedish competitions are outside the international-event scope.

- `60e0b1ff-a762-9335-8ef1-a201b8b99455`
- `18896eaf-eddb-f239-82a0-b91f0111f8d3`
- `be517c55-acf3-4a3b-93cd-58f1e39a54e4`
- `3b88cfda-e50d-1a3e-808a-57b3f26bc333`
- `a2a61176-2d99-1338-81d4-e79779f30811`
- `f9e9a530-87a2-6231-b7f4-78f31fd787ab`
- `cb2ef856-49f0-cb3d-aff6-b231a1468b1f`
- `0f321361-a285-023f-9163-3ae96cfc8dff`
- `327fb35a-3466-5f38-a4a8-1d2f3089e104`
- `2f6c78a3-09cc-f53a-9c91-d9f9e1b0ae65`

Reason: PDC day 6 draw contained no Swedish player.

- `d02fca39-08ec-e33b-80a7-06f89abf1c0e`

Reason: timestamp-only Eurosport rows did not identify an event.

- `4d1ac1ad-39e1-7038-9468-f109d6a0fa11`
- `204cfacd-ccc5-fa36-8120-70b4dad379dd`
- `fc9aa511-ceb2-803c-8374-0de0f45cc57f`
- `ff9b4e96-dbf7-d530-80e7-d20698c0845a`

Reason: generic NHL studio programme.

- `127127cf-6ffc-cf3e-983d-fa3f8ad3a8d4`

Reason: TBA placeholder without identifying event details.

- `2d497d15-de42-6531-b48f-65619315c435`
- `4b89b249-3d97-c63c-ac58-468049571013`
- `cf481623-9e7e-0f34-8962-5195278fc620`

### Processed — 8 hidden and linked to activities

- Handbolls-EM: `53a66733-bc68-d331-8b4c-334a56488346` and
  `f34c365c-8071-de32-9ba1-6b042c9fd072`.
- Lyon–BK Häcken: `c6119480-e355-ab39-9c08-ff904e96b6d9`.
- F1H2O: `3c269f38-6a63-0d36-9106-866a74e53048`,
  `0f03510f-c566-ec34-b8c9-a5883940de8c`, and
  `2a3c1a82-ece2-0935-97a7-291aa7d0c836`.
- PNC Championship rounds: `94f7c3d5-0809-8235-977c-616d31671350` and
  `f1bc35f4-7960-2531-bdf8-5e796c479334`.

### Unresolved — 71 visible and unprocessed

Each group below shares its stated reason. Every listed broadcast now has the
organization marker shown in its heading, except CHL broadcasts linked directly
to the named Swedish clubs.

Reason: CHL team lineups were not yet published, so match participation was
unverified. Markers are Champions Hockey League or the named Swedish club.

- `4d4017f4-8ea4-8f36-8c97-33a7dd9fd972`
- `195a36b1-65bf-9f36-83cc-6c56c6d6b9dc`
- `098bdfc1-3673-a632-9f29-50c2f2c5f248`
- `a387c889-9072-2a3f-a40b-7f19fe0d13ae`

Reason: broadcast discipline is known, but a complete official entry or start
list establishing Swedish participation was not verified.

Alpina Landslaget:

- `c3ae284e-d923-0639-bbbf-461a82868082`
- `660e06b9-4656-7034-a579-1059e86be259`
- `74764202-af17-7836-badb-a8d4a28a1c10`
- `8890b6a6-0b8f-063f-b99f-c9d729c3724d`
- `d702e4a7-9560-1736-bda8-2fec1aa403ad`
- `02fcaca9-aebb-933f-8997-45f870d4875b`
- `f496ccaa-2b73-773e-8af4-6fe52c750286`
- `1f7662fb-cfa9-c539-961d-76786e0ed815`
- `b233259f-edf2-a43d-afbe-72f79ed5a894`
- `9d73f25d-d94f-c838-bb44-fe2b381ac248`
- `5e094860-f1ce-7d32-8555-c87a960b7714`
- `bc04ab08-54cb-d534-8f5d-4aa2a0bb174a`
- `21507ea9-3b67-eb3c-9f2b-e1f11b75dfde`
- `e5d7c3e6-719d-923a-8a59-5fb4294541de`
- `15e1458f-00dd-a734-825a-b5c78e1c77cb`
- `ab0cc08d-c9b7-8239-b5bb-33a1328733df`

FIS:

- `12971a54-81b1-8f35-983f-fa4eec6942ad`
- `dad30e75-e22a-2f3e-8718-f10cc6cc6ccc`
- `74c67bf8-73a8-713e-9822-651d69255394`
- `0e2839ab-f537-2c33-937d-5f199d72a413`
- `6f17dfad-52d9-983f-8958-bdb4c0bd28b8`
- `d2ab7800-9b74-933a-8b72-d5582c59af6c`
- `8c27311d-61bc-613e-bdcc-05952c63e4a3`
- `e29d66fb-d3ee-8d3a-8758-d5ca5d9d7e50`
- `410cceb9-b4e5-e939-bb68-1d983f6131ab`

Backhoppningslandslaget:

- `f60c6278-8a8d-bf38-8267-ec801f66b529`
- `1f296d9e-4dcd-a93b-8eed-0277d0b7c204`
- `f62f374a-ffd8-d434-9f19-aef0e481cf73`
- `71601c85-8959-b435-80ff-40c9ada33277`
- `2fdf0696-4714-183f-ac41-7f2d073c7c4e`

Snowboardlandslaget:

- `475609f5-c173-a735-9b1e-503b817e8bc6`
- `7ad8f097-2e29-5c33-8885-aeb54ed9b99d`
- `fc7043c2-d493-f43b-af88-9e4f550a3fd6`
- `39a0ce77-cadd-c130-8531-031f0fe0db44`

Skicrosslandslaget:

- `9de76570-f42b-d130-95a7-cb104a269ba6`
- `fe1b44b5-3ac9-5a3d-983c-e9877f46d53f`
- `c32967c6-4b72-a53f-8dd6-bdba293ac43c`
- `e7666e34-36d9-8e3d-90e1-f2151bf3a877`

Freeskilandslaget:

- `ae3a6f3d-12b9-be38-9814-dba9b741b1d2`

Reason: race entries for the named UCI cyclocross rounds were not verified.
Organization marker: Cycling.

- `1cd69300-d5a7-9e3e-87f4-cbd02f17b424`
- `13e4f70f-9eda-5835-ab6b-aee8f5c02da6`
- `b6220c75-baa1-7a3c-87bd-f2d7d5b0633d`
- `db6337ca-8ef0-f231-ba63-0ce6013186e7`
- `1173ba06-2175-f533-9872-385f4cbb48f9`
- `c2a1f685-b615-fe3c-8a49-1f9e82e60390`
- `71dea643-47a9-e53b-9c73-a4fc8f4240f2`
- `755652d5-e58d-6435-a436-a4ac6e27acc5`

Reason: complete Swedish participant lists for these Ski Classics broadcasts
were not verified. Organization marker: Längdlandslaget.

- `28acf2f1-f278-b531-ab8e-2b36ef86d7cd`
- `13fc2356-4000-623e-8115-bebd4dd650d2`
- `08e792f0-3110-3432-89dd-bf8d35e489b1`
- `4934a0e3-d239-c03d-8407-02fb39cbe64a`

Reason: complete official start lists with Swedish entries were not verified.
Organization markers are International Luge Federation and Skeletonlandslaget.

- `6156bd90-2f3b-a03d-acf4-5c7d21f11c02`
- `491c9260-52bc-2c3f-b426-fe3efec427b2`
- `6850a0ae-6491-ac32-8d97-624a6ef82da2`
- `502e077a-2708-7632-8f33-8c18d41ba24f`
- `b3cc262d-fd16-9c3a-b84d-b0af5c78adba`
- `a23d239e-6895-543e-8a2c-be3dfe755c54`

Reason: Jeffrey de Graaf remained in the event, but his exact 20 Dec match
and broadcast order were not confirmed. Organization marker: PDC / WDF.

- `1cfd7a30-61ee-6332-9ff6-990f5e0ebf74`
- `f5727324-46c5-a539-a5cf-101787ae001f`
- `1fc41b2c-fd89-3e30-86b5-9aaf692ec49e`
- `a26910b4-be5f-8c3a-80d1-ff282379df1c`
- `82b69491-265a-b932-9cbf-cebaf62a5e5d`

Reason: London event class, Swedish starter, and broadcast mapping were not
confirmed. Organization marker: Equestrian.

- `317cced5-4109-313f-9d67-35dfe1ee52aa`
- `abdd9f8d-3411-2b3f-a2d6-7e3217b46ea0`

Reason: the Malta broadcast did not identify a confirmed event and Swedish
entry mapping. Organization marker: European Shooting Confederation.

- `ec16c14e-87b3-7f3d-b1f3-0379f893ed9b`

Reason: the complete playoff lineup was not available. Organization marker: WTGL.

- `9cc652a3-1733-9335-957e-b8c0eec1800a`

Reason: official Pro-Am pairings were unavailable. Organization marker:
PGA Tour Champions.

- `a3fd6921-a362-e130-898c-154775a93d86`
