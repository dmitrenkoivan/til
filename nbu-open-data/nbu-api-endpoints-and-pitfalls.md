# NBU API Endpoints, Rate Corridors & Historical HTML Quirks

- **Official FX Rates:** `https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?json` (supports `?valcode=USD` and `?date=YYYYMMDD`; returns `r030`, `cc`, `txt`, `rate`, `exchangedate`).
- **Key Policy Rate Corridor (`statdirectory/key?json`):** Returns 3 distinct indicators per date:
  - `KEY_PolicyRate` — Main NBU key policy rate
  - `KEY_RateOvernightLoans` — Corridor ceiling (overnight loans)
  - `KEY_RateOvernightCD` — Corridor floor (overnight deposit certificates)
- **UONIA Overnight Index:** `https://bank.gov.ua/NBU_uonia?id_api=UONIA_UnsecLoansDepo&json` (supports `&start=YYYYMMDD&end=YYYYMMDD`).
- **Banks & Branches (MFO / EDRPOU):** `https://bank.gov.ua/NBU_BankInfo/get_data_branch?json` — positions `4..9` (`iban[4:10]`) of a 29-char `UA` IBAN are the 6-digit MFO.
- **Historical HTML pages (`?date=YYYY-MM-DD&period=daily`):** On older snapshots (2005, 2010, 2016), `<td class="value-name">` on `bank.gov.ua/en/markets/exchangerates` can be empty, so parsers should key off `letter_code` and `digital_code` rather than skipping blank names.
