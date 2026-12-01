# Choosing constraints

Every row names the intent first, then the tag that expresses it. Source locations are paths inside the pedantigo module (`validator/...`).

## Contents

- Missing, empty, zero and null
- Intent to tag
- What each constraint does on empty input
- Tag syntax limits
- Defaults and normalisation

## Missing, empty, zero and null

Behaviour of `validator.Unmarshal` (strict mode, the default):

| JSON input for a field | `required` | `default=` | Resulting value |
|---|---|---|---|
| key absent | fails (reports the key as required) unless a default exists | applied, and counts as present | zero value or the default |
| key present, value `""` / `0` / `false` | satisfied | not applied | stored as sent |
| key present, value `null` | satisfied | not applied | pointer stays nil; non-pointer scalar becomes zero |

A `null` for a non-pointer struct field is a decode error (`interpreter.go:184-190`; no test covers it).

Read in source: `validator/internal/deserialize/interpreter.go:70-115`. `required` is skipped when constraints are built (`validator/internal/constraints/constraints.go:236-239`), so `Validate` on a struct never checks it. A test pins the `null` case for a `*string` with `required` (`validator/validator_test.go:589-604`).

`validator.Var(value, "required")` is a different check: it is a non-empty / non-nil test on a single value (`validator/simple_api.go`, `Var`).

## Intent to tag

| You mean | Write | Why |
|---|---|---|
| The client must send the key | `required` | Presence is checked while decoding |
| The text must not be empty | `min=1` (add `required` if the key must also be sent) | `min` on a string checks its length, and `""` fails it |
| The number must not be zero | `ne=0`; use `gt=0` or `positive` when negatives are wrong too | `required` accepts a sent `0` |
| Optional, but validated when sent | a pointer field (`*string`), or `omitempty,<rules>` | Most constraints skip a nil pointer (see the `email` exception below). `validate:"omitempty,..."` skips rules for a zero value |
| Each element of a slice or map must satisfy a rule | collection rules first, then `dive`, then the element rules | Without `dive`, element rules and nested-struct checks inside the collection do not run |
| A value from a fixed list | `oneof=a b c` | Values are separated by spaces |
| A default when the key is missing | `default=value` | Applied only when the key is absent, never over a sent zero |
| A default computed in code | `defaultUsingMethod=Method` | The method signature is checked when the validator is built |
| A rule between two fields | cross-field constraints, for example `eqfield=Other`, `required_if=Field value` | Field names here are Go field names |
| A rule nothing built-in expresses | `validator.RegisterValidation`, or a `Validate() error` method on the type | Register before the first `New` of any type that uses the tag |

Read in source: `validator/validator.go:486-514` (omitempty), `validator/validator.go:519-543` (dive), `validator/internal/deserialize/interpreter.go:74-104` (defaults).

## What each constraint does on empty input

- Format constraints skip an empty string: for example `email`, `url`, `uuid` and `regexp` (`validator/internal/constraints/string.go:66,87,182,204`). Add `min=1` or `required` when empty must be rejected.
- `min`, `max`, `len`, `oneof`, `eq`, `ne` and `contains` run on an empty string (`validator/internal/constraints/numeric.go:117-176`, `enum.go:21-52,74-89,151-166`, `string.go:229-230,417-419`). For an optional field write `omitempty,min=3`.
- `min` and `max` on a string compare byte length in the code (`numeric.go:72,86,128,159`), while pedantigo's page `docs/constraints/string.md` says they count characters. No test settles it, so see `unverified.md` before you rely on either for non-ASCII text. `len` on a string compares rune count and accepts strings only (`string.go:223-233`).
- On a slice or map, `min` and `max` compare the number of elements.
- `gt`, `gte`, `lt`, `lte`, `positive`, `negative` and `multiple_of` are for numbers (`numeric.go:185-188`).
- Most constraints skip a nil pointer (`validator/internal/constraints/constraints.go:190-204`). `email` is read differently: it asserts a plain `string` and returns an error for any other type (`string.go:60-64`). Put `email` on a `string` field and use `omitempty,email` for an optional address. No test covers `email` on a pointer field.
- Cross-field and conditional rules (`required_if`, `required_with`, `eqfield`, ...) treat a zero value as absent and still run when the field has `omitempty` (`validator/validator.go:486-514`).

## Tag syntax limits

- A tag is split on commas. A value that contains a comma is cut there, unless the text after the `=` starts with `[`, `{` or `"` and begins with valid JSON (`validator/internal/tags/parser.go:20-61`). A `regexp=` value that uses `{3,20}` therefore breaks, even when the pattern starts with `[`. Use exact counts such as `{3}`, or register a custom validator for the pattern.
- Unknown or malformed tag names are ignored when the validator is built (`validator/internal/constraints/constraints.go:297-303`), so a misspelt constraint does nothing. A test with an invalid value is the only way to see that a rule is active.
- Some mistakes panic when the validator is built: an invalid `regexp`, `dive` on a non-collection, a cross-field name that does not exist, `ExtraAllow` without an `extra_fields` field. The Simple API builds a validator lazily on first use, so these panics can first appear inside a request handler. Building each type once with `validator.New[T]()` at startup, or in a test, surfaces them early.

## Defaults and normalisation

- `default=` and `defaultUsingMethod=` work only with `StrictMissingFields` true. `New` panics if a type uses them while it is false (`validator/internal/deserialize/plan_builder.go:181-195`).
- `strip_whitespace`, `to_lower` and `to_upper` change values during a strict-mode `Unmarshal`, for top-level fields only. They do nothing on the non-strict fast path (taken when `StrictMissingFields` is false and `ExtraFields` is not `ExtraAllow`; `validator/validator.go:621`), and inside `Validate` they only check (`validator/internal/deserialize/interpreter.go:36-67`; `validator/internal/constraints/constraints.go:459-461`).
