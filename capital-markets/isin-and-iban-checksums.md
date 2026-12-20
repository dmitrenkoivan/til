# ISIN & IBAN Checksums: Homoglyphs and JS Precision Pitfalls

- **Reject non-ASCII homoglyphs:** Always enforce `isascii()` (or explicit `[A-Z]` ASCII ranges) before validating ISIN (`ISO 6166`) or IBAN (`ISO 13616`). Cyrillic lookalikes such as `А` or `І` pass naive `.isalpha()` checks in Python.
- **Avoid 64-bit float overflow in JavaScript IBAN Mod 97-10:** A 34-character IBAN converted to digits exceeds `Number.MAX_SAFE_INTEGER` (15–16 digits). Use Horner's digit-by-digit method instead:
  ```js
  for (let d of digitStream) m = (m * 10 + +d) % 97;
  ```
- **Country-specific IBAN lengths:** General ISO 13616 allows 15–34 characters, but each country has an exact fixed length (e.g., `NO` = 15, `NL` = 18, `DE` = 22, `UA` = 29).
