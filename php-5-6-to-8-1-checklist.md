<!-- Copyright (c) 2026 Ivan Dmytrenko (https://github.com/dmitrenkoivan/til) | SPDX-License-Identifier: Apache-2.0 -->

# PHP 5.6 -> 8.1 Migration Checklist (What Can Crash)

Key breaking changes when running legacy PHP 5.6 code on PHP 8.1:

- **Removed extensions & functions (Fatal `Error`):**
  - `mysql_*` (`mysql_connect`, `mysql_query`) -> use `PDO` or `mysqli`.
  - `ereg*` / `split()` -> use `preg_match()` / `explode()`.
  - `each()` and `create_function()` -> use `foreach` and closures (`function () {}`).
  - `mcrypt_*` -> use `openssl_encrypt()` or `sodium_*`.
- **Type & `null` strictness (`TypeError` / Deprecations):**
  - `count($val)` on `null`, `string`, or `int` throws `TypeError` (check `is_array($val)` first).
  - Passing `null` to built-ins (`strlen($x)`, `trim($x)`, `htmlspecialchars($x)`) is deprecated in 8.1 -> cast `(string)$x` or guard with `isset()`.
  - `[]` / `{}`: curly-brace offset syntax (`$s{0}`) is a fatal syntax error -> use `$s[0]`.
  - Undefined array keys / variables emit `Warning` (8.0+) instead of `Notice`.
  - Implicit float-to-int key/index conversion (`$arr[1.5]`) is deprecated in 8.1.
- **OOP & Constructors:**
  - PHP 4 constructors (`class Foo { function Foo() {} }`) are no longer recognized -> use `__construct()`.
  - Calling a non-static method statically (`Foo::bar()`) throws `Error` in 8.0+.
