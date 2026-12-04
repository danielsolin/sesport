# Activity run report — 2026-12-04

## Run

- Started: `2026-12-04 01:29:57 UTC`.
- Completed: `2026-12-04 02:36:30 UTC`.
- Starting snapshot: 168 visible, unprocessed broadcasts across all dates; no activity links.
- Final outcomes: 4 processed, 33 rejected and hidden, and 131 unresolved.
- Reconciliation: all 168 starting IDs have one outcome; database status and activity links
  match all expected outcomes.
- Organization markers: 114 of 131 unresolved broadcasts have an entity marker; 17 remain
  unassigned. Sixteen new unresolved broadcasts received markers.
- Only application data and this report changed. No code, assets, schema, configuration, or
  deployment changed. No automated tests or builds were run.

## Activities created or updated

All times are Swedish local time. Each processed broadcast is linked, marked processed, and
hidden.

### World Champions Cup

- Existing group `198067a7-4327-48e4-a40d-a573d156e3ed` covers 3–6 December; no group data
  changed.
- Existing activity `269f4af4-669c-40c2-9ce7-80d4738c5a92`, Dag 2, 4 Dec, 15:30–22:00;
  linked broadcast `7b33081a-0e99-003f-987c-f32ae7cd8a65`.
- Existing activity `1102c823-92c3-4504-9ac3-df2a09817e58`, Dag 3, 6 Dec, 15:30–17:00;
  linked broadcast `c7d4a2f7-69ce-e536-84ff-9ea620b279b3`.
- TV.nu confirms the date-specific HBO Max windows; both activities have direct HBO Max links.
- The official PGA TOUR Champions tee sheet lists Henrik Stenson in Friday Six-ball Group 7 at
  08:35 ET (14:35 Stockholm time). The source is saved as `ParticipantStartEvidence` on the Dag 2
  activity. Because the tee time precedes HBO Max coverage at 15:30, no detail activity was
  created. The dashboard warning cleared, and the public card displays 14:35.
- Team roster confirms Stenson in Team Europe. Public cards show his age, club, and profile.
  No participant or star changes were needed.
- Public card counts stayed at 4 on 4 Dec and 6 on 6 Dec.

### SWISS Hockey Games

- Created group `e85990e1-c2ff-45fd-8a97-d351b8b020d1`, SWISS Hockey Games,
  2026-12-10–13, `sport_day`.
- Created activity `da7d941c-fa3c-437e-86cd-12999a382a8d`, Schweiz – Sverige,
  2026-12-10, 19:35–22:15 Europe/Stockholm, published, Match, ice hockey.
- Stored UTC range 18:35–21:15; TV channels are SVT Play and Kunskapskanalen.
- Linked and processed broadcasts `3c5d5008-9686-b733-8755-96b9db1edcb1` and
  `ed7da95f-7a29-9438-bd0c-bef55e026709`; both are hidden.
- Sources saved: 3 ActivityEvidence, 1 ParticipationEvidence, and 1 StreamLink.
  TV.nu confirms the program and SVT Play provider; SVT confirms the date and range.
  The direct SVT link matches the imported broadcast source. Kunskapskanalen uses its
  active channel-link catalog fallback.
- Federation release 4668811 (2026-12-02) confirms all 24 roster players and the
  19:45 local match start in Zürich. All 24 are active Person participants, represented
  by Ishockeylandslaget (H). No player-specific start time or detail activity exists.
- Public Swedish description marks the roster provisional and says it will be updated
  when the match-day lineup is published.
- Created Team `c6cfef03-412e-4108-9fd8-af93bf7b929b`, Genève-Servette HC, and Club
  `2b369ca9-87dc-4765-8e58-2c114ba66b38`, Varuträsk IF.
