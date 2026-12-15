# Activity run report — 2026-12-15

## Run

- Started: 2026-12-15 01:03:23 UTC (02:03:23 Europe/Stockholm).
- Database: `sesport`, read from `.env` through `bin/dbc.sh`.
- Starting snapshot: 137 visible broadcasts; all were unprocessed.
- Final outcomes: 42 rejected, 2 processed, and 93 unresolved.
- A read-back matched every starting ID to one outcome. The 93 unresolved broadcasts
  remain visible and unprocessed; the two processed broadcasts are hidden and linked.
- No code, assets, schema, configuration, or deployment were changed.

## Created activity

- Group `8df31b6a-2d50-2e2d-8a9d-0f921d12b0ea`:
  `Världscupen i hoppning: London`.
- Published activity `198bd79a-26ba-044d-6791-2ab33b3e7423`: `Hoppning`,
  20 Dec 2026, 15:20–18:00 Europe/Stockholm, `Sjuan, TV4 Play`.
- Linked and processed broadcasts:
  `317cced5-4109-313f-9d67-35dfe1ee52aa` and
  `abdd9f8d-3411-2b3f-a2d6-7e3217b46ea0`.
- The exact official masterlist lists Amanda Landeblad as the Swedish rider. She is
  linked as an active Person with Equestrian context. Her existing birth date
  (1991-04-07), tier_3 priority, and working Rolex Series profile were retained.
- Created Team `4659a536-7c60-2c35-2def-848298aea5d8` for her current club,
  Strömsholms Ridsportförening, and linked it to Amanda. Her existing Kumla Ridklubb
  relation remains the formative club displayed in the public participant table.
- Added one sourced PersonFacts record. No individual start time was published, so no
  detail activity was created. No tier_0 star change was supported.

### Event and link verification

- FEI schedules the World Cup class on 20 Dec. The Swedish Equestrian Federation,
  TV4, and TV.nu support the Swedish broadcast range of 15:20–18:00.
- The FEI masterlist and federation page support Amanda’s entry, birth date, and
  current club. The club website is saved as the Team entity URL.
- The public card shows the group and segment titles, Swedish description, Amanda,
  age 35, her profile link, and the formative Kumla club. It shows the Swedish flag.
- Sjuan resolves through the channel catalog. TV4 Play resolves to the direct program
  page. The activity has four ActivityEvidence sources, one ParticipationEvidence
  source, and one StreamLink source.

## Broadcast review

### Rejected — 42 hidden and unprocessed

- The full Scottish Open draw had no Swedish player. The three EHF fixtures were
  foreign national-team matches. The WTGL fixture was between foreign teams with no
  Swedish rostered player. The PDC first-round wallchart showed no Swedish player in
  the listed 16–19 Dec sessions.
- Seven Swedish domestic fixtures, eight foreign club or league fixtures, and six
  generic studio, recap, or highlights programmes were excluded from the international
  event scope based on broadcast metadata.
- Saved 21 sources on broadcasts for the official draw, schedules, and team rosters.
  The other exclusions were identified directly from their event and programme metadata.

**Reason:** complete official draw found no Swedish player.
- `05dd22cb-4954-ec34-ae50-496866ebc000`
- `4a05f4f5-c8cf-4e31-bdd2-cf551d936665`
- `4d8d33a5-34bb-673d-8fee-47a47c6391d7`
- `637a54d0-0dd9-f038-aa0b-86bbf388921a`
- `6b3f9a33-05b8-f53a-a3f7-7ea48887e66b`
- `73c33d01-3827-f13f-a523-9f70142f3056`
- `7562bfef-c34b-a837-a2c3-853b53d8d208`
- `c3ae6bf2-db03-9434-a9fa-bc85669d183f`
- `c8b6af0c-6c98-473c-b916-54c395163240`
- `dc492e22-107e-5837-9071-5dd62c3d9a23`
- `f5ae3e0c-c6cb-d430-adc7-9c3672f586d0`

