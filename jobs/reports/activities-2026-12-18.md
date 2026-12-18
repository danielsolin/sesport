# Activities — 2026-12-18

Run started: 2026-12-18 03:44:37 UTC.
Snapshot captured: 2026-12-18 03:44:37 UTC.
Database: `sesport`, accessed with `bin/dbc.sh`.

The snapshot contained 135 visible, unprocessed broadcasts. Final outcomes are 17
Rejected, 6 Processed, and 112 Unresolved. Database read-back confirms every ID
has exactly one matching state. All unresolved broadcasts remain visible and
unprocessed, and all 112 have an organization marker.
Step 3 changed only `hidden_at` on rejected rows and set organization on seven
unresolved rows.

## Processed broadcasts and activity changes

### 3 Zinnen Dolomites skicross — 18 Dec

- Created group `1f769631-068b-4dc2-a512-8db2c6020ca0` and published Race activity
  `e2ba81e0-28b9-49eb-b07f-b469a7d0e031`, 10:20–12:00 CET, titled
  `Finaler, tävling 1`.
- Reused seven verified Swedish team participants. Linked broadcast
  `635d77db-4a79-8b31-a19c-5a6e8c69686f`, assigned Skicrosslandslaget, processed
  it, and hid it.
- FIS, Swedish Ski Federation, and TV.nu sources are saved. The direct Viaplay
  event link returned HTTP 200. Public presentation shows both segments in the
  existing group card with seven participants, ages, clubs, and profiles.

### Val Gardena men’s Super-G — 18 Dec

- Extended group `e6161226-1216-4261-8000-000000000002` through 19 Dec to cover
  the official event dates.
- Created published activity `90928a75-49f4-4999-a283-900168f4ce4a` for Viaplay,
  11:50–14:00 CET, and `ecd225fe-bfdf-4c5e-a770-5f86592ce4b7` for Viaplay Sport,
  11:50–13:30 CET. Both are titled `Super-G` and link Felix Monsén.
- Linked `d702e4a7-9560-1736-bda8-2fec1aa403ad` to the Viaplay activity and
  `02fcaca9-aebb-933f-8997-45f870d4875b` plus
  `532813e8-56bb-6136-9723-8c34a044328e` to the Viaplay Sport activity. All three
  were assigned Alpina Landslaget, processed, and hidden.
- The complete 62-person FIS start list includes Felix Monsén (SWE). The official
  event start is 12:00 CET; TV.nu ranges are retained per provider. Felix’s public
  card shows age 32, Åre SLK, his SOK profile, and both working provider links.

### Engelberg women’s large hill — 19–20 Dec

- Created group `2e6d8bae-9a62-4ea6-871c-fdbf3868324b` for 19–20 Dec.
- Created published activity `d916661a-9eff-4ed7-8d54-82e819d50244` for 19 Dec,
  13:05–15:15 CET, and `1bf60963-c1c1-4116-9763-0d243aa7a4de` for 20 Dec,
  13:25–15:30 CET. Both are `Race` activities titled `Stor backe, damer`.
- Each links Frida Westman. The complete 43-athlete FIS qualification list includes
  her. The FIS programme, entry list, and separate TV.nu listings are saved.
- Linked `1f296d9e-4dcd-a93b-8eed-0277d0b7c204` to 19 Dec and
  `71601c85-8959-b435-80ff-40c9ada33277` to 20 Dec. Both were processed, hidden,
  and assigned Backhoppningslandslaget.
- Frida’s cards show age 25, IK Friska Viljor, her working FIS profile, and her
  existing star. Later official competition lists may shrink participation.

### PNC Championship Pro-Am dashboard correction — 18 Dec

- The dashboard flagged missing participant start times on existing activity
  `e6161226-1216-4261-8000-000000000001` (`Pro-am`). Before changing its date, the
  public 18 Dec page had 3 cards.
- The official PGA TOUR Friday Pro-Am sheet lists Annika Sörenstam at 08:40 and
  Henrik Stenson at 09:00 local time in Orlando. Both values and a
  `ParticipantStartEvidence` source are now saved on this activity.
- The official PGA TOUR International Programming Schedule, Week 51, page 4,
  confirms 12:00–14:30 ET on 18 Dec, equivalent to 18:00–20:30 Stockholm. The
  existing activity range is supported. The TV.nu listing source was retained.