- Created hockey Persons: Filip Larsson `5dad22a3-76c3-4f9e-9d04-baafcb8ae292`,
  Magnus Hellberg `3241d1d9-1fb2-4a40-aa94-97e0d77cc9fe`, Hugo Fransson
  `0ff82c57-3179-48fc-ac2d-dda28e5b0506`, Victor Söderström
  `fd0bac00-b2db-44c3-bb86-267a6b9cb7d1`, and Filip Eriksson
  `dd3fdc56-8067-4c15-afbf-d9f08ec14681`. The existing floorball Filip Eriksson was
  not reused.
- Adam Boqvist `7e43925c-b281-41eb-99d3-5d9db487223d` now links to his current
  Geneva team and official club profile. Anton Lindholm `d39d1674-7fca-2109-3495-3d66e74bf2dd`
  now has birth date 1994-11-29 and Varuträsk IF as formative club.
- Added 12 missing national-team entity links so all 24 participants have a direct
  link to the represented Swedish team. Added 12 PersonFacts sources for new or
  corrected player facts.
- Updated current team URLs for Örebro HK, Djurgårdens IF, SC Rapperswil-Jona Lakers,
  EHC Biel-Bienne, SC Bern, and HC Lugano to official roster pages.
- All 24 participants have a birth date, dedicated profile, current Team, and formative
  Club. All remain tier_2; no star assignments were added. Public flags and linked
  profiles were checked on sesport.se. No detail activity was needed.
- Public page review on sesport.se: one card on Dec 10, with group title, Swedish
  description, 19:35–22:15 schedule, both provider links, and 24 roster rows.

### Public calendar counts

Counts on `https://sesport.se/?date=YYYY-MM-DD`; grouped cards count once.

| Date | Before | After | Change |
| --- | ---: | ---: | --- |
| 2026-12-04 | 4 | 4 | Existing WCC card; link and start time added. |
| 2026-12-06 | 6 | 6 | Existing WCC card; link and start time added. |
| 2026-12-10 | 0 | 1 | New SWISS Hockey Games card. |

## Rejected broadcasts

Every listed ID was hidden by changing only `hidden_at`; none was processed or linked.

### Rejected groups

#### R01 — Formula 1 listings (10)

The complete 2026 official driver roster has no Swedish driver. Source: Formula 1,
Drivers; https://www.formula1.com/en/drivers.

- `7a431d0d-398d-a639-a3a5-f4fbaba211f1`
- `7b5f95de-a7bd-573d-8124-98787b2b50ca`
- `81aa7373-b4ad-783b-bfc4-36be1c5c8a93`
- `0d4e098a-b50a-2330-b3f6-06c83063fca4`
- `421e2731-b66a-1f37-a403-b405646b9062`
- `d19fbd83-ac4e-193a-9892-b3f3b52bfc9d`
- `d67b16b3-6077-1733-ab06-09f44e484811`
- `91416544-b42e-5337-bd86-b0591c68a9ff`
- `3fead9f9-c9e9-6332-9f2a-f0f9cb299929`
- `a34d0b99-fd2a-3f31-ba1d-02901b8c43b5`

#### R02 — Foreign team fixtures (8)

These fixtures have no Swedish national team, Swedish club, or individual Swedish
competitor. The job excludes foreign-team fixtures even when they involve Swedes.

- `fca28aba-d0d1-ea3c-b357-eb748b1b082e`
- `55ab6576-b4ad-2432-b77e-2c733c6920f4`
- `c6ba1a5d-8566-fc37-bbf9-4e56a098ec58`
- `34a626c9-c296-163a-b2b1-433fefcd5d32`
- `246172fc-9fb2-1730-b25e-2b5c2f336dd2`
- `1d3dd848-1399-8036-9b0e-45839bd8c223`
- `97e6710c-b1d7-a934-9673-3131b8e164d6`
- `c8edac2e-341e-5235-a92d-503567d551f9`

#### R03 — Domestic fixtures (2)

Ystad IF–HIF Karlskrona and Skånela–Ystad are domestic Swedish competitions, outside
the eligible international scope.

- `e69e6b5a-3343-ed38-b6dc-d376db7567ce`
- `79b7fe25-ef25-093d-902f-0970bf050c38`