**Reason:** domestic Swedish league or promotion-playoff fixture.
- `00a3018c-65ca-713f-8f6c-dce491e8338c`
- `40f264aa-0e7f-2332-af3c-173f34bdd6e0`
- `6eca8c7b-33a0-1e37-ad9e-37caf2b222a4`
- `832a2f53-8be8-d634-accc-4bf904d96387`
- `9010b9c8-5058-1732-b61d-d4c7da733479`
- `9a66da13-1e21-2737-ad93-baffa439f583`
- `e990b1fe-0eed-a03d-b498-90591d2bd1cd`

**Reason:** foreign WTGL fixture; no Swedish players on either team.
- `b45ec2c2-4d46-a936-ba11-8be06465b42f`

**Reason:** foreign club or league fixture outside Swedish eligibility.
- `1c20f73d-ca6a-353b-8515-48ad5a3e1fe0`
- `1e4d6416-238c-163a-865e-4d1e5e94375c`
- `7fe2e618-98eb-673d-8ab6-bb2ad5ce6912`
- `87d028c3-b95d-823b-a282-9c1c2858fccc`
- `8ad09b94-95ff-d036-a3a0-ef0ee703d294`
- `9619c9bd-9ad6-6438-b7ca-7a7509f86ad2`
- `96e1ea0a-c775-9536-8c6a-363a5868a5f6`
- `9b571b13-dd49-a63f-9086-6119176792f1`

**Reason:** foreign national-team fixtures.
- `2994a4c8-656d-ce31-9b38-e110e4103b1e`
- `980aa7b5-a854-e23f-9ce0-55a350a3f94a`
- `ffead07e-6f76-763a-ba63-5c9c7bf6430d`

**Reason:** generic studio, recap, or highlights programme.
- `122cf372-c613-293a-9ee9-15e554d8e38c`
- `2b7e96f4-df7e-dc35-bc87-8f5a7bf5c5b4`
- `3da35211-1cb8-1938-8a80-7c5538c6aca4`
- `a7132a5b-6a92-6a36-b8e6-03a2031e5397`
- `b0ebaf2b-471c-af39-90d1-dd35c225a5eb`
- `d93dd135-6e9d-7a3e-b597-4b3f452bec64`

**Reason:** official round-one order showed no Swedish player in these dates.
- `38766db6-075f-1631-b219-0a3ab0b87cd2`
- `493dcd96-fe30-6c39-8491-e760f8035ac4`
- `5d156f13-7883-a53d-968e-eb12e30dacc3`
- `998c9e74-fc32-b738-8118-b13d5c5e7c86`
- `c37a0118-2d6f-7431-86f1-c3d59b0dc9e6`
- `e0e12af7-e00c-ae3a-86d1-4480ef754f34`

### Processed — 2 hidden and linked

- `317cced5-4109-313f-9d67-35dfe1ee52aa` → activity `198bd79a-26ba-044d-6791-2ab33b3e7423`.
- `abdd9f8d-3411-2b3f-a2d6-7e3217b46ea0` → activity `198bd79a-26ba-044d-6791-2ab33b3e7423`.

### Unresolved — 93 visible and unprocessed

#### Carried forward — 69

- These IDs were unresolved on 14 Dec. New official evidence was applied to the same
  event or series where available. Rows remain open because the complete entry list,
  exact match order, or broadcast mapping was still unavailable.

**Organization:** Alpina Landslaget. **Reason:** A complete official entry or start list
establishing Swedish participation was not verified.
- `02fcaca9-aebb-933f-8997-45f870d4875b`
- `15e1458f-00dd-a734-825a-b5c78e1c77cb`
- `1f7662fb-cfa9-c539-961d-76786e0ed815`
- `21507ea9-3b67-eb3c-9f2b-e1f11b75dfde`
- `5e094860-f1ce-7d32-8555-c87a960b7714`
- `660e06b9-4656-7034-a579-1059e86be259`
- `74764202-af17-7836-badb-a8d4a28a1c10`
- `8890b6a6-0b8f-063f-b99f-c9d729c3724d`
- `9d73f25d-d94f-c838-bb44-fe2b381ac248`
- `ab0cc08d-c9b7-8239-b5bb-33a1328733df`
- `b233259f-edf2-a43d-afbe-72f79ed5a894`
- `bc04ab08-54cb-d534-8f5d-4aa2a0bb174a`
- `c3ae284e-d923-0639-bbbf-461a82868082`
- `d702e4a7-9560-1736-bda8-2fec1aa403ad`
- `e5d7c3e6-719d-923a-8a59-5fb4294541de`
- `f496ccaa-2b73-773e-8af4-6fe52c750286`

