# Data

The repository contains no Bloomberg data. This page explains where each input came from and the exact format the code expects, so that anyone with the same access can rebuild the files. The notebooks keep their saved outputs, so the results can be read without the data.

The only data file included is `cross_asset/cot_managed_money_commodities.csv`, which we downloaded directly from the CFTC's public API.

| File the code expects | How we obtained it | Public? |
|---|---|---|
| `managed_money.csv` | CFTC public API (WTI, heating oil, RBOB, natural gas); ICE Futures Europe report pulled through Bloomberg (Brent, gasoil) | yes: CFTC and ICE publish both reports for free |
| `futures_generic_prices.csv` | Bloomberg Terminal, through the Bloomberg API | no |
| `contract_meta.csv` | Bloomberg Terminal, through the Bloomberg API | no |
| `sg_cta_indices.csv` | Société Générale's public index feed | free to download |
| `cross_asset/futures_generic_prices.csv.gz` | Bloomberg Terminal, through the Bloomberg API | no |
| `cross_asset/futures_contract_chain.csv` | Bloomberg Terminal, through the Bloomberg API | no |
| `cross_asset/futures_markets.csv` | table we compiled from exchange contract specifications and Bloomberg tickers | described below |
| `cross_asset/cot_managed_money_commodities.csv` | CFTC public API (**included**) | yes |

The Bloomberg files were downloaded from a Bloomberg Terminal with Bloomberg's Python API (`blpapi`, service `//blp/refdata`). We used `HistoricalDataRequest` for daily prices and `ReferenceDataRequest` for contract details.

## Energy markets (`data/`)

The six markets are ICE Brent, CME WTI, ICE low-sulphur gasoil, CME NY Harbor ULSD (heating oil), CME RBOB gasoline and CME Henry Hub natural gas. Their keys in every file are `BRENT`, `WTI`, `GASOIL`, `HEATOIL`, `RBOB` and `NATGAS`.

### `managed_money.csv`: weekly Managed Money positions

**How we got it.** The Commitments of Traders (COT) reports give each week's positions as of the Tuesday close. They are released the following Friday.

- **WTI, heating oil, RBOB and natural gas:** CFTC disaggregated report, downloaded from the CFTC Public Reporting API (`publicreporting.cftc.gov`). We used dataset `72hh-3qpy` (futures only) and `kh3c-gbw2` (futures and options combined), with contract market codes `067651` (WTI), `022651` (NY Harbor ULSD), `111659` (RBOB) and `023651` (natural gas).
- **Brent and gasoil:** ICE Futures Europe COT report, pulled through Bloomberg. ICE publishes the same figures in yearly files at `https://www.ice.com/publicdocs/futures/COTHist{year}.csv` (rows "ICE Brent Crude" and "ICE Gasoil" of ICE Futures Europe). The CFTC also posts its reports as yearly files at `https://www.cftc.gov/files/dea/history/`.
- We later downloaded both public sources again. Every Managed Money figure they contain matches this file (10,408 market-weeks). The one gap is ICE's futures-and-options series for Brent and gasoil: the public files start it in March 2013 instead of January 2011. The paper uses futures only.