#### R04 — Hero World Challenge (1)

The complete PGA Tour field has no Swedish participant. Source: PGA Tour 2026 field.

- `1de647ce-2dc0-ff33-9b04-122c307736ca`

#### R05 — UFC Fight Night (1)

The official complete fight card has no Swedish fighter. Source: UFC event card.

- `c8ae4e45-a21b-3536-9840-e85778fa4da8`

#### R06 — ISU Grand Prix Final (1)

The official qualified field has no Swedish participant. Source: ISU qualifiers.

- `d3a08586-0171-353a-8fb1-d716f0c7c214`

#### R07 — Next Gen ATP Finals (4)

The official 2026 field has no Swedish player. Source: Next Gen ATP Finals field.

- `15b6e6f9-e341-cd3f-89af-97ed0b92b95e`
- `2d538acb-6477-7d3c-b6fd-ccfa7dc66523`
- `c1e129b3-6373-2d3d-ad0d-3f793f6bb45b`
- `e1bbd89e-b393-3931-ac2c-6a16f962acab`

#### R08 — Studio or placeholder listings (6)

NHL studio coverage, a magazine programme, generic Sport TBA listings, and a bare

Basket listing do not identify an eligible Swedish international event.

- `34b3abbc-fb8f-6838-8843-725bdf02d1fd`
- `7142762c-6838-9f3f-8c4e-65e67761135d`
- `943616c1-e6cd-f73c-b0ac-d26ccec82bce`
- `729758b4-2f6c-233d-b081-75bf89ef90ca`
- `f677488d-9c8a-3e35-8410-4637945ada63`
- `9111cc87-da72-273c-b786-019fda621647`

## Unresolved broadcasts

All listed IDs remain visible and unprocessed. Reasons and known organization markers are
recorded below. These items remain for a later run unless new evidence appears.

### Added today

#### U40 — Nedbank Golf Challenge, round 2

The official DP World Tour page does not expose a complete 2026 field. Secondary
tee-time reports name Swedes, but authoritative confirmation was unavailable.
Organization: DP World Tour.
- `31f1b8db-c173-6c33-9ee1-2d2f579925a2`

#### U41 — Mauritius Open listings

The 10 December listings conflict with the DP World Tour schedule, which places the
event on 18–21 December. Organization: DP World Tour.
- `06dbeaee-924f-103d-8b7a-97951eda9eb8`
- `bb325d2b-2983-2c34-9130-1a1d22fa7ae6`

#### U42 — WTT Finals sessions

SVT confirms Truls Möregårdh qualified, but no official order of play confirms him in
these two sessions. Organization: Table Tennis.
- `859b3405-1d4e-803c-9dce-081a3d6b0176`
- `d80c4d0f-346d-403d-96ee-e8f176a3e311`

#### U43 — Ski cross, Val Thorens

The event date is known; the FIS page has no start list or results. Organization:
Skicrosslandslaget.
- `7cdb0f1b-07e4-0c33-9ccb-cae039c2c4cf`
- `9b38dff5-cfc8-b232-89b3-1f06245cd31f`

#### U44 — Snooker Shoot Out

Event dates are known, but the complete official draw and Swedish entry list are not
published. Organization: World Snooker Tour.
- `fc0803bb-3ce1-423a-971a-20728d93fa77`
- `de074648-05a5-ae32-88cc-7b8e4aebbc3a`

#### U45 — Scottish Open listing on 10 December

The official event schedule is 14–20 December, conflicting with this listing date.
Organization: World Snooker Tour.
- `fe90c74b-ba07-c93b-98b6-c8a8ebf8135b`

#### U46 — Biathlon women’s sprint

The Le Grand-Bornand event is identified, but no IBU start list is available.
Organization: Skidskyttelandslaget.
- `90d4688e-ed13-563f-abd5-d85c27d81e0b`
- `e82c4edc-0f61-193a-a8ab-d12abd324ea9`

