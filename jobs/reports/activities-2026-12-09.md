# Activity run report — 2026-12-09

## Run

Started: 2026-12-09 02:08:53 UTC. The snapshot contained 231 visible, unprocessed,
unlinked broadcasts dated 9–16 December.

Final reconciliation matched all 231 starting IDs: 11 were linked, processed, and hidden;
60 were rejected and hidden with their original `processed_at` values; 160 remain visible and
unprocessed with a known organization marker. The database read-back found no status, link, or
organization mismatches.

Ten activity IDs were created or changed. Two titled event groups were created; existing
WTT, hockey, skicross, floorball, tennis, and darts groups were reused. All activities are
published, use Europe/Stockholm, have at least one Swedish participant, and have a titled
group. No detail activities or star-priority changes were needed.

## Activities created and verified

### WTT Finals — 10 December

Created `d07e0200-0000-4000-8000-202612090001` in group
`ab0eff2b-64c9-4ea6-b5a8-02c12f8ea0eb` (`WTT Finals`), 12:15–15:00, SVT Play.
Truls Möregårdh is linked. Broadcast `f976f4de-f930-d932-b47f-73416b1add3a` was processed
and hidden. SVT schedule and the Swedish Table Tennis Association confirm the match and
window. The public card shows Truls’s age, club, profile, and flag.

### Beach Pro Tour Itapema — 10 December

Created group `d07e0200-0000-4000-8000-202612090002` and activity
`d07e0200-0000-4000-8000-202612090003`, 18:55–20:10, SVT Play. Jacob Hölting Nilsson and
Elmer Andersson are linked to Pool H. Broadcast `226f46d5-343e-4d36-bc62-7e4f1c49c0d4` was
processed and hidden. Volleyball World’s schedule and team entry confirm the pair. Elmer’s
profile displays age, club, and Sweden flag. Browser access verified his dedicated profile;
a direct curl request returned 403.

### SWISS Hockey Games — 10 December

Reused activity `da7d941c-fa3c-437e-86cd-12999a382a8d` in group
`e85990e1-c2ff-45fd-8a97-d351b8b020d1`. Broadcast
`73a3c8a0-7fcc-7b36-babe-b6ae7e63e724` was linked, processed, and hidden. The provisional
federation roster has 24 players. SVT Play lists 19:35–22:15; the updated SVT Sport guide
ends at 22:10. The activity retains 22:15 from the exact program duration and broadcast range.
The existing public card was reused.

### Val Thorens skicross — 11 December

Reused activity `9cfca671-4b16-5046-94f8-5523a0431e7a` in group
`a6489d71-5697-586b-84c8-94961ce1f861`, 11:20–13:00, Viaplay Sport, with six Swedish
athletes. Broadcast `09b9719b-203d-be3d-8b09-846d5d7469da` was linked, processed, and hidden.
The public group card was reused.

### Men’s Floorball World Championship — 11 December

Created `d07e0200-0000-4000-8000-202612090006` in existing group
`3210bba5-efe6-4174-b081-31eb6c1d1e22` (`Innebandy-VM`), 17:50–20:30, SVT Play and
Kunskapskanalen. Sweden meets Germany in quarterfinal 2. The latest official 20-player squad
is linked provisionally; the description says it will be updated when the match squad appears.
Broadcasts `18df9124-c171-2939-805c-194961f88b81` and
`ec2bcdf2-32d1-a438-884c-367367043bfb` were processed and hidden. IFF and SVT schedule
sources support the match and window. The public card shows both channels and the provisional
roster with profiles, ages, clubs, and Swedish flags.

### World Darts Championship — 11 December

Reused activity `48cc2bb4-75f1-5aa9-88ea-c829348b97da` in group
`a129d7ff-af97-5df7-87c2-a78acdb82ec1`. Broadcast
`43de83ef-7dbf-3a3a-b2b7-9f7362fc7c01` was linked, processed, and hidden. The PDC schedule
confirms Jeffrey de Graaf vs David Fidler; the existing participant, Viaplay Sport window,
and profile were reused.

### UTS Gothenburg — Leo Borg, 12 December

Created group `d07e0200-0000-4000-8000-202612090007` and activity
`d07e0200-0000-4000-8000-202612090008`, 14:00–15:00, HBO Max. TV.nu lists Leo Borg vs Félix
Auger-Aliassime, and the UTS event page confirms the quarterfinal day starts at 14:00.
Broadcast `6b69f2b7-cdac-8c3f-afb9-57ca4447f925` was processed and hidden. The named match
card shows Leo’s age, club, and profile.

