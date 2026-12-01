# Built-in constraints

The names below are the tag names pedantigo builds, found in `validator/internal/constraints/constraints.go` (name constants at lines 17-158, dispatch at 235-301) and the files named per family. Combine them in one tag with commas: `validate:"required,min=3,email"`. For what each does on empty input, see `choosing-constraints.md`.

## Contents

- Core
- String
- Numeric
- Collections
- Format
- Network
- Finance and identity
- Geo, colour, encoding, hash
- Dates, time, ISO codes
- Files
- Cross-field and conditional
- Tag-level keywords

## Core

| Tag | Parameter | Meaning |
|---|---|---|
| `required` | none | Key present in the JSON; checked at decode time only |
| `omitempty` | none | Skip the field's other rules when it is the zero value; cross-field rules still run |
| `min`, `max` | number | String: byte length by the code (pedantigo's docs say characters; see `unverified.md`). Slice, array, map: element count. Number: value |
| `len` | integer | String only: rune count |
| `eq`, `ne` | value | Equal or not equal to a value |
| `eq_ignore_case`, `ne_ignore_case` | value | The same, ignoring case |
| `oneof`, `oneofci` | values separated by spaces | Value is in the list (`oneofci` ignores case); strings, integers, floats, booleans |
| `regexp` | pattern | Pattern compiled when the validator is built. Commas inside the pattern split the tag |
| `a\|b\|c` | none | An OR group: passes when any listed rule passes |

A comma inside a tag value splits the tag unless the value is complete valid JSON that starts with `[`, `{` or `"`; see `choosing-constraints.md`.

## String

`alpha`, `alphanum` (ASCII letters and digits), `alphaspace`, `alphanumspace`, `alphaunicode`, `alphanumunicode`, `ascii`, `printascii`, `multibyte`, `numeric` (signed decimal string), `number` (digits only), `hexadecimal`, `lowercase`, `uppercase`, `contains`, `excludes`, `startswith`, `endswith`, `startsnotwith`, `endsnotwith`, `containsany`, `excludesall`, `containsrune`, `excludesrune`, `urn_rfc2141`.

Transforms applied while decoding in strict mode, on top-level fields: `strip_whitespace`, `to_lower`, `to_upper`.

## Numeric

`gt`, `gte`, `lt`, `lte`, `positive`, `negative`, `multiple_of`, `max_digits`, `decimal_places`, `disallow_inf_nan`. `gt`, `gte`, `lt`, `lte`, `positive`, `negative`, `multiple_of` and `max_digits` act on numbers and return an error for other kinds. `decimal_places` passes integers, and `disallow_inf_nan` passes anything that is not a float. Source: `validator/internal/constraints/numeric.go`.

## Collections

| Tag | Meaning |
|---|---|
| `dive` | Apply the rules after it to each element, and recurse into struct elements |
| `keys`, `endkeys` | Apply the rules between them to map keys, after `dive` |
| `unique` | Elements are unique; `unique=Field` compares a field of struct elements |

Order in a tag: collection rules, `dive`, then element rules. Put `unique` before `dive`: placed after it, it runs on each scalar element and passes (`validator/internal/constraints/unique.go:30-41`). Building the validator panics for `dive`, `keys` or `unique` on the wrong kind of field (`validator/validator.go:249-265`), and for `keys` without `dive`, `endkeys` without `keys`, and `keys` without a closing `endkeys` (`validator/internal/tags/parser.go:195-206,269-271`).

## Format

`email`, `url`, `uri`, `http_url`, `https_url`, `uuid`, `uuid3`, `uuid4`, `uuid5`, `semver`, `ulid`, `e164`, `html` (the value must contain tags), `cron` (five fields, range-checked; a weekday name such as `SUN` is accepted in any field, month names are rejected, and step values are not range-checked), `json`, `jwt`, `datauri`.

## Network

`ip`, `ipv4`, `ipv6`, `cidr`, `cidrv4`, `cidrv6`, `mac`, `tcp_addr`, `udp_addr`, `tcp4_addr`, and:

- `hostname` and `hostname_rfc1123`: a single label with no dots (`hostname` must also start with a letter).
- `fqdn`: at least one dot, and not a bare IP address.
- `hostname_port`: `host:port`, with the port from 1 to 65535; an IP address is accepted as the host.
- `port`: integer fields only, 0 to 65535.

Source: `validator/internal/constraints/network.go:277-279,311-313,341-350,371-396`.

## Finance and identity

`credit_card` (13 to 19 digits, not all zeros, Luhn check), `luhn_checksum`, `btc_addr`, `btc_addr_bech32`, `eth_addr`, `isbn`, `isbn10`, `isbn13`, `issn`, `ssn`, `ein`.

## Geo, colour, encoding, hash

- Geo: `latitude`, `longitude` (numeric fields).
- Colour: `hexcolor`, `rgb`, `rgba`, `hsl`, `hsla`; the alias `iscolor` accepts any of them.
- Encoding: `base64`, `base64url`, `base64rawurl`, `base32`.
- Hash: `md4`, `md5`, `sha256`, `sha384`, `sha512`, `mongodb`.

## Dates, time, ISO codes

- `datetime=<Go layout>` parses the value with that layout; with no layout the rule does nothing. `timezone` loads the zone name.
- ISO: `iso3166_1_alpha2`, `iso3166_alpha2_eu`, `iso3166_1_alpha3`, `iso3166_alpha3_eu`, `iso3166_1_alpha_numeric` (integer field), `iso3166_2`, `iso4217`, `iso4217_numeric` (integer field), `bcp47_language_tag`, `postcode=<country code>` and its alias `postcode_iso3166_alpha2=<country code>`, which take the same value (`validator/internal/constraints/iso.go:301-302`). Lookups are case-sensitive.

## Files

`file`, `dir` and `image` touch the file system with the value as a path, so use them only on trusted input. `filepath` and `dirpath` only clean the path and always pass.

## Cross-field and conditional

Field names are Go field names, dotted for nested structs. A name that does not exist panics when the validator is built (`validator/internal/constraints/fieldpath.go:52-63`).

- Comparison: `eqfield`, `nefield`, `gtfield`, `gtefield`, `ltfield`, `ltefield` (the `cs` variants behave the same).
- Conditional on one field and a value, written with a space: `required_if=Field value`, `required_unless=Field value`, `excluded_if=Field value`, `excluded_unless=Field value`, `skip_unless=Field value`.
- Conditional on presence of one field: `required_with`, `required_without`, `excluded_with`, `excluded_without`.
- Conditional on several fields, written with spaces: `required_with_all=A B C`, `required_without_all`, `excluded_with_all`, `excluded_without_all`.

"Present" means a non-zero value. These rules run even when the field has `omitempty`.

## Tag-level keywords

| Keyword | Where it acts |
|---|---|
| `default=value`, `defaultUsingMethod=Method` | Decode time, for a missing key, in strict mode |
| `extra_fields` | Marks the `map[string]any` field that collects unknown keys under `ExtraAllow` |
| `exclude:ctx\|ctx`, `include:ctx`, `omitzero` | `MarshalWithOptions` only |
| `title`, `description`, `examples`, `deprecated` | Schema output only |

## Names that do nothing as tags

`RegisterValidation` refuses `const`, `regex`, `pattern`, `creditcard`, `multipleOf`, `date`, `time` and `enum` as names (`validator/registry.go:403-424`), and the build switch has no case for them, so using them in a tag does nothing. The real names are `credit_card` and `multiple_of`.
