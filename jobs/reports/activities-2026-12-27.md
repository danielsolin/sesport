# Activity run report — 2026-12-27

## Run summary

- Start: 2026-12-27 15:33:09 Europe/Stockholm.
- Database: `sesport`, verified through `bin/dbc.sh` and `.env`.
- Starting snapshot: 105 visible broadcasts, all unprocessed and without activity links.
- Final outcomes: 31 rejected and hidden; 6 processed and hidden; 68 unresolved,
  visible, and unprocessed.
- The database audit matched every starting ID with exactly one outcome.

## Processed events

- `b7872ede-1d48-f839-bb46-ed8edc99680b` →
  `9a7ec794-dd8f-43e5-b409-7cf2bdf53fc9`, public date 2026-12-28:
  Frölunda HC–HC Davos, 20:05–22:05, Sportbladet Plus. Published in the existing
  Spengler Cup group with 21 Frölunda participants.
- `843e10c2-2c21-1c3c-9be7-b6d967d55a2b` →
  `290dd103-698e-4871-af53-46d2500d8793`, public date 2027-01-01:
  reused the Viaplay prologue activity, 11:40–13:30.
- `9620bcab-86df-6533-b259-d5ffb5e8cf94` →
  `ba9889c3-9eba-4c4f-8d37-a57837303c2b`, public date 2027-01-01:
  reused the Viaplay Sport prologue activity, 11:45–13:00.
- `dd3e07d0-e719-1733-854f-1254d09bf70e` →
  `44aa2584-ee33-46c4-84c4-3320efaca18d`, public date 2027-01-02:
  created the women’s 20 km activity for Viaplay, 10:00–12:15.
- `65b538fa-5afe-b432-82bb-f6cd572f330b` →
  `10e95a3a-853e-4756-b15a-98973a84b48e`, public date 2027-01-02:
  created the women’s 20 km activity for Viaplay Sport, 10:25–11:15.
- `31022c89-ad7e-9532-a5d9-b84f39be7065` →
  `fcb1fc07-78d2-4183-85fb-be88df9fee0b`, public date 2027-01-02:
  created the men’s 20 km activity for Viaplay Sport, 14:15–15:05.

All Tour de Ski activities use the existing group and Längdlandslaget organization.
Each has 19 Swedish athletes from the official Swedish Ski Association roster.
Times were checked against TV.nu and the official Les Rousses schedule. Direct Viaplay
links were saved where available; Viaplay Sport uses the channel catalog fallback.
The TV.nu detail URL for the men’s broadcast returned HTTP 404. I replaced its evidence
URL with the verified Tour de Ski schedule page. All six broadcasts are linked,
processed, and hidden.

## Rejected broadcasts

Only hidden status was changed for these rows.

### Darts — 6

All four Swedish entrants had been eliminated before the scheduled rounds. Sources:
PDC draw and results; Aftonbladet report on Swedish exits.

IDs:
  `3954a566-d53a-b930-82db-5cb3d76bebe0`, `401eaed8-e3c5-4039-8c10-c83214491bcd`
  `7a62cd97-80ee-5237-9564-db331ec36f91`, `9320ac34-3365-d23d-9ae3-15d29b87b200`
  `b60f3c88-a040-ce35-bfd2-0aaa47b23a08`, `e2fae5bb-9e91-f432-884d-8d17f666f694`

### TGL — 1

Foreign-team fixture. Source: TGL fixture listing.

IDs:
  `7661919b-e6f0-5634-9f94-a27d2e39b6eb`

### United Cup — 1

The official 18-team field contained no Swedish team. Source: United Cup team list.

IDs:
  `e9f0c317-5477-1f3e-9e38-84cdccc18712`

### V75 — 4

Domestic Swedish harness-racing programmes, outside the job scope.

IDs:
  `5e2b6332-d0d6-9b37-b0ed-e19e07743a89`, `7c27e218-9c38-1c31-b352-643155eea63b`
  `9d62b005-19b0-883b-9a70-467096e8cb09`, `f4cff18d-5e43-923a-9668-2c06f9738884`

### Bandy — 4

Domestic Swedish league fixtures, outside the job scope.

IDs:
  `4752d536-4144-843d-b690-eefa68c44a93`, `97d02d72-c84f-5534-a237-c41fc79971bd`
  `df80beb9-2d6c-9733-8c2f-e053d70930c5`, `e837165f-3d62-e83f-bf79-62f43a0bc586`

### Finnish Liiga — 6

Fixtures between Finnish teams; foreign-team matches are outside the job scope.

IDs:
  `02339aa5-5b7f-1338-9d08-f6d16d155568`, `13e71088-0aa9-b93f-973e-b98699446c86`
  `648c1a75-2cf9-6f3a-904b-7bc929718637`, `d2e4deb8-cc90-0036-aa1f-dec59e3faece`
  `da94650f-fcb0-0b38-b38d-911250290172`, `f362800f-bac5-d53a-8272-a2c4476e6340`

