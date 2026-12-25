# crypto-casino-licence-dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25626775.svg)](https://doi.org/10.5281/zenodo.25626775)

Verified licence and market-access fields for the crypto casinos tracked by [CryptoGambling.best](https://cryptogambling.best/how-we-rate/). MIT licensed.

**Last checked:** 2026-12-10

## Files

- `data/licences.csv` and `data/licences.json` — one row per operator, same fields.
- Generator: `ops/cgb-licence-dataset.py` in the CryptoGambling.best repository.

## Fields

`slug`, `name`, `licence_type`, `licence_number`, `entity`, `jurisdiction`, `source_url`, `date_checked`, `restricted_geo`, `geo_verified`, `kyc_status`.

Only fields present in or directly parsed from the published `license` / `operator` strings in `data/rankings.json` are populated. `licence_number` is extracted only when an explicit number is present (OGL/..., ALSI-..., License No. ...). `entity` comes from the explicit operator field or a stated corporate name; unknown fields stay blank. `restricted_geo` is emitted only when `geo_verified` is true; otherwise it is left blank. `source_url` and `date_checked` remain blank unless explicitly recorded in the source row.

## Operators

- [Betmode](https://cryptogambling.best/review/betmode/) — Anjouan, ALSI-202411002-FI1
- [Bets.io](https://cryptogambling.best/review/bets-io/) — Anjouan, ALSI-202410047-FI2
- [BiggerZ](https://cryptogambling.best/review/biggerz/) — Anjouan, ALSI-202504023-FI1
- [Bitstarz](https://cryptogambling.best/review/bitstarz/) — Curacao Gaming License, OGL/2024/165/0185
- [Crypto-Games](https://cryptogambling.best/review/crypto-games/) — Curacao eGaming
- [CryptoCasino](https://cryptogambling.best/review/cryptocasino/) — Tobique Gaming Commission, 0000111
- [Flush.com](https://cryptogambling.best/review/flush/) — Anjouan
- [JackBit](https://cryptogambling.best/review/jackbit/) — Curacao eGaming
- [PlayBC.fun](https://cryptogambling.best/review/playbc-fun/) — Curacao eGaming
- [QZINO](https://cryptogambling.best/review/qzino/) — Anjouan
- [Winbolt](https://cryptogambling.best/review/winbolt/) — Curaçao Gaming Authority, OGL/2024/165/0185

## Verification method

See [How we rate](https://cryptogambling.best/how-we-rate/) for the five-pillar methodology and review sources. This dataset is a machine-readable mirror of verified ranking fields, not legal advice.

## Citation

Archived on Zenodo: concept DOI (all versions) https://doi.org/10.5281/zenodo.25626775 — this release v1.0.0: https://doi.org/10.5281/zenodo.25626776
Archived source snapshot on Software Heritage: `swh:1:snp:1456f61a1650922a26120be47f8d8f708520f5e0`