The separate general 16:00–17:00 UTS broadcast remains visible and unresolved because no
Swedish match is mapped to that later segment.

### World Darts Championship — Vicky Pruim, 13 December

Created `d07e0200-0000-4000-8000-202612090010` in the existing darts group, 20:00–00:30,
Viaplay. Broadcast `f2da228b-ca0b-8931-b612-7c8e059c1557` was processed and hidden. The PDC
schedule confirms Vicky Pruim vs Lukas Wenig. Its Viaplay window remains a separate activity
from the 20:00–00:00 Viaplay Sport segment. The public group card shows both rows.

### World Darts Championship — Daniel Larsson, 15 December

Created `d07e0200-0000-4000-8000-202612090013` in the existing darts group,
13:30–17:30, Viaplay Sport. The PDC schedule confirms Justin Hood vs Daniel Larsson in the
afternoon session; TV.nu lists the broadcast at 13:30. Broadcast
`46ef4aef-9ad2-aa3a-b374-2ab38c2b8616` was linked, processed, and hidden.

Created Person `d07e0200-0000-4000-8000-202612090011`, with the StDF profile, Swedish
identity, age 45, and birthdate 1981-06-09. Darts Orakel and Dartn.de list June 9; Dart Streams
lists June 19. The conflicting source is retained and the June 9 date is used. Daniel was
linked to SSDC and PDC / WDF. Existing club SSDC
(`2905bbab-53e9-4aac-938d-e33423492fbc`) was corrected from `int` / `Manual` to `se` /
`BasedInCountry`, based on Stockholm Dart Federation records.

### World Darts Championship — Anton Östlund, 15 December

Created `d07e0200-0000-4000-8000-202612090014` in the same darts group, 20:00–00:00,
Viaplay Sport. The PDC schedule confirms Damon Heta vs Anton Östlund in the evening session;
TV.nu lists the broadcast at 20:00. Broadcast
`6b967a7c-217c-5132-b974-564812fd6a1f` was linked, processed, and hidden. Anton’s existing
profile and club links were reused.

The active Viaplay Sport channel link resolves to Viaplay. The PDC schedule, TV.nu listings,
competition schedules, roster evidence, and person facts are saved on their matching activity
or entity records. The public pages show the recorded windows, channels, groups, participants,
ages, clubs, and working profiles.

## Public pages and dashboard

Public card counts on `https://sesport.se` were captured before the first change and recounted
after each affected date’s events:

- 10 Dec: 2 → 4 cards after WTT Finals and Beach Pro Tour Itapema; hockey used an existing card.
- 11 Dec: 2 → 3 cards after the new floorball card; skicross and darts reused existing cards.
- 12 Dec: 1 → 2 cards after the named Leo Borg match; the later UTS slot remains unresolved.
- 13 Dec: 3 → 3 cards; the Vicky Pruim session joined an existing darts group card.
- 15 Dec: 0 → 1 card; Daniel’s and Anton’s separate broadcast windows share the darts group card.

The dashboard was authenticated with `Admin__Password` from `.env`. It reported no upcoming
activity issues, no open todos, and no current AI alerts. No dashboard corrections were needed.

## Rejected broadcasts

The 60 listed broadcasts were hidden; their initial `processed_at` values were preserved.
Generic programmes, domestic fixtures, foreign-team fixtures, and unidentified listings were
classified from their snapshot metadata. Event-level decisions used complete official fields,
results, or schedules where available.

### Evidence checked for event-level rejections