- The former HBO Max event URL returned 404. Its StreamLink now uses the verified
  channel URL `https://www.max.com/se/sv/sports`, which redirects to HTTP 200.
- The public card shows both linked times, ages 56 and 50, clubs, and the working
  channel link. Its card count remains 3. The authenticated dashboard now shows
  `No upcoming activity issues` and `No open todos`.
- TV.nu returned HTTP 403 during direct recheck. The saved TV.nu listing evidence
  and the official PGA TOUR schedule support the broadcast range.

## Public card counts

| Date | Before Step 4 | Final | Change |
| --- | ---: | ---: | --- |
| 18 Dec | 2 | 3 | Val Gardena added a card; 3 Zinnen and PNC reuse cards. |
| 19 Dec | 3 | 4 | Engelberg added one card. |
| 20 Dec | 4 | 5 | Engelberg added one card. |

No-cache GETs to the hosted pages returned HTTP 200. Grouped cards were counted
once. The PNC correction changed participant data and the provider source, not its
card count.

## Rejected broadcasts (17)

- 3 broadcasts: St. Moritz women’s Super-G: the complete FIS list has no Swedish entrant.
  IDs:
    `1600d4d9-e418-f83a-adb1-726ad909d478` `74764202-af17-7836-badb-a8d4a28a1c10`
    `8890b6a6-0b8f-063f-b99f-c9d729c3724d`

- 3 broadcasts: Engelberg men’s qualification and competitions: the complete 68-person FIS field
  has no Swedish entrant.
  IDs:
    `f60c6278-8a8d-bf38-8267-ec801f66b529` `f62f374a-ffd8-d434-9f19-aef0e481cf73`
    `2fdf0696-4714-183f-ac41-7f2d073c7c4e`

- 5 broadcasts: Foreign handball fixtures: none names a Swedish national team.
  IDs:
    `82ab7794-545d-a835-b630-73722e0019c9` `6d1eb75f-1142-333b-9325-a170231907e7`
    `14acf341-d6b2-7537-9e68-dc6b4b042ee6` `81017301-6354-db32-87ca-741ca1fe2461`
    `d8fa1cbd-64bc-5637-91b2-a13b416abd80`

- 1 broadcast: PDC Day 8 session: the official draw has no Swedish player.
  IDs:
    `30af8f0f-8b15-3434-8118-5c2c4c4e9e5d`

- 1 broadcast: Scottish Open final: the complete 2026 draw has no Swedish entrant.
  IDs:
    `00d5ee74-f9d9-1531-ad19-3196ad12cfef`

- 3 broadcasts: WTGL foreign fixtures: NY–Atlanta, LA–Motor City, and the duplicate NY–Atlanta
  stream are foreign-team matches.
  IDs:
    `1274b0f8-f18f-d437-be2d-6028f4045733` `17006720-095e-693e-95e7-212ab4d81cb8`
    `9cc652a3-1733-9335-957e-b8c0eec1800a`

- 1 broadcast: NHL On The Fly is a studio and highlights programme.
  IDs:
    `b8e151b4-b842-1a31-be3c-3efc6c98afd3`

The St. Moritz and Engelberg men rejections use complete FIS entry lists. The PDC
session uses the official Day 8 draw; the Scottish Open uses the complete 2026
draw. Other rejections are foreign-team fixtures or an NHL studio programme.

## Unresolved broadcasts (112)

All listed IDs remain visible and unprocessed. Each has the organization and reason
shown below. Older unresolved cases were not revisited without new evidence. New
unresolved ESC and cycling rows have their organization markers set.

### Alpina Landslaget

