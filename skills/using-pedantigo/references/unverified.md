# Behaviours that rest on reading the source alone

The other files were checked against the pedantigo source, and most statements are also backed by a test the file names. Nothing was executed against a built program. The items below are weaker: the code suggests the behaviour, and no test settles it. When your task depends on one of them, add a test row and let the result decide.

## Tag and struct handling

- **`json:",omitempty"` with no key name.** The decode plan takes the key from the text before the first comma, which is empty here, so the field is never found in the input map (`validator/internal/deserialize/plan_builder.go:62-73`). No test covers it. Name the key: `json:"x,omitempty"`.
- **Embedded (anonymous) structs on the strict decode path.** No handling for anonymous fields exists in non-test code, so an embedded field is looked up under its type name and not flattened. The fast path through `encoding/json` does promote their fields.
- **`validate:"-"` on a nested struct.** Nothing special-cases `-`, and nested recursion looks unconditional (`validator/validator.go:195-207`).

## Constraints

- **Cross-field comparison of `time.Time`.** The comparison function has no branch for struct kinds and returns 0 for them (`validator/internal/constraints/crossfield.go:393-402`). By that code, `gtfield`, `ltfield` and `nefield` always fail on time values, and `eqfield`, `gtefield` and `ltefield` always pass. The one test that touches time values asserts through an interface that `Validator[T]` does not satisfy, so it cannot confirm either outcome (`validator/internal/constraints/crossfield_edge_cases_test.go:665-701`). Compare times in a `Validate() error` method.
- **`email` on a pointer field.** The code returns an error for any non-string value (`validator/internal/constraints/string.go:60-64`), but no test covers a pointer field.
- **`regexp` with a comma.** The tag splitter cuts the value at the comma. What the truncated pattern then matches has not been run.
- **`min` and `max` counting bytes on strings.** The code takes `len` of the string, which is the byte count (`validator/internal/constraints/numeric.go:72,86`), and no test pins it. Pedantigo's own page `docs/constraints/string.md` says these rules count characters (runes), so the code and the docs disagree. For text with non-ASCII characters, add a test row (a two-character string made of multi-byte characters against `max=2`) and let the result decide.

## Echo plugin

- **Content-Type.** The binder never reads it. No test covers a non-JSON body.
- **Concurrent requests.** Not exercised.

## Schema and streaming

- **Schema generation for a self-referential type.** `Schema`, `SchemaJSON`, `SchemaLLM` and `SchemaJSONLLM` inline nested types and set `DoNotReference`. The vendored reflector may recurse without a cycle guard in that mode. Not tried; `SchemaOpenAPI` uses `$ref`.
- **Schema output for collections.** Read in `validator/internal/schemagen/schemagen.go:545-581`: `min` and `max` on a slice or array become `minLength` and `maxLength`, and no `minItems`, `maxItems` or `uniqueItems` is emitted. No test pins it. Compare the generated schema with the runtime rule before relying on it for a provider's strict mode.
- **`[]byte` fields filled from base64 JSON strings on the strict path.** The slice decoder reads a JSON array (`interpreter.go:257-261`). No test covers a byte slice.

## Marshalling

- **`MarshalWithOptions` with `SecretStr` or `time.Time` fields.** The exclusion walker handles struct-kind fields on its own; whether these render as expected has not been run.