**Organization:** Backhoppningslandslaget. **Reason:** A complete official entry or start list
establishing Swedish participation was not verified.
- `1f296d9e-4dcd-a93b-8eed-0277d0b7c204`
- `2fdf0696-4714-183f-ac41-7f2d073c7c4e`
- `71601c85-8959-b435-80ff-40c9ada33277`
- `f60c6278-8a8d-bf38-8267-ec801f66b529`
- `f62f374a-ffd8-d434-9f19-aef0e481cf73`

**Organization:** Champions Hockey League. **Reason:** CHL lineups were not published; exact
match participation remained unverified.
- `4d4017f4-8ea4-8f36-8c97-33a7dd9fd972`
- `a387c889-9072-2a3f-a40b-7f19fe0d13ae`

**Organization:** Cycling. **Reason:** The official UCI calendar confirms the series
races, but broadcast mapping and Swedish entries remain uncertain.
- `1173ba06-2175-f533-9872-385f4cbb48f9`
- `13e4f70f-9eda-5835-ab6b-aee8f5c02da6`
- `1cd69300-d5a7-9e3e-87f4-cbd02f17b424`
- `71dea643-47a9-e53b-9c73-a4fc8f4240f2`
- `755652d5-e58d-6435-a436-a4ac6e27acc5`
- `b6220c75-baa1-7a3c-87bd-f2d7d5b0633d`
- `c2a1f685-b615-fe3c-8a49-1f9e82e60390`
- `db6337ca-8ef0-f231-ba63-0ce6013186e7`

**Organization:** European Shooting Confederation. **Reason:** The official schedule confirms
Malta event coverage; Swedish entries and exact broadcast mapping remain unverified.
- `ec16c14e-87b3-7f3d-b1f3-0379f893ed9b`

**Organization:** FIS. **Reason:** A complete official entry or start list establishing
Swedish participation was not verified.
- `0e2839ab-f537-2c33-937d-5f199d72a413`
- `12971a54-81b1-8f35-983f-fa4eec6942ad`
- `410cceb9-b4e5-e939-bb68-1d983f6131ab`
- `6f17dfad-52d9-983f-8958-bdb4c0bd28b8`
- `74c67bf8-73a8-713e-9822-651d69255394`
- `8c27311d-61bc-613e-bdcc-05952c63e4a3`
- `d2ab7800-9b74-933a-8b72-d5582c59af6c`
- `dad30e75-e22a-2f3e-8718-f10cc6cc6ccc`
- `e29d66fb-d3ee-8d3a-8758-d5ca5d9d7e50`

**Organization:** Freeskilandslaget. **Reason:** A complete official entry or start list
establishing Swedish participation was not verified.
- `ae3a6f3d-12b9-be38-9814-dba9b741b1d2`

**Organization:** Frölunda HC. **Reason:** CHL lineups were not published; exact match
participation remained unverified.
- `098bdfc1-3673-a632-9f29-50c2f2c5f248`

**Organization:** International Luge Federation. **Reason:** Complete official luge start
lists with Swedish entries were not verified.
- `491c9260-52bc-2c3f-b426-fe3efec427b2`
- `502e077a-2708-7632-8f33-8c18d41ba24f`
- `6156bd90-2f3b-a03d-acf4-5c7d21f11c02`
- `6850a0ae-6491-ac32-8d97-624a6ef82da2`

**Organization:** Längdlandslaget. **Reason:** Complete Swedish participant lists for the Ski
Classics broadcasts were not verified.
- `08e792f0-3110-3432-89dd-bf8d35e489b1`
- `13fc2356-4000-623e-8115-bebd4dd650d2`
- `28acf2f1-f278-b531-ab8e-2b36ef86d7cd`
- `4934a0e3-d239-c03d-8407-02fb39cbe64a`

