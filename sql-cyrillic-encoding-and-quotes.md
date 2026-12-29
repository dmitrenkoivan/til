<!-- Copyright (c) 2026 Ivan Dmytrenko (https://github.com/dmitrenkoivan/til) | SPDX-License-Identifier: Apache-2.0 -->

# Safely Using Cyrillic (`Windows-1251`, `UTF-8`, etc.) in SQL

1. **Always set the DB connection charset to `utf8mb4`:**
   - MySQL/MariaDB DSN: `mysql:host=localhost;dbname=app;charset=utf8mb4` (or `SET NAMES utf8mb4;`).
2. **Normalize legacy encodings (`Windows-1251` / `CP1251`, `KOI8-U`) to `UTF-8` before SQL:**
   - **PHP:**
     ```php
     function to_utf8($text, $fromEncoding = 'Windows-1251') {
         if (function_exists('mb_convert_encoding')) {
             return mb_check_encoding($text, 'UTF-8') ? $text : mb_convert_encoding($text, 'UTF-8', $fromEncoding);
         }
         return iconv($fromEncoding, 'UTF-8//IGNORE', $text);
     }
     ```
   - **Python:**
     ```python
     def to_utf8(raw: bytes, from_encoding: str = "cp1251") -> str:
         try:
             return raw.decode("utf-8")
         except UnicodeDecodeError:
             return raw.decode(from_encoding, errors="replace")
     ```
3. **Prefer prepared statements over manual SQL quoting:**
   - **PHP (`PDO`):** `$stmt = $pdo->prepare('INSERT INTO banks (name) VALUES (:name)'); $stmt->execute(array(':name' => to_utf8($name)));`
   - **Python:** `cur.execute("INSERT INTO banks (name) VALUES (%s)", (name,))`
4. **If generating raw `.sql` files (manual quoting):**
   - Escape single quotes `'` -> `''` (and `\` -> `\\` in MySQL):
     ```php
     function sql_quote_utf8($text, $fromEncoding = 'Windows-1251') {
         $utf8 = to_utf8((string)$text, $fromEncoding);
         return "'" . str_replace(array('\\', "'"), array('\\\\', "''"), $utf8) . "'";
     }
     ```