### NBA — 1

Foreign-team fixture, outside the job scope.

IDs:
  `99bcd83c-d61e-493b-b092-55f580d839e2`

### Sporting CP–Santa Clara — 2

Foreign-team domestic fixtures, outside the job scope.

IDs:
  `13b326b2-22c9-6039-9598-58d83f841be5`, `e99e72c7-e5f9-c23e-80cb-6393ddb6f0bd`

### Studio and pre-studio programmes — 6

Standalone studio or pre-studio coverage, not competition broadcasts.

IDs:
  `3b28d41f-9c8e-6b39-9283-29f7c127b8da`, `43bc0d1a-730b-0a39-9984-421742f01491`
  `716e99c5-7a3f-cf35-89ff-8e60c8428af8`, `7e0ef4fc-fc22-423e-82aa-7d02d8afc07e`
  `91830df7-a993-f532-b85f-2e42c0e5c8e2`, `cb03f6c6-2ef9-203d-9424-86ae4c13c97b`

## Unresolved broadcasts

These remain visible and unprocessed. Organization markers are set as shown. A dash
means the existing organization marker was already correct.

### Alpina Landslaget — 17

Alpine: event timing was known, but official final race start lists did not confirm Swedish
entries at run time. Sources: FIS event pages for Gosau, Bormio, and Kranjska Gora.

Corrected organization markers (5):
  `60ace3dc-03bb-cf36-b493-7ba9c145b222`, `61b8beb2-50c6-1d3d-82e4-6a0979a8f133`
  `9281e36b-d57a-923b-b844-d9571a136a68`, `95dc4cec-b465-583e-b884-8ab2c6294ad0`
  `ef8dfcf3-63f0-4f3e-8f92-cda685cddc68`
Already correct (12):
  `2a03d143-f97a-7630-b91e-b7f691570afd`, `3df107f5-8d3e-d730-84f4-d7358ddec5a9`
  `4f0da539-936f-153d-b73a-c43967644d10`, `51faf753-5752-b032-b6cf-8bd850b82b51`
  `7bad0b7f-0ed3-f334-9eb3-fd288ed2cb41`, `910425e2-8db9-653f-92f8-013724973692`
  `a17e1b82-ceee-653c-b839-4d73637c5350`, `b3e6695e-fff9-db3e-899b-f1e7f7679755`
  `b558579c-e0a2-6d3f-a678-e5ece7c91f2b`, `d1fcd387-ef9b-6038-8264-61511cc35c35`
  `d607a7c0-1713-1e33-a00e-fb7b0cd0b9c5`, `f8fb5add-fc47-9b35-b551-9b5bec5f32ba`

### Backhoppningslandslaget — 10

Ski jumping: available FIS event information had no complete entry or start list to confirm
Swedish participation. Source: FIS Oberstdorf event page.

Corrected organization markers (1):
  `544238ff-7a72-b836-a20e-1967867a5a10`
Already correct (9):
  `164e2f39-77ca-2d30-b1fd-cbd44a78f34f`, `494b794a-16c1-a238-a43a-0146fba7d9ee`
  `53faa192-94e2-8738-ad26-356ed9ba69e0`, `72f5084e-5193-fe39-bdfc-b8c0f4888625`
  `7fceca89-6780-e93f-adc7-a54909e40929`, `a7a4a877-7ad3-b930-a7d6-968c4ae49478`
  `eaccc550-8e67-a83a-9fee-593a56899aa8`, `f904642b-df0a-213d-a104-2df2a32cdf14`
  `fe27edb2-fe60-013b-9681-795481ed73dd`

### Cycling — 19

Cyclo-cross: complete official entry lists were unavailable; Baal listings also conflicted on
the venue. Sources: UCI calendar, Diegem organizer, and Gullegem organizer.

Corrected organization markers (9):
  `1b8d91c9-1d24-4133-904f-7722dd1b6288`, `253bb54d-6b96-7d31-8e02-b037e3d7f80c`
  `927f4a7f-3403-2d30-8d68-9f107e85e29a`, `98fcf267-6c95-613a-8822-2deea5062d33`
  `a0d950ca-ca6c-fa35-b6f3-39e50386fdc0`, `a82072a7-37c0-f33d-ae22-d40a40964af5`
  `c4eca900-e9f7-953a-9479-d7eb9044d942`, `e6607086-3d8f-4330-9f68-605a102c8d3a`
  `f3add7b9-652c-cc3b-b7a3-e93f37dc0f2c`
