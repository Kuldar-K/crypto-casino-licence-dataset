# crypto-casino-licence-dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25626775.svg)](https://doi.org/10.5281/zenodo.25626775) [![DOI](https://img.shields.io/badge/Figshare-10.6084%2Fm9.figshare.35496133-blue.svg)](https://doi.org/10.6084/m9.figshare.35496133)

Neutral licence and market-access fields for 33 crypto and iGaming operators, compiled from the CryptoGambling.best review snapshot and from official regulator registers. MIT licensed.

**Last checked:** 2026-12-26
**Rows:** 33 (11 from the 2026-12-10 snapshot, 22 added from official registers on 2026-12-26)
**Rows with a `source_url`:** 29

## Files

- `data/licences.csv` and `data/licences.json` — one row per operator, same fields.
- Original generator for the snapshot rows: `ops/cgb-licence-dataset.py` in the CryptoGambling.best repository.

## Fields

`slug`, `name`, `licence_type`, `licence_number`, `entity`, `jurisdiction`, `source_url`, `date_checked`, `restricted_geo`, `geo_verified`, `kyc_status`.

For the 11 snapshot rows, fields come from the published `license` / `operator` strings in `data/rankings.json`: `licence_number` only when an explicit number is present (OGL/..., ALSI-..., License No. ...), `entity` from the stated corporate name, `restricted_geo` only when `geo_verified` is true.

For the 22 rows added on 2026-12-26, `licence_type`, `licence_number`, `entity` and `jurisdiction` were read from the regulator's public register; `source_url` points at that register or at the regulator's per-licence check page; `date_checked` is `2026-12-26`. `restricted_geo` is left blank, `geo_verified` is `false` and `kyc_status` is `unknown` for those rows because geo-restriction and KYC terms were not re-assessed in this pass.

## Sources

