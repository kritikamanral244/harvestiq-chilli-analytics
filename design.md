# Design Document: Dry Chilli Trading Analytics

**Client:** Sri Lakshmi Chilli Traders, Guntur
**Project:** HarvestIQ Release 1.0
**Status:** Draft for client approval. The build will not go past the first slice until written approval.

## 1. Data flow

1. **Input:** 12 monthly ledger CSVs (Dec 2025 to Nov 2026, 4,350 rows) and Agmarknet public data.
2. **Checks and cleaning:** files are read without editing them. All corrections are rules in code.
3. **Output:** clean tables, then measures, then dashboard, findings report and data quality note.

Tables are stored as Parquet and built with documented SQL in DuckDB.

## 2. Tables

| Table | One row is | Built from |
|---|---|---|
| purchases | one purchase line | ledger rows of type purchase |
| sales | one sale line | ledger rows of type sale |
| cold_storage_lots | one lot | stored purchases and matched sales |
| parties | one farmer or buyer (code and village only) | PARTY_CODE, VILLAGE |
| varieties | one standard variety | mapping below |
| calendar | one date | Dec 2025 onwards |
| market_prices | one date, market and variety | Agmarknet |

Ledger columns: TXN_NO, TXN_DATE, TYPE, PARTY_CODE, PARTY_NAME, MOBILE, VILLAGE, VARIETY, GRADE, QTY, UNIT, RATE, AMOUNT, MARKET, PAY_DATE, REMARKS, COLD_STORAGE, STALK. All 12 files have the same columns.

PARTY_NAME and MOBILE are not carried into any clean table.

## 3. Row accounting

Every row gets one status: **loaded**, **corrected** (with the rule used) or **set aside** (with a reason). For each month:

rows in file = loaded + corrected + set aside

Exact duplicates and test rows are set aside and listed.

## 4. Cleaning rules

**Variety**

| In the files | Standard |
|---|---|
| Teja, TEJA, Teja (S17), S17 | Teja |
| 334, S4, Sannam, Sannam 334 | 334 |
| 341, 341 Byadgi, Byadgi type, Kaddi | 341 |

**Units** (converted to quintal): Qtl = 1; Kg = 0.01; Bag = 0.4 (40 kg).

**Rate:** under 1,000 is per kg and is multiplied by 100. Otherwise it is per quintal.

**Dates:** the several formats are converted to one (YYYY-MM-DD).

**Type, stalk, storage:** spellings are mapped to standard values. An unknown value stops the run.

## 5. Checks (run every time)

- Required columns are present.
- Dates are valid and fall within Dec 2025 to Nov 2026.
- Quantity and rate are positive and in a sensible range.
- Type, variety, grade and unit are known values.
- TXN_NO repeats are reported.
- AMOUNT is compared with quantity x rate after conversion; differences are reported.
- PAY_DATE is not before TXN_DATE; exceptions are reported.
- Public prices: minimum <= modal <= maximum.

A failed check stops the run with a clear message. Known row problems are handled by the rules above and counted.

## 6. Measures (each defined once)

| Measure | Definition |
|---|---|
| Price paid vs market | rate paid minus Guntur price for the same variety, grade and day |
| Gross margin | sale price minus average buying price (weighted by quantity) of the same variety that month |
| Payment and receipt days | PAY_DATE minus TXN_DATE, for purchases and sales |
| Volume | quintals by variety, week and village |
| Lot result | sale value - buying value - rent - weight loss - interest |
| Holding vs selling at once | (sale value - rent - weight loss - interest) minus value at yard price on purchase day |
| Unsold lots | valued at the latest yard price, less holding costs |

**Holding costs:** rent Rs 180 per bag per season (up to 9 months), weight loss 1% a month, interest 12% a year on buying value.

**Sale matching:** to the written lot. If only a storage name is given, to the oldest stock of the same storage and variety. Otherwise to the oldest stock of the same variety.

**Stemless:** compared with the market price plus 8%.
**341:** compared with the Guntur "Byadgi" price where published, otherwise "Other".

**Tallu:** compared with the Guntur minimum price.

## 7. Public market data

- Daily minimum, maximum, modal price and arrivals for dry chillies at Guntur APMC, from 1 Dec 2025.
- Main source: CEDA Agri Market Data (Ashoka University). Agmarknet portal for recent gaps and checks.
- Downloads are kept unchanged, with the download date in the file name.
- Variety name mappings, sources and missing days are recorded. Gaps are not filled silently.
- If there is no price on a transaction day, the previous trading day is used and counted.
- Public prices are already per quintal.

## 8. Targets

- Dashboard opens in under 5 seconds on an ordinary laptop and works on a phone.
- One command rebuilds everything.
- Two runs on a clean machine give the same tables.
- Every month's row counts reconcile.
- No farmer name or phone number outside the raw files.

**Tools:** Python 3.11+, DuckDB, Parquet, pandas or Polars, pandera, Streamlit, Docker, GitHub Actions.

## 9. Risks

| Risk | Handling |
|---|---|
| Grade and rent assumptions may be wrong | Keep them as settings that are easy to change |
| Missing market days | Report them and count substitutions |
| Public variety names do not match the ledger | Record every mapping |
| Lots without a lot code may be matched wrongly | Mark such matches in the lots table |
| Personal data leak | Raw files stay out of GitHub; no names in logs or screenshots |

## 10. Decision log

**Confirmed by client**

- A storage name without a lot code is matched by storage name and variety to the oldest stock.
- 341 is compared with Guntur "Byadgi" where published, else "Other".
- Tallu is compared with the minimum price.
- There is no daily purchase register format; the stock sheet and ledgers are used.

**Assumptions (pending client confirmation)**

| Item | Assumption |
|---|---|
| Grades Best, A, Super, Fancy | compared with maximum price |
| Grades Medium, Avg, B | compared with modal price |
| Grades Tallu, Seconds, C, Discoloured | compared with minimum price |
| Rent after 9 months | another Rs 180 per bag for each new season started |
| Weight loss cost | 1% of buying value per month held |
| Months held | days held divided by 30 |
| Month with sales but no purchases | use the latest earlier month's average buying price |