**Organization:** PDC / WDF. **Reason:** Jeffrey de Graaf was entered, but his exact round-two
match and order were pending.
- `1cfd7a30-61ee-6332-9ff6-990f5e0ebf74`
- `1fc41b2c-fd89-3e30-86b5-9aaf692ec49e`
- `82b69491-265a-b932-9cbf-cebaf62a5e5d`
- `a26910b4-be5f-8c3a-80d1-ff282379df1c`
- `f5727324-46c5-a539-a5cf-101787ae001f`

**Organization:** PGA Tour Champions. **Reason:** Official pairings and exact broadcast
coverage of the Stenson team were not verified.
- `a3fd6921-a362-e130-898c-154775a93d86`

**Organization:** Skeletonlandslaget. **Reason:** Complete official skeleton start lists with
Swedish entries were not verified.
- `a23d239e-6895-543e-8a2c-be3dfe755c54`
- `b3cc262d-fd16-9c3a-b84d-b0af5c78adba`

**Organization:** Skellefteå AIK. **Reason:** CHL lineups were not published; exact match
participation remained unverified.
- `195a36b1-65bf-9f36-83cc-6c56c6d6b9dc`

**Organization:** Skicrosslandslaget. **Reason:** A complete official entry or start list
establishing Swedish participation was not verified.
- `9de76570-f42b-d130-95a7-cb104a269ba6`
- `c32967c6-4b72-a53f-8dd6-bdba293ac43c`
- `e7666e34-36d9-8e3d-90e1-f2151bf3a877`
- `fe1b44b5-3ac9-5a3d-983c-e9877f46d53f`

**Organization:** Snowboardlandslaget. **Reason:** A complete official entry or start list
establishing Swedish participation was not verified.
- `39a0ce77-cadd-c130-8531-031f0fe0db44`
- `475609f5-c173-a735-9b1e-503b817e8bc6`
- `7ad8f097-2e29-5c33-8885-aeb54ed9b99d`
- `fc7043c2-d493-f43b-af88-9e4f550a3fd6`

**Organization:** WTGL. **Reason:** The official WTGL schedule does not map this broadcast
date or its teams.
- `9cc652a3-1733-9335-957e-b8c0eec1800a`

#### Newly unresolved — 24

**Organization:** Alpina Landslaget. **Reason:** complete Swedish start lists for the alpine
rounds were not verified.
- `1600d4d9-e418-f83a-adb1-726ad909d478`
- `19aef2fa-c4bc-a230-8ae5-3b09cbef2ea2`
- `1a5250de-7022-5836-a865-63151aa06e14`
- `46de510e-2c72-0935-97df-4fa42f4b3dda`
- `532813e8-56bb-6136-9723-8c34a044328e`
- `bb5888c3-de6c-2a37-9a75-cfd1246312d1`
- `bce45415-39aa-7737-b678-379e62158c96`
- `bd4f93b4-67d6-c53c-99c4-bd039faad76a`

**Organization:** Cycling. **Reason:** the official UCI calendar identifies Mol events,
but broadcast mapping and Swedish entries remain unverified.
- `4f9916a7-8dd0-d034-9dad-1f72c816a7f2`
- `ad0f6c68-aca9-7434-af88-31a1e8b30ea1`

**Organization:** European Shooting Confederation. **Reason:** Swedish entries in the Malta
event were not verified.
- `cc5c3d26-737b-9a3f-9be1-e57f4459a508`
- `e1ea3db1-2e4a-4435-985c-77e5f00af7c3`
- `e70db9b5-3830-8e36-a868-16e8e43b3620`
- `f14aceac-238d-1436-9e06-66bbe3a7ce8b`

**Organization:** International Luge Federation. **Reason:** a complete official Yanqing start
list was not verified.
- `40a20978-dfe3-3f32-a964-333aee648e42`
- `c3d72be6-9a91-1433-aa6d-7123843dcb8f`
- `e1d9a435-5a1e-b932-8b3e-ca37187f75a6`

**Organization:** Längdlandslaget. **Reason:** the Bad Gastein current start list was not
available.
- `95a9273b-0817-2c3e-b72c-3d4162d0152d`