| Jurisdiction | Source | Rows |
| --- | --- | ---: |
| Anjouan | [Anjouan Gaming public licence register](https://anjouangaming.com/license-register/) | 19 |
| Curaçao | [CGA licence check OGL/2024/165/0185](https://www.cga.cw/register/verify/OGL/2024/165/0185) — one page per licence number; register index: [cga.cw](https://www.cga.cw/en/133i348441001) | 11 |
| Tobique | [Tobique Gaming Commission licence holders](https://thetgc.ca/license-holders/) | 1 |
| Kahnawake | [Kahnawà:ke Gaming Commission permit holders](https://gamingcommission.ca/interactive-gaming/permit-holders/) | 2 |

Notes on what each register does and does not show:

- **Anjouan** — the public register lists licence holder, licence number, status, type, issue/expiry date and the domains covered by each licence, so the operator brand and the register entry match directly.
- **Curaçao** — the CGA registry is a PDF list of licensee companies; the per-licence check page (`cga.cw/register/verify/<licence number>`) confirms the licence holder and status, and shows the approved domains for the licence when the page is opened from the operator's own site. Legacy Curaçao eGaming (pre-2024) master licences are not individually searchable there, which is why the rows for those operators have no `source_url`.
- **Tobique** — the Commission publishes licensee company names, expiry dates and licence type, but no brand names and no licence numbers; the link is the jurisdiction's register.
- **Kahnawake** — the Commission lists permit holders with the URLs they certified; it does not publish permit numbers.

Rows left with an empty `source_url` (4): the operator's licence type has no searchable public register entry that could be matched to the brand.

## Operators

Snapshot rows (CryptoGambling.best, 2026-12-10; `source_url` added 2026-12-26):

- [Betmode](https://cryptogambling.best/review/betmode/) — Anjouan, ALSI-202411002-FI1
- [Bets.io](https://cryptogambling.best/review/bets-io/) — Anjouan, ALSI-202410047-FI2
- [BiggerZ](https://cryptogambling.best/review/biggerz/) — Anjouan, ALSI-202504023-FI1
- [Bitstarz](https://cryptogambling.best/review/bitstarz/) — Curacao Gaming License, OGL/2024/165/0185
- [Crypto-Games](https://cryptogambling.best/review/crypto-games/) — Curacao eGaming
- [CryptoCasino](https://cryptogambling.best/review/cryptocasino/) — Tobique Gaming Commission, 0000111
- [Flush.com](https://cryptogambling.best/review/flush/) — Anjouan
- [JackBit](https://cryptogambling.best/review/jackbit/) — Curacao eGaming
- [PlayBC.fun](https://cryptogambling.best/review/playbc-fun/) — Curacao eGaming
- [QZINO](https://cryptogambling.best/review/qzino/) — Anjouan, ALSI-202503015-FI1
- [Winbolt](https://cryptogambling.best/review/winbolt/) — Curaçao Gaming Authority, OGL/2024/165/0185

Rows added 2026-12-26 from official registers:

| Operator | Jurisdiction | Licence number | Entity | Source |
| --- | --- | --- | --- | --- |
| BC.Game | Anjouan | ALSI-202410011-FI1 | Twocent Technology Limited | [register](https://anjouangaming.com/license-register/) |
| Roobet | Anjouan | ALSI-202507005-FI1 | Ultima Spins Ltd | [register](https://anjouangaming.com/license-register/) |
| Rollbit | Anjouan | ALSI-042308006-FII | Acacia Tech Ltd | [register](https://anjouangaming.com/license-register/) |
| Duelbits | Anjouan | ALSI-112310013-FI5 | Elevated Entertainment Ltd | [register](https://anjouangaming.com/license-register/) |
| Vave | Anjouan | ALSI-202505032-FI2 | Neomatrix Ltd | [register](https://anjouangaming.com/license-register/) |
| CoinPoker | Anjouan | ALSI-202412004-FI1 | PRECISE INTERACTIVE INC | [register](https://anjouangaming.com/license-register/) |
| CSGOPositive | Anjouan | ALSI-202502008-FI1 | Positive Gaming Ltd | [register](https://anjouangaming.com/license-register/) |
| Sportaza | Anjouan | ALSI-202606064-FI2 | Rocketship Ventures SRL | [register](https://anjouangaming.com/license-register/) |
| Wild.io | Anjouan | ALSI-202504044-FI2 | Stack Gaming Ltd | [register](https://anjouangaming.com/license-register/) |
| 1xBit | Anjouan | ALSI-202409027-FI2 | OCEAVENTURE LIMITED | [register](https://anjouangaming.com/license-register/) |
| Sportsbet.io | Anjouan | ALSI-202509076-FI2 | EZ Spins Ltd | [register](https://anjouangaming.com/license-register/) |
| Bitcasino.io | Anjouan | ALSI-202509076-FI2 | EZ Spins Ltd | [register](https://anjouangaming.com/license-register/) |
| Degen | Anjouan | ALSI-202509061-FI2 | Degen Legend Limitada | [register](https://anjouangaming.com/license-register/) |
| FairSpin | Anjouan | ALSI-202508047-FI2 | Sorta Group Limitada | [register](https://anjouangaming.com/license-register/) |
| 22Bet | Kahnawake | — | Starsten Limited | [permit holders](https://gamingcommission.ca/interactive-gaming/permit-holders/) |
| Casino Days | Kahnawake | — | Indigo Nova Ltd. | [permit holders](https://gamingcommission.ca/interactive-gaming/permit-holders/) |
| Stake | Curaçao | OGL/2024/1451/0918 | Medium Rare N.V. | [licence check](https://www.cga.cw/register/verify/OGL/2024/1451/0918) |
| Shuffle | Curaçao | OGL/2024/1337/0628 | Natural Nine B.V. | [licence check](https://www.cga.cw/register/verify/OGL/2024/1337/0628) |
| Cloudbet | Curaçao | OGL/2024/328/0599 | Halcyon Super Holdings B.V. | [licence check](https://www.cga.cw/register/verify/OGL/2024/328/0599) |
| Metaspins | Curaçao | OGL/2024/1063/0437 | Metaspins N.V. | [licence check](https://www.cga.cw/register/verify/OGL/2024/1063/0437) |
| BetFury | Curaçao | OGL/2024/1494/0942 | Universe B Games B.V. | [licence check](https://www.cga.cw/register/verify/OGL/2024/1494/0942) |
| Thunderpick | Curaçao | OGL/2024/677/0722 | Paloma Media B.V. | [licence check](https://www.cga.cw/register/verify/OGL/2024/677/0722) |

Curaçao status on 2026-12-26, as shown by the check pages: `Granted` for Shuffle and Metaspins; `Assessment in progress` for Stake, Cloudbet, BetFury and Thunderpick. Each check page lists the approved domain for the licence (`stake.com`, `shuffle.com`, `cloudbet.com`, `metaspins.com`, `betfury.com`, `thunderpick.com`) and states that a site not listed is not covered by the licence. The dataset records the licence number and holder only; it carries no status column, so re-open the `source_url` for the current state.

## Verification method

See [How we rate](https://cryptogambling.best/how-we-rate/) for the five-pillar methodology and review sources. Register rows were checked against the regulator's own pages on 2026-12-26; the register entry, not this file, is authoritative. This dataset is a machine-readable record of published licence fields, not legal advice.

## Citation

Archived on Zenodo: concept DOI (all versions) https://doi.org/10.5281/zenodo.25626775 — this release v1.0.0: https://doi.org/10.5281/zenodo.25626776
Archived on Figshare: https://doi.org/10.6084/m9.figshare.35496133
Archived source snapshot on Software Heritage: `swh:1:snp:1456f61a1650922a26120be47f8d8f708520f5e0`