#### U47 — Beach Pro Tour Itapema

The FIVB playbook confirms the Elite16 event on 9–13 December. Match schedules follow
the preliminary inquiry, and no complete team list is available. Swedish participation
remains uncertain. Organization: Beach Volleyball.
- `5794b834-ec86-2f3d-a07e-7da615501343`
- `226f46d5-343e-4d36-bc62-7e4f1c49c0d4`
- `078dd37b-c694-5b34-80f3-2c307c73d2dc`
- `c4bae526-50f4-a23b-ac7f-9b226bad40b1`

### Older unresolved groups still visible

Reasons and organization markers are carried forward from the 2026-12-03 report. Only
IDs present in today’s starting snapshot are listed here.

#### U01

Current Golf Australia first- and second-round lists confirm Christofer Blomstrand, Adam Wallin,
and Sebastian Söderberg. DP World Tour confirms the general world-feed times, but the imported
listings do not identify whether the featured coverage follows their groups. Later-round entries
depend on cuts. Organization: DP World Tour.

- `5f3ad90a-2eff-e93a-ab11-33737cf6e081`
- `6bc051d7-8329-b13b-b43c-a6f0e90c9627`
- `f2d668b9-d8e0-283b-9c37-58e259292293`
- `837281a1-079d-3c36-9c98-2e45fb66662f`
- `7ef30fd4-5894-5633-9f0d-498c01d835a3`
- `c608dde9-fac6-ec3b-bc23-b898d4c89452`
- `f91abc30-f81a-453c-860a-2d6b3f880469`
- `dd38eddb-1164-6233-9b62-4f47ccc8e6c8`
- `6b978d7f-b230-8838-9c72-4e1815ff6e57`
- `b7aeb496-d1af-d93e-82c4-49272e8a3c11`
- `a7891a87-2db8-5f3f-995b-5ed645eb4bbe`

#### U02

Official field and a third-party Swedish player listing conflict; no complete official field.
Organization: DP World Tour.

- `47856f26-85e7-e23c-9076-a1332023583a`
- `d79954c2-0f22-c431-b915-46858314d571`
- `6895044d-c2fb-6030-9e26-6ed6f68f5817`
- `e3e2adb5-fdc5-8732-ae32-ad32664d1e5b`
- `79f8bf7f-bf05-0533-9ad8-a529c863457c`
- `9ac9a76e-a2cd-203c-b97b-f29809fd7e88`

#### U04

The Swedish squad is official; finalists for the future session are unknown. Organization:
Swimming.

- `1b75d02c-60f5-4f30-83ed-abfb65e687dc`
- `518ce780-c044-683a-9922-68123aff3ae3`
- `f72283df-dc40-c83b-913f-b4773e2e5a12`
- `8d1505c8-d348-a036-804f-d210e1398321`
- `fd544a73-6e0a-1d38-a56c-d3071d70eaa5`

#### U05

Swedish squad is official; finalists for the future session are unknown. Organization: Swimming.

- `05435b9e-b37d-d337-8ea2-a3f3e85ceba8`
- `3ce8078a-f671-1339-9b94-c8a58bf46124`
- `c57a13e8-dc39-5f32-a6f7-12cf4c345340`

#### U07

Team Sweden is confirmed, but the official racing schedule and segment lineup are incomplete.
Organization: Sailing.

- `bd8800f7-55cf-8d32-8e94-46284550309f`
- `18ad4ef5-d58e-5739-98ab-869dbfd47256`

#### U08

FEI event entry list is incomplete; class start lists do not identify all Swedish starters.
Organization: Equestrian.

- `e234021b-1888-da39-a488-43b5490bdd81`
- `25bbf827-d987-2737-b4c3-f8f54d6eed9d`
- `5b798293-dce9-9235-ac3a-0a0d001f131b`
- `98d195a9-1af4-833a-b93f-a0f1080c051b`

#### U09

