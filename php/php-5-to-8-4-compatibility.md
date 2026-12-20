# Writing Zero-Dependency PHP Compatible from 5.0 to 8.4

- **Arrays & Null Checks:** Use `array(...)` instead of `[...]` (PHP 5.4+), and `isset($x) ? $x : $default` instead of `??` (PHP 7.0+).
- **JSON vs. XML on PHP 5.0–5.1:** `json_decode()` was added in PHP 5.2.0. Guard with `function_exists('json_decode')` and fall back to `xml_parser_create()` for PHP 5.0–5.1.
- **Telegram Bot Token URLs:** Never pass the full `123456:ABC...` token through `rawurlencode()` without restoring `:` (`str_replace('%3A', ':', rawurlencode($token))`), because Telegram's `/bot<token>/sendMessage` rejects `%3A` with `404`.
- **Safe `require_once`:** Guard CLI/Web auto-execution with `realpath($argv[0]) === realpath(__FILE__)` (after `isset($argv[0])`) so the same file works as both a CLI script and a library.