Already correct (10):
  `013a89b5-999f-253b-976b-4dfe73d3fecb`, `1e482e6d-f43a-5d32-8d9b-c2745d613c36`
  `3434bcc2-1cf2-1633-bbc1-a24052b15a8a`, `3be57e87-1423-3734-8eef-db40e4b5dbbf`
  `605733bd-5d60-4631-a2ec-2c0c900fbe5a`, `646802b2-09d2-d63d-a4db-081ca6ef9ff6`
  `7d6370a4-2fc2-8b31-9b8c-432a48f161ef`, `7ef182d0-f664-833b-bf83-7811ae39edc7`
  `95b7ba95-5348-f137-aa20-a6542ce21374`, `b7729b5f-4cf5-fc32-85a0-1665e4c90d92`

### Equestrian — 3

Mechelen: CSI5*-W entries were reported, but the class 08 World Cup start list did not confirm
either Swedish rider. Sources: FEI schedule and Hurbra report.

Corrected organization markers (3):
  `8e04d95a-e8a3-6336-913d-2f15939ed32c`, `f9165310-07a7-ec3b-a5ea-a64ac127a25e`
  `fd48296d-0b9a-4a3a-af1b-bc8204f9268c`

### Ishockeylandslaget (U20 H) — 13

Junior World Championship: generic quarterfinal and finalist placeholders did not identify
Sweden’s exact broadcast matchup.

Corrected organization markers (13):
  `0c401c27-23c7-c23c-b29c-3ba5074bbea8`, `3ebca906-7fc4-0b30-8853-7cd4aa5e58b1`
  `46b49ab0-ad94-2433-896c-a2a909dce161`, `47e88bbb-694e-9a37-9d2c-731dc11864d8`
  `74793c59-ce36-6b34-b6fd-1b8daff42e9a`, `92cb0401-1be5-8f30-853c-99bfc1102392`
  `955e350f-c94b-a434-925f-e464622c05f5`, `95769694-c787-243d-9f93-543910ac2710`
  `aeb52dbc-d9e8-783c-bdf6-6e2dfde5dd0b`, `c77450a2-fd39-4930-b8aa-e36f1b58ed01`
  `e62a30c5-d767-df3d-9be2-b0c58568f73d`, `f793135c-d198-a536-88e7-732ac35d0f02`
  `fd22e9e9-84e0-1434-bb8b-71fdb4048ed8`

### Skidskyttelandslaget — 4

Biathlon: the Pokljuka event and broadcasts were confirmed, but no Swedish race roster was
published at run time. Source: IBU calendar.

Corrected organization markers (4):
  `273e6f97-b656-e93a-a54c-0c50296229a2`, `3a06d8d0-03fd-333b-a74b-ec67fa2e8eb8`
  `4f70d3eb-fa4d-7331-8833-33e3e9774a8c`, `d6f6b5c2-ac26-6c39-9a1f-324225b91bf4`

### Tennis — 2

Brisbane: the announced field omitted Swedes, but the draw and qualifiers did not identify the
exact televised match. Source: Tennis Australia field announcement.

Corrected organization markers (2):
  `4c905279-6085-aa3a-8ac2-c112c61b7316`, `d355b91a-3305-9d37-984f-2287698ace9c`

## Public verification and card counts

All pages below returned HTTP 200 on `https://sesport.se`. Grouped activities count as
one card.

| Public date | Before | After | Change |
| --- | ---: | ---: | --- |
| 2026-12-27 | 2 | 2 | None |
| 2026-12-28 | 0 | 1 | Spengler Cup card added |
| 2026-12-29 | 1 | 1 | None |
| 2026-12-30 | 1 | 1 | None |
| 2026-12-31 | 1 | 1 | None |
| 2027-01-01 | 1 | 1 | Reused prologue activities |
| 2027-01-02 | 0 | 1 | Tour de Ski card added |
| 2027-01-03 | 0 | 0 | None |

The Spengler card shows the match, time, Sportbladet Plus, 21 participants, ages, and
clubs. All 21 athlete profile URLs returned HTTP 200. Two club checks failed: HK Kings
refused the scripted request and Partille returned HTTP 403. Search results showed both
official club pages.

The Tour de Ski card shows the three schedule rows, correct channels and times, all 19
participants with ages and clubs, source links, and provider links. All 19 athlete
profile URLs returned HTTP 200. Viaplay event and catalog links returned HTTP 200.

The Admin Dashboard showed no upcoming activity issues. The activity data has no missing
participant birthdates or profile URLs. Existing watch priorities were retained.

## Applied organization corrections

Thirty-seven unresolved broadcasts had missing or incorrect organization markers.
Their exact IDs are marked as corrected under the matching organization above. The other
31 unresolved broadcasts already had correct markers. Mechelen’s three rows were changed
from Cycling to Equestrian.

## Evidence saved with the activities

- Spengler Cup: official tournament schedule, TV.nu listing, Frölunda tournament roster,
  and direct Sportbladet Plus stream.
- Tour de Ski: official Les Rousses schedule, TV.nu broadcast schedule, Swedish Ski
  Association roster, and verified Viaplay event links where available.
- Rejected and unresolved classifications used official series, event, roster, and
  start-list sources named in their sections above.