The listing does not identify which Innsbruck World Cup event is shown; event and Swedish
participation are unverified. Organization: not established.

- `52333c63-4951-403b-afce-f758aa23c9d6`
- `9bdc2cfa-3f2c-833c-adf8-ce0aee5cb4ff`
- `4371fcc8-1ae1-463e-9104-450703fa42cc`

#### U10

FIS Trondheim start list and official Swedish selection are not published. Organization:
Längdlandslaget.

- `dcee3081-e279-e136-89f6-682ebd43f3ef`
- `aebdb1d1-3a04-3233-84d8-f838e79770c1`
- `e34cc94b-ce5d-ff3d-8ccb-5703d500325c`
- `15b64b2e-52d8-9632-bd02-49d5f7ad7e0d`
- `5cdd4947-80ba-d33b-8986-6d4c0e435b7c`
- `2da07391-daa3-943b-9290-10dcc6d0d543`
- `b2c0f661-c478-4030-b83a-a7a4cba08cb3`

#### U11

FIS schedule and the Swedish squad are known, but the race start list is not confirmed.
Organization: Längdlandslaget.

- `8de057a0-1353-143a-9208-0d74aa8e98b1`
- `544ccd74-064f-d232-a2c1-72ebcdf4d544`
- `078e84cb-c918-293a-859e-b363b1aed382`
- `8fce2755-9d70-f834-bcf0-5a219897d583`
- `d77dcbf7-e9c9-193e-957c-f3c8541890b3`
- `00185367-9152-9731-9011-678cc64db436`
- `8d2b40e5-e746-e03d-b81b-b45f9030c61b`
- `296f9e8d-8034-6335-aa1b-fea0471987f1`
- `dba2fdd6-6b6d-3131-b9ca-68504a4ee5c4`

#### U12

The official Nedbank field page does not expose a complete 2026 entry list. Secondary tee-time
reports name Swedish players, so participation needs authoritative confirmation. Organization:
DP World Tour.

- `8e5ad6f0-d7e9-3734-a390-148cfcc7856b`
- `cdf3bfe7-a172-ee38-a983-5a533a284e55`

#### U13

FIS event is confirmed; Swedish entries are unconfirmed. Organization: not established.

- `75ffaa99-02ac-ff31-9d55-3fc3085ebabf`
- `859a5f1d-5fcd-4e3c-9d18-51831f1ff2a3`
- `c09b9389-dbe9-083f-a3a2-4d2d69e78f97`
- `fbeebe4b-c099-1f3a-b116-bf7d6e93ce10`

#### U14

IBU start list is not announced; the current Swedish roster does not confirm entries.
Organization: Skidskyttelandslaget.

- `2d894f6c-5ea3-ed35-a40a-3a1ff1a454c3`
- `ce2763c5-237c-7933-8c72-e2dcdecd550c`
- `2d04174b-753e-6934-99fc-f0afa2fa6366`
- `cd7d4bfe-970d-403c-ae33-707d6b7eb87e`
- `7a1a9e42-69b2-f338-94d8-d155013d5b0a`
- `b8dc894a-6c66-1b30-8c6e-c794d06fc189`
- `843faaa6-2ee6-373b-9328-a9bf37387f0b`
- `8b19665f-68e4-743c-b5dc-27133a0a7ab8`

#### U15

The Swedish team is selected, but the IBU start list is not announced. Organization:
Skidskyttelandslaget.

- `cfa4df4b-0be2-763c-b27f-ac4a2acd6c80`
- `e73aae7e-b1f1-223c-b726-9ec5e327edd3`
- `22233999-eda1-4138-a2ab-88663efb70f0`
- `06839da7-5ab2-3e35-b217-84a5a9e944d1`

#### U16

FIS event is confirmed; Swedish entries are unconfirmed. Organization: Längdlandslaget.

- `be4d4253-3016-f831-8eb4-8f4d41b85c1a`
- `e0518db8-f05e-f03d-9454-7084fff1e1b3`
- `330cc8a7-e83c-4d34-9ad8-dad239521b03`
- `47a73e7d-2932-e934-b3e6-895b8430cd0a`

