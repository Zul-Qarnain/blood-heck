# blood-heck

[![CI](https://github.com/Zul-Qarnain/blood-heck/actions/workflows/ci.yml/badge.svg)](https://github.com/Zul-Qarnain/blood-heck/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-red.svg)](https://github.com/anomalyco/blood)
[![Tests](https://img.shields.io/badge/tests-17%20offline-brightgreen.svg)](#develop)
[![BloodPkg](https://bloodpkg.org/badge/zul-qarnain/blood-heck.svg)](https://bloodpkg.org/pkg/zul-qarnain/blood-heck/)

**Case conversion for [Blood](https://github.com/anomalyco/blood)** —
UpperCamelCase, lowerCamelCase, snake_case, kebab-case,
SHOUTY_SNAKE_CASE, SHOUTY-KEBAB-CASE, Title Case and Train-Case,
ported from the Rust [`heck`](https://crates.io/crates/heck) crate
(0.5.0) with the same word-boundary rules and test vectors.

Pure Blood, `caps: []` — no filesystem, network, clock or
randomness. Unicode-aware: classification and full case mappings
match Rust `char` on Unicode 18.0.0, including expansions like
ß → SS and the Greek final sigma.

> **Pre-alpha warning:** Blood itself is early pre-alpha with no
> backward compatibility before 1.0. This package is pinned to
> Blood **0.0.26**.

## Install

```sh
blood pkg add github:Zul-Qarnain/blood-heck@v0.1.1 --name heck
blood pkg lock
```

Or from the [blood.supply registry](https://blood.supply/registry/#/zul-qarnain/heck):

```sh
blood pkg add zul-qarnain/heck
blood pkg lock
```

No caps or grants lines are needed: this package asks for nothing.

## Quick start

```blood
let snake = heck.to_snake_case("XMLHttpRequest")       // "xml_http_request"
let camel = heck.to_lower_camel_case("user_name")      // "userName"
let pascal = heck.to_upper_camel_case("order-total")   // "OrderTotal"
let shouty = heck.to_shouty_snake_case("fieldName11")  // "FIELD_NAME11"
let parts = heck.words("mixed_up_ snake-case")         // ["mixed", "up", "snake", "case"]
```

Run the full example (all data fake):

```sh
blood run heck.examples.convert_identifiers.main
```

## Word boundaries

Exactly as heck defines them:

- Any non-alphanumeric character is a boundary and is dropped.
  Adjacent boundaries fold into one; leading/trailing boundaries
  are dropped, so `"hello__world"` in snake case is
  `"hello_world"`, not the same string back.
- An uppercase character followed by lowercase letters starts a
  new word just before itself: `"XMLHttpRequest"` splits
  `XML|Http|Request`, `"HelloWorld"` splits `Hello|World`.
- Digits and uncased letters never start a boundary by
  themselves: `"abc123DEF456"` splits `abc123|DEF456`, while
  `"ABC123def456"` stays one word and `"99BOTTLES"` is
  `"99bottles"` in snake case.

## API

All functions take a `str` and return a `str` (or `Vec<str>` for
`words`). Rust's traits become plain functions; the `As*Case`
display wrappers have no Blood equivalent.

| Function | Example |
|----------|---------|
| `heck.to_upper_camel_case(s)` | `"XMLHttpRequest"` → `"XmlHttpRequest"` |
| `heck.to_pascal_case(s)` | alias of upper camel, like Rust `ToPascalCase` |
| `heck.to_lower_camel_case(s)` | `"XMLHttpRequest"` → `"xmlHttpRequest"` |
| `heck.to_snake_case(s)` | `"XMLHttpRequest"` → `"xml_http_request"` |
| `heck.to_snek_case(s)` | alias of snake, like Rust `ToSnekCase` |
| `heck.to_shouty_snake_case(s)` | `"XMLHttpRequest"` → `"XML_HTTP_REQUEST"` |
| `heck.to_shouty_snek_case(s)` | alias of shouty snake |
| `heck.to_kebab_case(s)` | `"XMLHttpRequest"` → `"xml-http-request"` |
| `heck.to_shouty_kebab_case(s)` | `"XMLHttpRequest"` → `"XML-HTTP-REQUEST"` |
| `heck.to_title_case(s)` | `"XMLHttpRequest"` → `"Xml Http Request"` |
| `heck.to_train_case(s)` | `"XMLHttpRequest"` → `"Xml-Http-Request"` |
| `heck.words(s)` | `"XMLHttpRequest"` → `["XML", "Http", "Request"]` |
| `heck.convert(s, case)` | runtime-chosen case: `convert(s, .Snake)`, `.UpperCamel`, `.LowerCamel`, `.ShoutySnake`, `.Kebab`, `.ShoutyKebab`, `.Title`, `.Train` |

Edge cases match Rust heck exactly, including the odd ones:
`to_snake_case("XΣXΣ baﬄe")` is `"xσxς_baﬄe"` (word-final sigma),
`to_shouty_snake_case("straße")` is `"STRASSE"`, and Bangla words
stay intact: `to_snake_case("বাংলা ভাষা")` is `"বাংলা_ভাষা"`.

## Honest limits

- **Codepoints, not grapheme clusters.** Combining marks that are
  not alphanumeric act as separators, same as Rust heck.
- **Classification tables are generated from Rust `char`**
  (Unicode 18.0.0) by `tools/generate_tables.py`, which needs
  `rustc` to regenerate. Single-character case mappings use
  Blood's `std.text.lower_char`/`upper_char`; multi-character
  full mappings (ß → SS, İ → i̇, ligatures, Greek expansions)
  come from the generated table because Blood's std mappings are
  simple 1:1.
- **No `As*Case` wrappers** and no streaming/display API; every
  conversion allocates the result string, like Rust's `To*Case`.
- Blood's own `std.text.lower`/`upper` exist for whole-string
  casing, and `cli` has an internal kebab helper for flag names,
  but neither does heck's word-boundary conversion — that is
  what this package adds.

## Attribution

Behaviour and test vectors are ported from the Rust
[heck](https://github.com/withoutboats/heck) crate, version
0.5.0, licensed MIT OR Apache-2.0 (Copyright (c) 2015 The Rust
Project Developers). This is an independent Blood implementation
written from the crate's documented semantics; see
[LICENSE](LICENSE) and [NOTICE](NOTICE).

Part of the **Rust to Blood** series: porting well-known Rust
crates to Blood, one by one, only where nobody else has made
them yet.

## Develop

```sh
blood check
blood lint
blood test
blood run heck.examples.convert_identifiers.main
```

17 offline tests: the Rust crate's 112 vectors plus Bangla,
alias, boundary, `Case` dispatch and edge cases.

## Contributing

Issues and pull requests are welcome — see
[CONTRIBUTING.md](CONTRIBUTING.md). A star is appreciated if
this package helped you, but it is never required.

## License

MIT — see [LICENSE](LICENSE).