Coverage runs from January 2009 for the CFTC markets and from January 2011 for the ICE markets (when ICE's history starts) to the report of 25 August 2026.

**Format:** one row per market, week and basis.

| Column | Meaning |
|---|---|
| `market` | market key |
| `basis` | `futures_only` (used in the paper) or `combined` |
| `source` | `CFTC` or `ICE` |
| `report_date` | as-of date: the Tuesday close, or Monday when Tuesday is a US holiday |
| `report_week_tuesday` | Tuesday of the report week, the key used to align markets |
| `mm_long`, `mm_short`, `mm_net`, `mm_spread` | Managed Money positions in contracts; `mm_net = mm_long - mm_short` |
| `traders_long`, `traders_short`, `traders_spread` | number of Managed Money traders |
| `open_interest`, `contract_market_name` | as in the report |

### `futures_generic_prices.csv`: daily futures curves

**How we got it.** Bloomberg `HistoricalDataRequest`, daily from 1 January 2009 to 1 September 2026, fields `PX_SETTLE`, `PX_LAST`, `PX_VOLUME` and `OPEN_INT`, for these generic tickers:

| Market | Tickers |
|---|---|
| Brent | `CO1 Comdty` to `CO36 Comdty` |
| WTI | `CL1 Comdty` to `CL36 Comdty` |
| Gasoil | `QS1 Comdty` to `QS24 Comdty` |
| Heating oil | `HO1 Comdty` to `HO24 Comdty` |
| RBOB | `XB1 Comdty` to `XB24 Comdty` |
| Natural gas | `NG1 Comdty` to `NG36 Comdty` |

A generic ticker such as `CL1` is the nearest unexpired contract on each day. Bloomberg moves it to the next contract on the day after the front contract's last trade date.

**Format:** `security` (ticker), `date`, `PX_SETTLE`, `PX_LAST`, `PX_VOLUME`, `OPEN_INT`, `market` (key), `nearby` (1 for `CL1`, 2 for `CL2`, ...). The code uses `PX_SETTLE`.

### `contract_meta.csv`: contract expiry schedule

**How we got it.** Bloomberg `ReferenceDataRequest` on every individual contract (for example `CLX09 Comdty`) expiring between December 2008 and September 2029, with fields `SECURITY_DES`, `CRNCY`, `FUT_CONT_SIZE`, `FUT_TICK_SIZE`, `LAST_TRADEABLE_DT`, `FUT_NOTICE_FIRST`, `FUT_DLV_DT_FIRST`, `FUT_MONTH_YR` and `FUT_FIRST_TRADE_DT`. The same expiry dates are in the exchanges' contract calendars.

**Format:** one row per contract with those fields plus `security`, `market`, `maturity_year`, `maturity_month` and an `error` column (empty). The code needs `market` and `LAST_TRADEABLE_DT`. These map each generic price to the contract it refers to, so returns are measured on the contract held and never across a roll.

### `sg_cta_indices.csv`: SG CTA indices

**How we got it.** Société Générale publishes daily index levels as the feed behind its public SG Trend Indicator page. The file `4.nav.csv` under `https://wholesale.banking.societegenerale.com/fileadmin/indices_feeds/ti_screen/` holds the SG Trend Indicator, SG CTA Index, SG Trend Index and S&P 500 total-return index from 1 January 2000. The methodology is on SG's [Prime Services indices page](https://wholesale.banking.societegenerale.com/en/prime-services-indices/).

**Format:** `trade_date`, the four levels (`SG Trend Indicator`, `SG CTA Index`, `SG Trend Index`, `S&P 500 TR`), rebased to 100 on 1 January 2000, and their daily returns (`sg_trend_indicator_ret`, `sg_cta_index_ret`, `sg_trend_index_ret`, `sp500_ret`). Our copy ends on 31 August 2026.

## Other markets (`data/cross_asset/`)

These files are used by the replication of Kestner (2020), which rebuilds the SG Trend Index from 16 futures. They are also used by the notebooks that compare Managed Money with the trend positions this replication implies in 18 commodities.

### `futures_generic_prices.csv.gz`: daily curves for other futures

**How we got it.** Bloomberg `HistoricalDataRequest` on 5 October 2026, daily from 1 January 1988 (or the market's listing), same fields and columns as the energy file. Commodities go three years out (`CL1`–`CL36`), financial futures about a year. The notebooks use these markets:

| Use | Markets (Bloomberg root and yellow key) |
|---|---|
| Kestner's 16 markets | equity indices `ES`, `VG`, `NK`, `Z` (`Index`); bonds `TY`, `RX`, `G`, `JB` (`Comdty`); currencies `EC`, `BP`, `JY`, `AD` (`Curncy`); commodities `CL`, `GC`, `HG`, `S` (`Comdty`) |
| Commodity trend positions | `CL`, `NG`, `GC`, `SI`, `PL`, `PA`, `HG`, `C`, `W`, `S`, `KC`, `CC`, `SB`, `CT` (`Comdty`), plus the four energy markets of `data/` other than WTI and natural gas |

### `futures_contract_chain.csv`: every contract and its last trade date

**How we got it.** Bloomberg `ReferenceDataRequest` with the fields `FUT_CHAIN` and `FUT_CHAIN_LAST_TRADE_DATES` (expired contracts included).

**Format:** `market`, `security`, `delivery_year`, `delivery_month`, `last_trade_date`, and `in_generic_cycle` (whether the generic series steps through that contract). On a roll day, the return is measured on the contract held: `G1(t) / G2(t-1) - 1`, never `G1(t) / G1(t-1) - 1`.

### `futures_markets.csv`: one row per market

A table we compiled. Columns: `market`, `name`, `sector` (`Equities`, `Rates`, `Currencies`, `Commodities`), `exchange`, `bbg_exchange_code`, `bbg_root`, `yellow_key`, `generic_cycle` (delivery months the generic steps through, e.g. `HMUZ`), `currency`, `point_value` (value of one price point in the contract currency), `generics_with_data`, `first_date`, `last_date`, `cash_index`, `papers` (`kestner`, `baz` or `kestner+baz`) and `note`. The code selects Kestner's markets with `papers` and uses `sector` and `point_value`.

### `cot_managed_money_commodities.csv` (included)

**How we got it.** CFTC Public Reporting API, dataset `72hh-3qpy` (disaggregated, futures only), downloaded on 20 October 2026. It covers January 2009 to October 2026 for 12 commodities: corn (`C`), wheat (`W`), soybeans (`S`), coffee (`KC`), cocoa (`CC`), sugar (`SB`), cotton (`CT`), gold (`GC`), silver (`SI`), platinum (`PL`), palladium (`PA`) and copper (`HG`). The columns match `managed_money.csv`, plus `cftc_contract_market_code`.