- 18 broadcasts: A complete official Swedish entry list or exact event mapping is unverified.
  IDs:
    `1a5250de-7022-5836-a865-63151aa06e14` `1f7662fb-cfa9-c539-961d-76786e0ed815`
    `f496ccaa-2b73-773e-8af4-6fe52c750286` `19aef2fa-c4bc-a230-8ae5-3b09cbef2ea2`
    `9d73f25d-d94f-c838-bb44-fe2b381ac248` `b233259f-edf2-a43d-afbe-72f79ed5a894`
    `5e094860-f1ce-7d32-8555-c87a960b7714` `bc04ab08-54cb-d534-8f5d-4aa2a0bb174a`
    `21507ea9-3b67-eb3c-9f2b-e1f11b75dfde` `e5d7c3e6-719d-923a-8a59-5fb4294541de`
    `15e1458f-00dd-a734-825a-b5c78e1c77cb` `ab0cc08d-c9b7-8239-b5bb-33a1328733df`
    `bce45415-39aa-7737-b678-379e62158c96` `bd4f93b4-67d6-c53c-99c4-bd039faad76a`
    `3bb0ca54-3ff9-c936-a982-02200f3f0b02` `46de510e-2c72-0935-97df-4fa42f4b3dda`
    `1f457a81-f0a2-f631-839c-194c87d09362` `86f239de-6207-3432-a08b-9de49c8a721c`

- 2 broadcasts: Complete Swedish giant-slalom start list is unverified.
  IDs:
    `e1ad3580-d2a6-7b39-a0ac-62bb86bbe3e4` `939d730c-01d8-633f-aece-b58e5bcf15b3`

- 8 broadcasts: Complete Swedish slalom start list is unverified.
  IDs:
    `f14fef75-4dd7-8d30-8624-2aa159dac154` `66aae436-0cbd-1531-9c8d-eaca21c1a19e`
    `d101903a-6a33-5831-bf10-c883f5a00605` `ac6d1ee4-816c-b33a-8f7a-7f4c89886238`
    `82bfa4d7-32f6-e337-a6bd-a8ae267c82e5` `c9ca2de7-570b-363e-a799-235ec77c8e51`
    `8cd77281-e269-793a-a653-834f2a7378b2` `a4c2e2f0-e766-ad35-867d-cebd2fc4f487`

### Cycling

- 7 broadcasts: Complete official Swedish entries or exact broadcast mappings are unverified.
  IDs:
    `1173ba06-2175-f533-9872-385f4cbb48f9` `c2a1f685-b615-fe3c-8a49-1f9e82e60390`
    `71dea643-47a9-e53b-9c73-a4fc8f4240f2` `755652d5-e58d-6435-a436-a4ac6e27acc5`
    `935cd0b5-12fe-f832-b69a-5527c7596481` `8c9cf7eb-1014-2231-b7b2-1484c1ba746a`
    `000957db-e361-f332-9ee9-bdf347d6244a`

- 2 broadcasts: Ostrava conflicts with 20 Dec; likely Koksijde mapping and person profiles are
  unverified.
  IDs:
    `2e434265-bcd8-3b34-8465-57e77fe34f31` `7ba94e2d-7292-b831-9e7d-b7c5bf35b3b8`

- 2 broadcasts: Trofee Oudenaarde mapping and a complete Swedish entry list are
  unverified.
  IDs:
    `6faa1336-0d79-3f35-a519-61310167ecd2` `1d54643a-0448-6c3b-89f8-096d5440cf2a`

- 2 broadcasts: Trofee Oudenaarde and Azencross-Loenhout labels conflict; full Swedish
  entries are unverified.
  IDs:
    `64a36a70-f1c3-aa3e-b5e6-cd210612e801` `cf80cb24-248c-6a35-bb80-f045920d8100`

- 3 broadcasts: Complete Swedish Loenhout entries are unverified.
  IDs:
    `49d3e65f-6fb7-b736-89a8-a6141a4a1fdb` `57c0cdc6-7b61-6c31-a011-4c5a7c21f16c`
    `e8428290-58f7-5c30-805c-a663dc19758b`

### European Shooting Confederation

- 1 broadcast: Skeet final identified; a complete Swedish skeet roster is unverified.
  IDs:
    `0852fd80-89b4-6a3e-ab46-330b43a97028`

- 5 broadcasts: A complete official Swedish entry list or exact event mapping is unverified.
  IDs:
    `e1ea3db1-2e4a-4435-985c-77e5f00af7c3` `ec16c14e-87b3-7f3d-b1f3-0379f893ed9b`
    `e70db9b5-3830-8e36-a868-16e8e43b3620` `cc5c3d26-737b-9a3f-9be1-e57f4459a508`
    `f14aceac-238d-1436-9e06-66bbe3a7ce8b`

### FIS

