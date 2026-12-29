---
name: blood-heck
description: Case conversion in Blood — heck.to_snake_case, to_lower_camel_case, to_upper_camel_case/to_pascal_case, to_kebab_case, shouty variants, to_title_case, to_train_case and heck.words word splitting, with Rust heck boundary rules, caps []. Use when a Blood program converts identifiers, field names or labels between naming conventions.
---

# blood-heck

Package `heck` (repo `Zul-Qarnain/blood-heck`), pinned to Blood
0.0.26. Pure Blood, `caps: []`. Port of Rust heck 0.5.0
semantics and test vectors.

## Install

```sh
blood pkg add github:Zul-Qarnain/blood-heck@v0.1.1 --name heck
blood pkg lock
```

No caps or grants lines needed.

## API

All functions take `str` and return `str`; `words` returns
`Vec<str>` with original casing preserved.

```blood
heck.to_upper_camel_case("XMLHttpRequest")  // "XmlHttpRequest"
heck.to_pascal_case("snake_case")           // "SnakeCase" (alias)
heck.to_lower_camel_case("user_name")       // "userName"
heck.to_snake_case("XMLHttpRequest")        // "xml_http_request"
heck.to_snek_case("CamelCase")              // "camel_case" (alias)
heck.to_shouty_snake_case("fieldName11")    // "FIELD_NAME11"
heck.to_shouty_snek_case("CamelCase")       // "CAMEL_CASE" (alias)
heck.to_kebab_case("XMLHttpRequest")        // "xml-http-request"
heck.to_shouty_kebab_case("CamelCase")      // "CAMEL-CASE"
heck.to_title_case("snake_case")            // "Snake Case"
heck.to_train_case("snake_case")            // "Snake-Case"
heck.words("XMLHttpRequest")                // ["XML", "Http", "Request"]
heck.convert("XMLHttpRequest", .Snake)      // runtime-chosen Case enum
```

## Rules an agent must not get wrong

- Boundaries: non-alphanumeric characters are separators and are
  dropped (adjacent ones fold, leading/trailing vanish);
  uppercase followed by lowercase starts a word before itself
  (`XML|Http`); digits/uncased letters never start a boundary
  (`abc123|DEF456`, but `ABC123def456` is one word,
  `99BOTTLES` → snake `99bottles`).
- Conversion is lossy and not round-trippable: acronyms are
  normalized (`XMLHttpRequest` → snake `xml_http_request` →
  upper camel `XmlHttpRequest`).
- Full Unicode case mappings apply: ß → SS in shouty cases,
  İ → i̇ in snake, word-final Σ → ς. Bangla words stay intact
  (`বাংলা ভাষা` → snake `বাংলা_ভাষা`).
- Codepoints, not grapheme clusters. Empty or separator-only
  input converts to `""`; `words` returns an empty `Vec`.
- `std.text.lower`/`upper` are whole-string simple mappings,
  not a substitute for this package's boundary conversion.
- Example/test data must be clearly fake. Docs and examples in
  English.
