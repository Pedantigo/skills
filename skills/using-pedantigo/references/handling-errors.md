# Handling errors

What pedantigo returns when input is rejected, and how to pass that on safely. Source locations are paths inside the pedantigo module.

## Contents

- The error type
- What each function returns
- Where the field name comes from
- Codes
- Sending errors to clients
- Testing errors

## The error type

Rejected input comes back as `*validator.ValidationError`, which holds `Errors []FieldError`. A `FieldError` has `Field`, `Code`, `Message` and `Value` (`validator/errors.go:53-65`). Read it with `errors.As`.

- `Error()` prints only the first entry plus a count, for example `Email: must be a valid email address (and 2 more errors)` (`errors.go:68-77`). Loop over `Errors` to see all of them.
- The order of errors is not guaranteed. A field's constraints are built by ranging over a map (`validator/internal/constraints/constraints.go:225`), so two constraints on one field can report in either order.

## What each function returns

| Call | Situation | Result |
|---|---|---|
| `Unmarshal` (strict) | JSON is invalid, or the root is not an object | `nil` and a `ValidationError` with `Field: "root"` and a message starting `JSON decode error` (`validator/validator.go:670-678`) |
| `Unmarshal` (strict) | decode or validation problems | a non-nil, partly filled `*T` and a `ValidationError` with the problems found, decode and validation together (`validator.go:688-705`). A wrong-typed value stops the decode at that field: missing-key errors collected before it and the fields after it are not reported, and the struct as filled so far is still validated (`validator/internal/deserialize/interpreter.go:119-133`) |
| `Unmarshal` (non-strict fast path) | invalid JSON | `nil` and a root error (`validator.go:636-644`) |
| `Unmarshal` (non-strict fast path) | validation problems | the decoded `*T` and the validation error (`validator.go:648-650`) |
| `UnmarshalCtx` | any error | `nil` and the error (`validator.go:1215-1226`) |
| `Validate`, `ValidateCtx` | problems found | the `ValidationError` |

Check `err` before you use the value. A non-nil struct next to an error is partly filled and not safe to use.

## Where the field name comes from

The form of `Field` depends on the kind of error (`validator/validator.go`):

| Error | `Field` | `Code` |
|---|---|---|
| Missing `required` key at the root | the JSON name, for example `email` | empty (`:719-722`) |
| Missing `required` key in a nested struct | a dotted Go path | `REQUIRED` (`:723-725`) |
| A constraint on a field | the Go field path, for example `Email` or `Items[0].SKU` (`:479`) | the constraint's code |
| A value of the wrong JSON type | the JSON name of the top-level key that holds it, even when the bad value is nested; the nested path is lost, because the parent wraps the inner error again and only the outermost wrapper is read (`internal/deserialize/interpreter.go:128-132,230`, `validator.go:730-732`) | empty; the message reads like `cannot convert string to int` (`setter.go:154-157`) |
| `Validate()` method on your type | `root` (`:330-333`) | empty |
| Recursion limit reached | the path where it stopped (`:727-728`) | empty |
| `validator.Var` | `value` (`errors.go:13-15`) | `REQUIRED` for `required`; otherwise the constraint's code, or `VALIDATION_FAILED` (`simple_api.go:213,267-281`) |
| `ValidatePartial` and `ValidateExcept` | the JSON name (`validator.go:1084-1086,1166-1168`) | the constraint's code, or `VALIDATION_FAILED` when the constraint gave none (`:1075,1157`); a cross-field rule that returns a plain error gives an empty code (`:1101-1106`) |
| A context rule from `RegisterValidationCtx` | the JSON name (`:1251-1256`) | `CUSTOM_VALIDATION` (`:1253`) |
| A nil pointer given to `ValidatePartial` or `ValidateExcept` | empty (`:1035-1041`) | `NIL_POINTER` |

Because of this mix, do not build client behaviour on matching `Field` text. A missing required key can also produce a constraint error on the same field's zero value, since the decoded struct is still validated.

## Codes

Codes are upper-case strings in `validator/internal/constraints/error_codes.go`. The families:

- Presence: `REQUIRED`, `REQUIRED_IF`, `REQUIRED_UNLESS`, `REQUIRED_WITH`, `REQUIRED_WITHOUT`, and the `_ALL` and `EXCLUDED_*` forms.
- Format: `INVALID_EMAIL`, `INVALID_URL`, `INVALID_UUID`, and an `INVALID_<NAME>` code for most other format constraints. Some share a code: the ISO and postcode rules use `INVALID_COUNTRY_CODE`, `INVALID_CURRENCY_CODE` and `INVALID_POSTAL_CODE`, and `hexadecimal` uses `MUST_BE_HEXADECIMAL`.
- Size: `MIN_LENGTH`, `MAX_LENGTH`, `EXACT_LENGTH`, `MIN_VALUE`, `MAX_VALUE`, `EXCLUSIVE_MIN`, `EXCLUSIVE_MAX`.
- Text: `MUST_BE_ALPHA`, `MUST_CONTAIN`, `MUST_START_WITH`, `PATTERN_MISMATCH`, and similar.
- Collections: `NOT_UNIQUE`.
- Cross-field: `MUST_EQUAL_FIELD`, `MUST_BE_GT_FIELD`, and similar.
- Others: `OR_CONSTRAINT_FAILED`, `INVALID_TYPE`, `UNSUPPORTED_TYPE`, `CUSTOM_VALIDATION`. Failures of custom rules are reported with `CUSTOM_VALIDATION`, and the message is prefixed with the rule's name (`validator/internal/constraints/custom.go:76`). Failures of context rules from `RegisterValidationCtx` use the same code (`validator/validator.go:1253`).

A `Code` is set only when the constraint returned a coded error (`validator.go:601-615`). `oneof`, `oneofci`, `eq` and `ne` errors were read as plain errors with no code (`validator/internal/constraints/enum.go:51,86,133,163`). Handle an empty `Code` in any switch you write.

## Sending errors to clients

- `FieldError` has no `json` tags, so encoding it directly produces the keys `Field`, `Code`, `Message` and `Value`.
- `Value` holds the rejected input (`validator.go:496,601-607`), so it can contain passwords or tokens. Copy `Field`, `Code` and `Message` into your own response type and leave `Value` out.
- With `Options.ExtraFields` set to `ExtraForbid`, the extra-key check runs first. Any decode failure in it, including malformed JSON or a wrong-typed field, is reported as one entry with `Field` set to `root` and the message `unknown field in JSON`, and the call returns a non-nil struct next to the error. That struct was not validated and may be partly filled by the decoder (`validator.go:655-667`). On the non-strict path the message is `JSON decode error: unknown field in JSON` (`validator.go:625-635`).
- A `Validate() error` method can return a `*ValidationError` to add several entries. Any other error becomes one `root` entry, and the method runs even when field errors exist (`validator.go:316-337`).

## Testing errors

Assert on the sorted pairs of `Field` and `Code`, and on the count. Do not assert on message text or on the order of entries.