#### U17

Official WST schedule places the Scottish Open on 14–20 December, while this listing is dated 4
December; the event mapping conflicts. Organization: World Snooker Tour.

- `bdd32419-3f46-d530-a245-6ca4794cb751`

#### U18

The generic Snooker listing does not identify a competition or session. Organization: World
Snooker Tour.

- `c86e4fa5-258b-ea39-afc9-308b2ba46085`

#### U19

Complete official participant list for the broadcast class is unavailable. Organization:
Equestrian.

- `a76af36f-c48b-103f-b799-bd3fb1a93031`

#### U20

FIS event is confirmed; Swedish event entries are unconfirmed. Organization:
Backhoppningslandslaget.

- `8b093ef1-64e9-d634-b2e1-37d30bca643f`
- `a887cf11-befe-e732-b9a5-772767822d5a`
- `fab20069-aa39-053b-8043-76e3e7db52e8`
- `c678fea9-3830-0a34-96a6-7ea6143a3f26`
- `84b15c47-0c7f-2535-9cf4-e7ac4a01c0b7`
- `b4f14092-f642-b538-a834-e2cc1a1b3e63`

#### U21

ISU event is confirmed; Swedish entries are unconfirmed. Organization: not established.

- `4ef451c1-d492-b734-9a41-07f7c73203b5`
- `5df03b11-82de-0a33-9a56-d70f250de948`
- `de60daef-4b60-663f-81dd-af04c52ae62c`
- `b83621ec-1c40-e23c-94f1-5e759a00dff9`
- `87eecd50-2ed4-6230-9681-f48f9215d02d`

#### U22

FIS event is confirmed; Swedish entries are unconfirmed. Organization: Snowboardlandslaget.

- `edbedbc3-4e3c-9c31-824a-f806af069efa`
- `815153a8-7905-fc37-908e-e30aa1083fe9`
- `942de0d1-eb9d-d535-8db3-c7df5a79cf31`

#### U23

FIS event is confirmed; Swedish entries are unconfirmed. Organization: Freeskilandslaget.

- `8e54b013-3930-563c-96cf-187355d0670a`

#### U24

The Swedish squad is known, but finalists for this future World Aquatics session are not yet
confirmed. Organization: Swimming.

- `16bd3047-a5a3-e03d-b087-cabb752507f2`

#### U25

Official WST schedule places the Scottish Open on 14–20 December, while this listing is dated 5
December; the event mapping conflicts. Organization: World Snooker Tour.

- `d52800af-efde-2636-b553-9946ef0c1073`

#### U26

FEI start list has no confirmed participant entries yet. Organization: Equestrian.

- `0af73a0b-1dbc-3333-8711-00c1996e8713`

#### U27

The Swedish players are confirmed for rounds 1–2, but the cut and final-round entry are not
known. Organization: DP World Tour.

- `51363dc1-1cb1-4a32-b341-d85da066fee4`

#### U28

The official event schedule conflicts with the broadcast date. Organization: not established.

- `527702d0-b44a-0b3b-bdf8-37b5f51310f4`

#### U29

IBU start list is not announced; the current Swedish relay roster is unconfirmed. Organization:
Skidskyttelandslaget.

- `2890bf45-7653-4636-87ff-cef0ecab382e`
- `3bc39bbf-cf38-d132-901f-6d1e0de04514`
- `abc9b2ca-dd1c-1c38-862b-ab78ba131fe7`
- `cf5fc873-8653-783d-a811-537e3c3fcb9e`

#### U30

The Swedish team is selected, but the relay lineup is not announced. Organization:
Skidskyttelandslaget.

- `4e7a693c-2d43-b13d-bd31-472e98536051`
- `f7043f4b-11b9-2934-b8ff-d0938ff89eba`

#### U31

Complete official start list has not been published. Organization: Cycling.