- 9 broadcasts: A complete official Swedish entry list or exact event mapping is unverified.
  IDs:
    `12971a54-81b1-8f35-983f-fa4eec6942ad` `dad30e75-e22a-2f3e-8718-f10cc6cc6ccc`
    `74c67bf8-73a8-713e-9822-651d69255394` `0e2839ab-f537-2c33-937d-5f199d72a413`
    `6f17dfad-52d9-983f-8958-bdb4c0bd28b8` `d2ab7800-9b74-933a-8b72-d5582c59af6c`
    `8c27311d-61bc-613e-bdcc-05952c63e4a3` `e29d66fb-d3ee-8d3a-8758-d5ca5d9d7e50`
    `410cceb9-b4e5-e939-bb68-1d983f6131ab`

### Freeskilandslaget

- 1 broadcast: Complete Swedish halfpipe entry list is unverified.
  IDs:
    `33baa9cb-bb13-353d-8204-bc6418900904`

- 1 broadcast: A complete official Swedish entry list or exact event mapping is unverified.
  IDs:
    `ae3a6f3d-12b9-be38-9814-dba9b741b1d2`

### International Luge Federation

- 7 broadcasts: A complete official Swedish entry list or exact event mapping is unverified.
  IDs:
    `6156bd90-2f3b-a03d-acf4-5c7d21f11c02` `491c9260-52bc-2c3f-b426-fe3efec427b2`
    `e1d9a435-5a1e-b932-8b3e-ca37187f75a6` `40a20978-dfe3-3f32-a964-333aee648e42`
    `6850a0ae-6491-ac32-8d97-624a6ef82da2` `c3d72be6-9a91-1433-aa6d-7123843dcb8f`
    `502e077a-2708-7632-8f33-8c18d41ba24f`

- 3 broadcasts: Yanqing event and Swedish team are known; the exact timed session is unclear.
  IDs:
    `9856793e-7a7c-853e-9be7-80a8759317d1` `c794552a-f4d8-4437-b798-41e01eee4cba`
    `0597a7d6-b400-0c31-8a86-f47fbef28cb1`

### Längdlandslaget

- 3 broadcasts: Bad Gastein ITT mapping is confirmed; the complete Swedish entry list is
  unverified.
  IDs:
    `13fc2356-4000-623e-8115-bebd4dd650d2` `28acf2f1-f278-b531-ab8e-2b36ef86d7cd`
    `95a9273b-0817-2c3e-b72c-3d4162d0152d`

- 3 broadcasts: Sportgastein Criterium mapping is confirmed; the complete Swedish list is
  unverified.
  IDs:
    `08e792f0-3110-3432-89dd-bf8d35e489b1` `4934a0e3-d239-c03d-8407-02fb39cbe64a`
    `4cb1d92c-f897-a135-ae6a-4a1f8f562605`

### PDC / WDF

- 13 broadcasts: Jeffrey de Graaf is entered; later-round order and session are unconfirmed.
  IDs:
    `1cfd7a30-61ee-6332-9ff6-990f5e0ebf74` `f5727324-46c5-a539-a5cf-101787ae001f`
    `1fc41b2c-fd89-3e30-86b5-9aaf692ec49e` `a26910b4-be5f-8c3a-80d1-ff282379df1c`
    `82b69491-265a-b932-9cbf-cebaf62a5e5d` `5415a78d-ea4e-8838-bdfd-3e6e17192850`
    `ad8b0d93-28c1-3132-8311-e2667d724508` `6fc4dd6a-e039-b335-a26e-1ee88b152cd1`
    `d1d5f358-152e-1b31-954a-46a49dabcb9e` `d5e6108d-5141-0633-b3c6-0caec883e21a`
    `4bf2c838-1c60-bc3a-98f1-43f323c1d252` `946a2233-93db-f83d-92e4-9566260bc2e0`
    `4152465e-dc9b-c931-82dd-cf5ac3038a56`

- 6 broadcasts: Jeffrey de Graaf is entered; the exact round-two session is unconfirmed.
  IDs:
    `98eab330-c07e-c03f-b118-3ea2147a6618` `ece4b919-f053-843c-af30-1b0af494d3c4`
    `7ee543bd-7f2d-8f35-9dfa-359a0cef2274` `4aa0e055-cbb2-ea3d-b014-72f48fbdfac6`
    `5488a2c2-7827-a239-9723-239969cec9f6` `c8d23b6a-978b-f239-965e-33be0961c65e`