**Organization:** PDC / WDF. **Reason:** Jeffrey de Graaf was in the event; his exact
round-two match was pending.
- `5415a78d-ea4e-8838-bdfd-3e6e17192850`
- `ad8b0d93-28c1-3132-8311-e2667d724508`
- `d5e6108d-5141-0633-b3c6-0caec883e21a`

**Organization:** WTGL. **Reason:** the playoff teams for this broadcast were not mapped.
- `89611424-2da0-133a-b7f6-1182262f8eb0`

**Organization:** World Snooker Tour. **Reason:** the December Championship League lineup was
not published.
- `995d9143-50bc-493b-83c6-083a42d7fee9`
- `be7a9bfc-6e1c-6e36-821f-6141a064c998`

## Updated broadcast metadata

- Two IDs previously listed as Malta broadcasts now identify the London jumping event;
  both were confirmed and processed as the London activity above.
- The previous WTGL slot now identifies the 19 Dec Malta shooting broadcast; the
  official schedule confirms event coverage but not Swedish entries or exact mapping.
- The previous Pro-Am slot now identifies a WTGL playoff broadcast. The official WTGL
  schedule does not map its date or teams, so it remains unresolved.
- These changes explain why two old unresolved IDs were processed and two other old
  IDs remain unresolved under updated event and organization markers.

## Evidence and retained changes

- Added 83 Broadcast evidence sources: 21 for rejected items, 24 for newly unresolved
  items, and 38 for carried-forward items affected by new research on the same events.
- Added six Activity sources, one PersonFacts source, and one Team Bio source for London.
- The new unresolved records retain their official calendar or schedule source and an
  excerpt stating what the source did not establish.

## Verification

- Read back the group, activity, times, publication status, channels, participant and
  organization links, team link, fact source, six activity sources, and both broadcast
  links and statuses.
- `https://sesport.se/?date=2026-12-20` returned HTTP 200 without cache. The rendered
  page has three grouped cards: F1H2O, London, and PNC Championship. The initial
  cached fetch was stale; the uncached page showed the updated card.
- The Swedish flag SVG on `sesport.se` returned HTTP 200. The Sjuan catalog link and
  direct TV4 Play program link render on the London card.
- Public cards on the affected date:

  | Date | Before | After |
  | --- | ---: | ---: |
  | 2026-12-20 | 2 | 3 |

  The increase is one grouped card for the London event. No other activity date changed.
- Authenticated Admin Dashboard: no upcoming activity issues, no open todos, and no
  current AI alerts. The latest broadcast import was completed with 38 imported.
- No data issue requiring operator correction was found. No automated tests were run;
  the run changed application data and this report only.

## Sources

- London: [FEI event][fei], [official masterlist][roster],
  [SvRF rider facts][svrf], [TV4 schedule][tv4], [TV.nu listing][tvnu],
  [TV4 Play program][tv4play], and [club site][club]. The SvRF TV schedule page is
  also attached to the activity.
- Rejections: [World Snooker draw][wst], [EHF EURO schedule][ehf],
  [WTGL rosters][wtgl], and [PDC wallchart][pdc].
- Unresolved: FIS, UCI, ESC, Ski Classics, FIL, WST, PDC, and WTGL official calendar
  sources are attached to the corresponding broadcasts.

[fei]: https://www.fei.org/events/2026_CI_0034/London-Excel
[roster]: https://londonhorseshow.com/wp-content/uploads/Showjumping-27112026.pdf
[svrf]: https://ridsport.se/tavling/grenar/hoppning/landslag-hoppning
[tv4]: https://www.tv4.se/tabla/2026-12-20
[tvnu]: https://www.tv.nu/s/p_1631692_20261220
[tv4play]: https://www.tv4play.se/program/5a296fb28a248b77c89a
[club]: https://www.stromsholmsridsportforening.se/
[wst]: https://www.worldsnooker.com/tournaments/scottish-open/
[ehf]: https://ehfeuro.eurohandball.com/media/ujrpx3rt/w-euro26-matchshedule_horizontal_v9.pdf
[wtgl]: https://wtglgolf.com/teams
[pdc]: https://images.gc.pdcservices.co.uk/b45ec910-edaa-11f1-98e0-078e6c18a398.pdf