- [NG](https://www.nextgenatpfinals.com/en/news/next-gen-atp-finals-2026-scouting-report)
  lists the complete Next Gen field; no Swedish player is entered.
- [SSL](https://sslgoldcup.worldofsailors.com/1-4-finals/) records the completed quarterfinals;
  Sweden was eliminated.
- [PTO](https://stats.protriathletes.org/race/qatar-t100/2026/participants) lists the full
  Doha field without a Swedish participant.
- [Grant](https://grantthorntoninvitational.com/tournament-info/teams/) lists the 2026 teams;
  no Swede is entered.
- [WST](https://www.wst.tv/news/2026/october/06/betvictor-scottish-open-line-up-confirmed/)
  confirms the full Scottish Open draw and schedule.
- [ISU](https://results.isu.org/schedules/GPF2026_MusicRotationAll.pdf) gives the complete
  senior and junior Grand Prix Final entry list; it contains no Swedish participant.
- [PDC](https://images.gc.pdcservices.co.uk/b45ec910-edaa-11f1-98e0-078e6c18a398.pdf) lists
  World Darts Championship first-round sessions and matches.
- Volleyball World’s Itapema schedule maps the hidden feed windows away from the Swedish
  Pool H match.

### Foreign-team fixture (10)

- Row 81: `a271a039-34b6-8b38-ad97-f44b97bfd565`
- Row 204: `5189ab98-c165-9230-928a-d50bbd7bed09`
- Row 208: `02ce4e4d-efb3-8334-aa51-28f390fd6fc7`
- Row 209: `b97966cf-e462-0334-b4bd-50573b08e06b`
- Row 212: `f2e66bb2-1777-a830-ad91-9a774d09225b`
- Row 216: `e6d74f63-85f2-6339-91e0-8e9baec7b3a0`
- Row 226: `939ea630-68f9-4138-b0c4-3bc2cd798c3e`
- Row 227: `73f7dab1-cfee-a33a-9337-d7f29c661703`
- Row 228: `e1da6337-e2d7-a931-b6e2-1ca0944f71bd`
- Row 231: `8a29d56e-81c4-4b32-aac1-120de2a55516`

### Complete Scottish Open field has no Swedish player (7)

- Row 199: `3bedd0a9-e42c-d03e-bf20-f4e77e8406bc`
- Row 202: `cfe3f19f-9de8-1b36-9850-7f53c567a4f9`
- Row 207: `ee5d79b6-740c-973f-bb34-d897955cbfe6`
- Row 213: `019a45a5-0bac-7d34-b308-4fe512a58a5e`
- Row 215: `1ed8863e-3d0e-4f34-9e70-00d773824a5f`
- Row 225: `714da155-ac10-4637-819f-63adaa16b236`
- Row 229: `b754c533-1d85-1039-af22-daecf980262a`

### Domestic Swedish league fixture (5)

- Row 72: `6b9fbd5f-2b0a-943e-b32c-b076e06aa924`
- Row 218: `350e653e-3214-5036-8878-23792bcc6678`
- Row 219: `55848b3a-c49a-be30-820b-8627740b1d6c`
- Row 220: `c5325935-95e9-ea36-80b3-3360c4b70c6b`
- Row 221: `f406474e-b6a1-123e-9206-d195d731b0e5`

### The complete darts schedule has no Swedish match in this session (5)

- Row 107: `888ebdd9-614e-5531-b6b4-44e2ed033a70`
- Row 108: `c60ad953-460a-a832-b42e-aa4ab11ed2eb`
- Row 173: `d1f7d3d0-3d1d-b134-be2b-406888e2cac2`
- Row 205: `97c59fa5-4e24-4133-9562-62cf212d8832`
- Row 206: `e3bbbe11-ba94-cd32-acb0-7b3e0d15bcc0`

### Complete Next Gen field has no Swedish players (4)

- Row 6: `e6beeea9-2aca-cf3c-8655-5805389ea791`
- Row 9: `cf184a73-cdf5-943e-ab7e-deee7e213056`
- Row 20: `c39be3d8-7a02-2f35-af16-d806d216ca87`
- Row 28: `5de5203e-5a97-3635-8fb4-131f2f5787ba`

### Sweden is eliminated from the event (4)

- Row 7: `4b6c6086-62d7-5a39-96cf-8a8b04859bb7`
- Row 25: `551696d2-6085-c533-96dc-90dfd5833650`
- Row 127: `f9db5c9d-caf2-5a38-a2fa-dd2ce43e88e1`
- Row 188: `3e2a0df9-6953-6c3e-8d65-a1822274a5a9`

### Generic NHL studio programme (3)

- Row 102: `5d694e49-9739-c33b-8278-0ea8ae40464f`
- Row 163: `efb08561-1f33-6936-be3a-6adee72c33e2`
- Row 201: `e0bd0045-225d-d733-83cd-a48456a18959`

### Generic football recap programme (2)

- Row 210: `812314d4-2948-283e-9495-b2bcd27ca9ef`
- Row 211: `f1d631f2-2109-8a39-82b2-372d2e58cf42`

### Generic studio programme (2)

- Row 113: `8b8bc644-1d93-4b37-81b2-f0415738b2c2`
- Row 158: `6a86d7c4-646e-5a36-861a-34a9fa2e432d`

### The complete Grant Thornton field has no Swedes (2)

- Row 141: `eacef81a-a908-4031-8318-27d0c150b7b4`
- Row 193: `0ce3b2fa-a5fe-6938-a99d-155ace277da7`

### The complete PTO Doha field has no Swedish participants (2)

- Row 41: `9b0f019b-b8a6-cb3f-9a40-f1ce9bb1ae27`
- Row 42: `d91e7206-6436-8230-bfed-94bd7f17c9f9`

### The official darts schedule lists no Swedish match in this session (2)

- Row 139: `35b093fe-bb7c-333d-af78-8af60c5f07d4`
- Row 140: `735f9449-2e63-6734-9445-3e00cd79d655`

### The official schedule maps no Swedish match to this segment (2)

- Row 30: `078dd37b-c694-5b34-80f3-2c307c73d2dc`
- Row 33: `c4bae526-50f4-a23b-ac7f-9b226bad40b1`

### Unidentified placeholder listing (2)

- Row 203: `0ec896fa-2fbb-f63a-b7f5-3d77b73c16c6`
- Row 217: `cb6a2628-1f31-dd3a-94e2-c080ac793e16`

### Complete senior and junior field has no Swedish participants (1)

- Row 88: `9a302f9f-eb6c-5631-9daf-e138680f62d1`

### Generic football magazine (1)

- Row 198: `3ad7cc88-15e6-2a3b-8c9e-c16e5ed25c51`

### Generic gala programme (1)

- Row 8: `a54eb1c6-2102-a934-9aed-a3c71fadf897`

### Generic hockey studio programme (1)

- Row 200: `ab512b71-7d47-e33a-b9bf-b575961f4d8b`

### Generic sports programme (1)

- Row 1: `25e6fdd9-b673-5a35-bc7a-2dd8da3b72c2`

### Standalone draw programme (1)

- Row 63: `458c59e6-b47e-b93a-92f4-e639690104eb`

### The mapped beach-volley segment does not cover the Swedish match (1)

- Row 26: `5794b834-ec86-2f3d-a07e-7da615501343`

### Unidentified handball listing (1)

- Row 136: `b0464e6f-721c-e936-9daa-98a4b9d6d576`

## Unresolved broadcasts

All 160 remain visible and unprocessed. Each has the organization shown below; no unconfirmed
activity or participant was added. Reasons identify missing starters, progress, provider, or
broadcast-to-match evidence.

### Alpina Landslaget (15)

Reason: Alpine skiing: Swedish starters are not confirmed for this event.

- Row 73: `b522fd9c-64fc-3c3a-a631-38233017c0bc`
- Row 74: `e30b91b6-ece1-693e-9c36-43055d9fea7b`
- Row 75: `fa66955b-c738-233b-920c-5cef677849c6`
- Row 92: `311aef5a-92d3-7932-b4f5-da78a51895a6`
- Row 94: `b128d4d4-f326-cb34-9625-0a925c1bc366`
- Row 105: `ef061f04-09a7-2735-8a68-b5fbf794b2b5`
- Row 106: `f72f4ac4-4633-0c31-b2f2-8ebf8ca96aca`
- Row 133: `037563f6-94da-0b33-99db-51d98f576f78`
- Row 134: `08fb7623-aaee-0c31-b682-baf6c4e1bf98`
- Row 156: `501b7df8-261f-7d30-92b0-1660093478d0`
- Row 157: `fd45d2d5-cef6-4e33-8131-d0a912606815`
- Row 167: `29c2ba1a-63ec-ff31-b952-7d61e04b9447`
- Row 170: `f2ab1242-ffb9-ff3d-a0ba-555c34f7b715`
- Row 191: `3a786358-9145-b73e-8574-84fa99c65bff`
- Row 192: `daa6ab12-203c-4d3a-924b-78364f7b007c`

### Backhoppningslandslaget (6)

Reason: Ski jumping: Swedish starters are not confirmed for this event.

- Row 58: `5e7af4db-52bf-8638-b236-e15ac370f250`
- Row 93: `9f2d958b-2d75-d533-addf-4b56b97833e7`
- Row 104: `c79b164c-af2c-8637-8626-ec903e234886`
- Row 118: `78de8720-1738-773f-99f2-885418635a30`
- Row 168: `41b55dc5-c167-203f-a5d9-9997a12714a5`
- Row 184: `c55689db-f300-fd33-a07f-628c57beda54`

### Beach Volleyball (15)

Reason: Beach Pro Tour: Swedish entry is known; this broadcast’s match and coverage are
        unmapped.

- Row 45: `c4ad9edb-4c0d-6737-a453-0a9b2e8c8ec7`
- Row 46: `9c00afeb-742c-5437-ac60-8bcd2748402b`
- Row 61: `fe260829-f35a-ff34-ad37-2fa352755070`
- Row 68: `6daf2b55-18bf-7636-9e52-3e6752b7ceea`
- Row 79: `576df2d6-8e69-013d-99f1-927c930c6792`
- Row 80: `12729662-1564-2e3f-9d98-536409b6dbcc`
- Row 125: `7251f3f2-a86b-ce3c-8411-79638975a771`
- Row 130: `72da0595-30b2-f335-b07b-1d48744a7ddd`
- Row 135: `4144a0cf-4975-7130-82fb-d1bebd8f5c4a`
- Row 143: `89a27248-649d-be38-bd71-cd2eac9ee427`
- Row 145: `bf0c4602-ae31-823e-97cc-4fd17ea6f7c7`
- Row 182: `9b0d6319-15d4-1334-8b1d-7ad83307b1f9`
- Row 185: `1a377006-d934-383e-9427-4e790b0c6eb0`
- Row 195: `2d184071-20bf-2b33-a50c-0006d23e3fbb`
- Row 197: `2a7c6b8c-61f9-ab39-97f8-86bb381694aa`

### Champions Hockey League (2)

Reason: Champions Hockey League: Swedish club is named, but venue and team mapping need
        confirmation.

- Row 222: `4d4017f4-8ea4-8f36-8c97-33a7dd9fd972`
- Row 223: `a387c889-9072-2a3f-a40b-7f19fe0d13ae`

### Cycling (2)

Reason: Cyclocross: Swedish participation is not confirmed.

- Row 174: `0d77f140-f208-d234-918d-0d3fcd1b5f51`
- Row 177: `d300134a-85bb-163a-ad92-9b1ac357ae0a`

### Cycling (1)

Reason: Participation or broadcast-to-event mapping is unconfirmed.

- Row 183: `ddcc1ab0-1fa4-b932-8a1f-6cc89e4b032a`

### DP World Tour (10)

Reason: Mauritius Open: Swedish entrants are confirmed, but broadcast coverage by player is
        unknown.

- Row 13: `06dbeaee-924f-103d-8b7a-97951eda9eb8`
- Row 14: `5a379c69-ee22-d33d-914b-68a5c23fc943`
- Row 15: `bb325d2b-2983-2c34-9130-1a1d22fa7ae6`
- Row 37: `a7fe20a8-bc6c-1534-8a48-0ba5e0887adb`
- Row 38: `af19088c-33f5-a734-8d0e-65a60c7f010e`
- Row 39: `b98d1e0e-f95c-fa36-98c4-07b0003a2cb2`
- Row 90: `2f5fbeb5-4222-c135-a4f7-b9e4f2add4e8`
- Row 91: `6a7d2347-e005-4232-8ed6-c0c4a13de8b7`
- Row 153: `5b2e6926-76ec-b132-8f0a-5179683e3f39`
- Row 154: `7a31dc0a-f019-5f3f-9420-dd4d5ca9ebdf`

### Equestrian (1)

Reason: CHI Geneva: Swedish participation is confirmed, but the provider listing conflicts.

- Row 180: `9c809b38-98dc-3132-b62a-8b93639f057a`

### Equestrian (1)

Reason: Hong Kong Cup: Swedish jockey participation is not confirmed.

- Row 149: `8e5b64e4-f968-513d-b034-3ed7d9a1e56e`

### Freeskilandslaget (2)

Reason: Snowboard/freestyle: Swedish event entries are not confirmed.

- Row 82: `5a430c09-6784-4d3d-8aad-99dd2ad4e9d5`
- Row 138: `3bb97232-fa69-c733-b30d-05bdce3c16fe`

### Innebandylandslaget (D) (1)

Reason: Floorball: the women’s quarterfinal listing does not identify a Swedish match.

- Row 65: `e3fc230a-3f73-d430-b62a-f66c8d191544`

### Innebandylandslaget (H) (8)

Reason: Floorball: later-round Swedish participation depends on earlier results.

- Row 119: `33aa47a5-47cd-2d30-b132-d473777b657b`
- Row 120: `ee93d5ec-8cea-7d31-b4a0-8fcf4dd33312`
- Row 131: `23326fad-9c10-cc3a-8057-7017c7779487`
- Row 132: `e83f4d21-398c-b939-b252-e9160b881e7f`
- Row 169: `b2a9dff0-16c4-f234-85bc-95b9e358ace6`
- Row 186: `14d3407e-b649-3c36-8298-72bce5c97192`
- Row 187: `6c751721-3e2a-b03f-b247-cef06b44441a`
- Row 189: `bfe0aec1-bc23-d234-bbd3-70879603c0fd`

### International Luge Federation (5)

Reason: Luge: Swedish starters are not confirmed for this event.

- Row 84: `89460338-02c5-2233-bcbd-ec7407dbaf4f`
- Row 85: `dd597401-249c-a830-86df-483b56a9539d`
- Row 86: `d86add34-2aad-9c36-8ddb-7f2d2eb4d29d`
- Row 95: `0fc50601-5f43-d832-88be-174f795b4bf9`
- Row 162: `97c9eeb1-ab45-2c3f-ae58-85d36503fa09`

### International Skating Union (3)

Reason: Speed skating: Swedish selection is known; race and broadcast mapping is unknown.

- Row 60: `3ce16fe6-43bd-c835-8d01-a30f02e33db3`
- Row 112: `1bb8759a-f401-2b35-9393-a21e1562d37a`
- Row 178: `1444fc8d-f7da-e732-9d67-ad3142145acc`

### LPGA Tour (1)

Reason: WTGL: Swedish participation and the broadcast match are not confirmed.

- Row 230: `4149671e-f5ca-b03e-aa3e-2fa1e7871906`

### Längdlandslaget (15)

Reason: Davos cross-country: Swedish team selection is known; race-to-broadcast mapping is
        unknown.

- Row 56: `2a9169c7-0a7c-fe3f-a54c-949ca1c642e2`
- Row 57: `00ccdb20-6350-8333-acdf-f5d9ff83b822`
- Row 59: `e0770d0c-8fdf-a435-8685-c7f82f15ec6e`
- Row 67: `3a2bc494-9b9d-e731-9fbf-75982b6ed697`
- Row 69: `b0191e6d-fd01-de34-a34d-2c638aa2aadd`
- Row 70: `903a2ccd-dd00-8c31-a809-c2023bae8c57`
- Row 71: `cf2f05ba-a090-7035-a7b4-aa5315e52317`
- Row 114: `1dd89c1a-b270-6035-b53e-746c2eb62d44`
- Row 115: `1d0222b4-d536-d530-b078-de3252a7f028`
- Row 124: `577e224a-c20d-fe3e-b742-cc5a50d0ac64`
- Row 126: `ee728a8d-e317-de3e-9e8f-e41ec7bf919e`
- Row 160: `0bd39e32-05fe-ea30-90ab-3d3cf1aa6d3c`
- Row 161: `430c3adb-4cab-4b3b-9fe2-766af5368864`
- Row 175: `72f46fc6-b08b-303e-90f2-452847e58add`
- Row 176: `ad749c93-2f45-8734-aec4-a06ac017e5ca`

### Längdlandslaget (10)

Reason: Nordic combined: Swedish participation is not confirmed.

- Row 36: `6cc1599c-b3e5-d436-81e9-bdf73724b32f`
- Row 40: `f6baba67-f770-023d-9f0e-d830496ceee6`
- Row 51: `b99a99e4-93c9-6b37-92be-fcdbbf6db34c`
- Row 52: `5462b74b-e57c-2d3f-a069-7cde2b3c3b0a`
- Row 87: `bf112656-4b77-5630-bb5e-4fb5b837d596`
- Row 89: `4f481935-e3a3-d134-8a46-c46ace384c1f`
- Row 103: `4bc63c06-c48e-c93f-a591-85f4f3674e85`
- Row 109: `8994ef63-4810-ab33-bc29-8cf3dd6ab502`
- Row 155: `17f355d3-5160-3c3b-88ec-3909050bf1e7`
- Row 166: `3c375b72-1390-fd32-a13c-ceee45915d3f`

### Längdlandslaget (6)

Reason: Participation or broadcast-to-event mapping is unconfirmed.

- Row 53: `ada21604-7b66-c634-b4b9-8d5544f146c6`
- Row 54: `b82b7756-b1ab-c834-ab65-33ac9ad2eb5c`
- Row 55: `4809bc97-ae2f-8e30-b276-08f039d7c928`
- Row 150: `bdc20254-1629-fc33-85c5-9def6ce93946`
- Row 151: `fbe68cd7-137b-a03b-bee9-d33a0dc3ac4b`
- Row 152: `4f745990-d521-1339-b057-6b8b5819888a`

### Motorsport (2)

Reason: Ferrari Challenge: Swedish entry is not confirmed.

- Row 62: `f33603fe-0883-8a3b-acd6-bd2625788c1a`
- Row 129: `79f61ca0-baaa-ee3e-8fb6-a7e4e8ba0754`

### PGA Tour (2)

Reason: PGA Tour Q-School: Swedish golfers are entered; broadcast-specific player coverage is
        unmapped.

- Row 137: `92c3929b-b5bb-8932-acb9-31d547ae5b29`
- Row 190: `8b02755f-6abb-c33c-9e15-d3f54d7f6bff`

### Puckellandslaget (4)

Reason: Snowboard/freestyle: Swedish event entries are not confirmed.

- Row 98: `152805cf-7c42-d239-bcbf-2a0598fdec9b`
- Row 99: `fb2d45c0-2476-ac36-a813-27863c7c823e`
- Row 122: `8de36109-f6ac-ae3a-920f-1bf0d1a7244c`
- Row 123: `ee1b7da0-6c35-383c-b32f-ee7f4ea4bbdc`

### Skicrosslandslaget (1)

Reason: Participation or broadcast-to-event mapping is unconfirmed.

- Row 18: `1ab6746d-632b-9a36-b17b-c653952bb4be`

### Skidskyttelandslaget (12)

Reason: Biathlon: Swedish team selection is known; start lists or later-race qualification are
        unavailable.

- Row 23: `90d4688e-ed13-563f-abd5-d85c27d81e0b`
- Row 24: `e82c4edc-0f61-193a-a8ab-d12abd324ea9`
- Row 49: `4ca9d6f6-c4f6-993b-b732-899125f7856e`
- Row 50: `5dc6fc96-8bcf-1f36-b213-22fdf210bb66`
- Row 100: `1e52d326-d11c-d33d-89dd-3e6d3dce83ab`
- Row 101: `418d6c9f-1aaf-b03d-a5ff-23f3fa44b4b9`
- Row 116: `174af7c2-5137-2735-b2a2-4bd768d6a71d`
- Row 117: `4bb9f153-c637-c13b-bb94-060986d20ebe`
- Row 164: `05ce9472-6f39-1038-987d-53062802e8d1`
- Row 165: `3e7b2dc1-9aac-ce3e-8be1-3c47d22a94a2`
- Row 179: `3aac0920-2a23-2139-b5a6-46386cac4571`
- Row 181: `c105ae3f-996e-bb33-a204-e9512b0f58b9`

### Snowboardlandslaget (5)

Reason: Snowboard/freestyle: Swedish event entries are not confirmed.

- Row 34: `e4c21515-2ec5-3f30-936b-9eef1a85dd00`
- Row 96: `cf2b1c52-719e-f83f-bfc8-4cfd94b664a6`
- Row 128: `56883892-d1cf-a13d-8e66-d76e354fb62a`
- Row 159: `687aed90-25de-3030-bca2-d5d01a1d43a0`
- Row 194: `41545f1c-d4fa-0e3a-9933-81dd9511cbe9`

### Table Tennis (9)

Reason: WTT Finals: the Swedish player is confirmed, but the broadcast-to-match mapping is
        unknown.

- Row 2: `2b088b4f-035f-b137-9612-a7dbfd5f7609`
- Row 12: `ce546059-78c9-0737-b437-685110e903e9`
- Row 16: `859b3405-1d4e-803c-9dce-081a3d6b0176`
- Row 35: `d80c4d0f-346d-403d-96ee-e8f176a3e311`
- Row 43: `3387ffd5-dda7-a533-9128-43a2e4f1b4ea`
- Row 83: `47411b32-adc8-103b-9cde-f6662ac09d65`
- Row 97: `f596a546-3043-483b-bce1-c51c69850a02`
- Row 148: `43603a50-2b95-373e-ac4e-e232bd95c90c`
- Row 171: `445b08f0-0947-2c34-8b44-8fb4b161f9ae`

### Tennis (1)

Reason: The 16:00–17:00 general slot follows Leo Borg’s named 14:00 match; no Swedish match
        mapping is confirmed.

- Row 121: `1618a636-bb3b-133c-b382-c05bea45d71d`

### Tennis (1)

Reason: UTS Gothenburg: Sunday participant and broadcast coverage depend on Friday/Saturday
        results.

- Row 172: `42b81329-7143-d336-964b-0867cb8d146f`

### World Snooker Tour (19)

Reason: Snooker: the schedule does not identify a Swedish player in this session.

- Row 3: `2b989c4b-ae34-793d-bc2b-6d7e40dcf488`
- Row 4: `465141a8-8a33-423c-bd46-a5c549002e18`
- Row 5: `5910881e-17e9-1d32-8c82-fe9ce895e7c9`
- Row 10: `2177debe-3262-6f3a-9a3e-275d71541b00`
- Row 11: `f8823116-0441-8b3a-b02e-a455e82784ef`
- Row 19: `7ee8a971-e04c-6a3f-8bbe-d5ce97d5d77f`
- Row 21: `e146491e-79d6-e13d-92c5-bc6f000daf26`
- Row 22: `fc0803bb-3ce1-423a-971a-20728d93fa77`
- Row 31: `1132ddb2-9d5a-e734-9fb9-a7d64085d2f5`
- Row 32: `de074648-05a5-ae32-88cc-7b8e4aebbc3a`
- Row 47: `06a7825c-1f0a-7132-bf81-393cea014cd4`
- Row 48: `3eea594f-853a-e036-8ca9-5e1e9a42e59a`
- Row 77: `29aeaba8-7e6b-2c3a-96ce-f73a3249c577`
- Row 78: `4090c71b-7024-163c-8fc5-f8a01657d390`
- Row 111: `72ed8b2a-fcd0-7432-91ee-7e09233d228e`
- Row 142: `acac1fb3-6520-fd3c-9b8d-41f546858087`
- Row 144: `b31e0ba9-097f-fb3c-9ff1-390c6f9c055d`
- Row 146: `24dda048-7058-f532-a0d7-2e5df4ebc6d3`
- Row 147: `3630877e-e79e-d838-ac50-648ca3ec2666`

## Outstanding research limits

- Davos cross-country: Swedish selection is known, but the feed windows do not map to a
  confirmed Swedish race. The Swedish Ski Association selection and FIS event 63004 schedule
  were checked.
- Biathlon: the French World Cup selection is known. IBU sprint start lists were not yet
  published; pursuit and mass-start entry depends on later results. See [IBU][ibu].
- Mauritius golf: Swedish entrants are known, but broadcast coverage could not be tied to
  their tee times. See [SG][sg].
- WTT Finals: Truls is the only Swedish qualifier; most session windows do not map to a
  match. See the qualification report from [SBTF][sbtf].
- Beach Pro Tour, skiing, alpine, ski jumping, snowboard/freeski, luge, skating, cycling,
  equestrian, and golf entries remain unresolved where official entries or exact broadcast
  coverage were not confirmed.
- CHI Geneva names Henrik von Eckermann, but the TV.nu provider and federation listing
  conflict. TV.nu lists [TV.nu][tvhorse].
- Men’s floorball later rounds depend on results. The women’s quarterfinal listing does not
  identify a Swedish fixture.
- UTS Gothenburg Sunday coverage depends on earlier results. The later Dec 12 general slot
  has no confirmed Leo Borg match mapping. The [UTS][uts] event page confirms the named match day
  starts at 14:00.
- World Snooker Tour session listings do not identify a Swedish match. No match-level link was
  added for the current broadcast windows.

The final report covers every broadcast outcome from the starting snapshot. The run checkpoint
was removed after the report and database reconciliation were complete.

[ibu]: https://www.biathlonworld.com/startlist/BT2627SWRLCP03SMSP
[sg]: https://www.svenskgolf.se/tournytt/svensktatt-nar-dp-world-tour-avslutar-aret/
[sbtf]: https://sbtf.se/landslag/truls-pa-plats-pa-wtt-finals-tungviktsmote-direkt/
[uts]: https://www.uts.live/league-2026/gothenburg/
[tvhorse]: https://www.tv.nu/sport/hastsport?date=fredag