- `d92034ec-28af-af3e-ac10-8312d2f0bea9`
- `06e7159a-c4aa-e835-b56a-c6d61e7cd8cb`

#### U32

The Superprestige event date is confirmed, but an official start list is not yet available.
Organization: Cycling.

- `1db931bd-989f-183a-9b05-33189731616a`

#### U33

Official WST schedule places the Scottish Open on 14–20 December, while this listing is dated 6
December; the event mapping conflicts. Organization: World Snooker Tour.

- `8ce2b0db-839a-3938-9b27-e01cf1de0e5a`

#### U34

FEI event entry list is incomplete; the Grand Prix start list is unavailable. Organization:
Equestrian.

- `9a47535c-2097-d830-9d12-f038e037b507`

#### U35

The listing names Sweden but the fixture, team, opponent, and competition remain TBA.
Organization: not established.

- `63a7711d-a8f9-0a3c-b928-deb0cf80361c`
- `99a43b28-0813-4134-9007-4a23d3cf0837`

#### U36

SVT confirms this WTT session, but no official order of play confirms Truls Möregårdh in it.
Organization: Table Tennis.

- `2b088b4f-035f-b137-9612-a7dbfd5f7609`
- `ce546059-78c9-0737-b437-685110e903e9`

#### U37

The Shoot Out dates are confirmed, but the complete official draw and Swedish entries are not
yet available. Organization: World Snooker Tour.

- `5910881e-17e9-1d32-8c82-fe9ce895e7c9`
- `2177debe-3262-6f3a-9a3e-275d71541b00`

#### U38

Official WST schedule places the Scottish Open on 14–20 December, while this listing is dated 9
December; the event mapping conflicts. Organization: World Snooker Tour.

- `c4adfa7f-3224-e63e-a8b2-1c4f5068f28a`

#### U39

The listing is only a placeholder for a future Sweden football broadcast; the match is not
identified. Organization: not established.

- `518be7a4-4ef1-8a39-82d7-d2ceb5daa2f3`
- `891c5b3c-0e8d-6430-b414-f2fa8908a63f`

## Shared evidence and verification

- Formula 1: the 2026 official driver page has no Swedish driver.
- PGA Tour, UFC, ISU, and Next Gen ATP official entries support the complete-field
  no-Swedish-participant findings for R04–R07.
- WCC roster and broadcast schedule identify the event. TV.nu confirms each HBO Max
  broadcast window; direct HBO Max event links are stored on both activities.
- The PGA TOUR Champions Friday tee sheet supports Stenson’s 14:35 local start. Its
  full URL and excerpt are saved as `ParticipantStartEvidence` on Dag 2.
- Swedish Ice Hockey Association release 4668811 confirms the 10 Dec match, the 24-player
  roster, and its 19:45 local start. SVT Play confirms the broadcast window and provider.
- Official club and federation profiles support the created and corrected hockey
  Persons, clubs, and current team links. All 24 participants have verified profiles and
  source-backed birthdates. No new star assignment was justified.

## Dashboard review

- Authenticated to `https://sesport.se/Admin/Dashboard` using `Admin__Password` from `.env`.
- The PGA tee-time correction cleared the Dag 2 missing-start-time issue.
- Final dashboard: no upcoming activity issues, no open todos, no current AI alerts, and no
  pending, running, or failed AI runs.
- Public date 4 Dec was reloaded after the correction: HTTP 200 and 4 cards. The WCC card shows
  Henrik Stenson at 14:35 and the saved tee-time source.
- Public pages for 6 Dec and 10 Dec were also checked after their activity changes. They show
  6 and 1 cards, respectively. Their counts did not change after the earlier Step 6 review.
- All public presentation checks used `https://sesport.se` only.

## Validation

- All 168 IDs matched the expected database state: 33 hidden rejected, 4 processed and linked,
  and 131 visible unresolved.
- `git diff --check` passed and every line is at most 100 characters.
- No automated tests or builds were run, as instructed.