- 1 broadcast: Swedish commentary does not identify a Swedish competitor.
  IDs:
    `71095ffc-f938-d13d-bcf6-7a0bb2891ccc`

- 2 broadcasts: The round and session do not match a confirmed Swedish game.
  IDs:
    `97aef545-d337-4e3f-81f8-e73d2ab1c8c9` `bae2c9f6-13cc-ab39-a575-9b556bbd3b6d`

### Skeletonlandslaget

- 2 broadcasts: A complete official Swedish entry list or exact event mapping is unverified.
  IDs:
    `b3cc262d-fd16-9c3a-b84d-b0af5c78adba` `a23d239e-6895-543e-8a2c-be3dfe755c54`

### Skicrosslandslaget

- 2 broadcasts: FIS moved the second finals to 19 Dec; these 20 Dec listings conflict.
  IDs:
    `c32967c6-4b72-a53f-8dd6-bdba293ac43c` `e7666e34-36d9-8e3d-90e1-f2151bf3a877`

### Snowboardlandslaget

- 2 broadcasts: A complete official Swedish entry list or exact event mapping is unverified.
  IDs:
    `fc7043c2-d493-f43b-af88-9e4f550a3fd6` `39a0ce77-cadd-c130-8531-031f0fe0db44`

### World Snooker Tour

- 4 broadcasts: Complete Group 1 entries and Swedish participation are unverified.
  IDs:
    `be7a9bfc-6e1c-6e36-821f-6141a064c998` `995d9143-50bc-493b-83c6-083a42d7fee9`
    `37165d73-da61-5832-b2d8-8b36dcbbb23a` `eaa01f8a-79a8-3b34-b281-9e72c887c113`

### WTGL

- 1 broadcast: Match-day lineup and Swedish participation are unconfirmed.
  IDs:
    `327b657a-12d6-5d39-83ed-10279e7fbf4a`

- 2 broadcasts: Playoff session lineup and Swedish participation are unconfirmed.
  IDs:
    `7b5addac-597c-3e32-a12b-a4b41024a147` `11b53b77-de4b-933e-a086-1ddce99c9cc6`

## Evidence and validation

- FIS event pages provide the official schedules and attached start lists:
  [St. Moritz](https://www.fis-ski.com/DB/general/event-details.html?eventid=62812),
  [Val Gardena](https://www.fis-ski.com/DB/general/event-details.html?eventid=62941),
  and [Engelberg](https://www.fis-ski.com/DB/general/event-details.html?eventid=63028).
- TV.nu event schedules:
  [3 Zinnen](https://www.tv.nu/s/e_5020029_20261218?broadcastId=1XEuEO-2g-l3Wd),
  [Val Gardena](https://www.tv.nu/p/1XEw3U-7U3-l3yo),
  [Engelberg 19 Dec](https://www.tv.nu/s/p_1646178_20261219), and
  [Engelberg 20 Dec](https://www.tv.nu/s/p_1646204_20261220).
- The [WTGL team roster](https://wtglgolf.com/teams) confirms the 20 Dec NY–Atlanta
  match is a foreign-team fixture.
- The official PDC 1 Dec Round One schedule identifies Day 8 pairings. The
  [PDC wallchart](https://images.gc.pdcservices.co.uk/b45ec910-edaa-11f1-98e0-078e6c18a398.pdf)
  supplies the full draw.
- [Complete Scottish Open draw](https://admin.snooker.org/res/index.asp?event=2756)
  has no Swedish entrant.
- The [PNC Championship schedule](https://www.pncchampionship.com/schedule-of-events/)
  identifies the 18 Dec Pro-Am. The PGA TOUR Media Center hosts the official Friday
  pairing sheet at:
  <https://pgatourmedia.pgatourhq.com/tours/2026/pgatourchampions/pncchampionship>
- The PGA TOUR International Programming Schedule, Week 51, page 4, is saved as
  activity evidence. It confirms the Pro-Am coverage window in Eastern time.
- Direct provider and profile URLs used on public cards returned HTTP 200, including
  Viaplay, Viaplay Sport, Max sports, FIS, SOK, and the linked clubs.
- Database read-back verified all 135 final outcomes, six activity links, processed
  and hidden flags, 112 unresolved organization markers, source rows, and participant
  start times. No code, assets, schema, configuration, or tests changed or ran.
