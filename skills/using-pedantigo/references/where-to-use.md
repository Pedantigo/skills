# Where pedantigo fits

Each entry gives the situation, the entry point, and the case where something else is the better tool. Signatures are from `validator/simple_api.go` and `validator/registry.go` in the pedantigo module.

## Contents

- HTTP request bodies
- Config and file input
- LLM and tool output
- JSON Schema and OpenAPI
- Discriminated unions
- Secrets
- Marshalling
- Partial validation
- Custom rules
- Nested and recursive types
- Single values
- Custom field types
- Options
- Where another tool fits better
- Familiar features that are not in pedantigo

## HTTP request bodies

- **Entry points.** `validator.Unmarshal[T](data []byte) (*T, error)` for a handler that reads the body itself. For Echo, `pedantigoecho.NewBinder()` makes `c.Bind(&req)` do the same (`references/echo-binder.md`).
- **Why here.** Request bodies are the main place where "was the field sent" matters, and `Unmarshal` is the function that tracks it.

## Config and file input

- **Entry points.** `Unmarshal[T]` on JSON bytes; `validator.NewModel[T](input any)` when the input is bytes, a `map[string]any`, a `T` or a `*T`.
- **Why here.** The quickstart lists "HTTP request body, file data" for `Unmarshal` and "maps, structs" for `NewModel`.
- **Detail.** `NewModel` given a struct or `*T` only runs `Validate`, so it does not check that `required` keys were present. Given a map it decodes in strict mode every time. Given bytes it follows the validator's options: with `StrictMissingFields` false and `ExtraFields` other than `ExtraAllow`, it takes a plain `encoding/json` decode and skips `required` and defaults (`validator/validator.go:621-652,965-1028`).

## LLM and tool output

- **Schemas for tool calling and structured output.** `validator.SchemaLLM[T]() *jsonschema.Schema` and `validator.SchemaJSONLLM[T]() ([]byte, error)` produce a schema from the same struct that validates the reply. Use them for tool definitions and response formats.
- **Streamed JSON.** `validator.NewStreamParser[T](opts ...Options) *StreamParser[T]`, then `Feed(chunk []byte)`, which returns `(*T, *StreamState, error)`. Feed appends each chunk to a buffer and tries a normal `encoding/json` decode of the whole buffer into `T`. Until that decode succeeds it returns `(nil, state, nil)` with `IsComplete` false. Once it succeeds it calls the validator's `Unmarshal` on the whole buffer, so the validator's options decide how strict it is (`validator/stream.go:40-69`). A value comes back only after the whole JSON has arrived.
  - A payload that is complete JSON but has a wrong-typed field fails that decode too, so it stays `IsComplete` false with the cause in `state.LastError` and no error returned.
  - The buffer is not cleared after completion. Call `Reset()` between replies.
  - `NewStreamParser` builds a new validator on each call. To reuse one, build a `validator.New[T](opts)` once and pass it to `NewStreamParserWithValidator`.
  - Pass `Options` built from `validator.DefaultOptions()`.
- **Keeping unknown keys.** Add a field `Extras map[string]any` tagged `json:"-" validate:"extra_fields"` and set `Options.ExtraFields` to `validator.ExtraAllow`. Unknown JSON keys land in the map, which is an empty map and not nil when there are none (`validator/extra_fields_test.go:15-20,136-167`). `ExtraAllow` without that field panics when the validator is built (`validator/extra_fields_test.go:103-111`).
- **Retries.** Pedantigo reports validation errors. Asking the model again is the caller's job.

## JSON Schema and OpenAPI

- **Entry points.** `Schema[T]()`, `SchemaJSON[T]()`, `SchemaOpenAPI[T]()`, `SchemaJSONOpenAPI[T]()`. The `JSON` variants return `([]byte, error)`.
- **Detail.** The schema's `required` array lists the fields tagged `required` (`validator/internal/schemagen/schemagen.go:143-145,214-226`). A field you want listed as required in a schema needs the `required` tag even when it is a non-pointer.
- **Which rules reach the schema** (`validator/internal/schemagen/schemagen.go:270-446`):

  | Tag | Schema keyword |
  |---|---|
  | `min`, `max` on a string, slice or array | `minLength`, `maxLength` |
  | `min`, `max` on a number (and on a map) | `minimum`, `maximum` |
  | `gt`, `gte`, `lt`, `lte` | `exclusiveMinimum`, `minimum`, `exclusiveMaximum`, `maximum` |
  | `positive`, `negative` | `exclusiveMinimum: 0`, `exclusiveMaximum: 0` |
  | `multiple_of` | `multipleOf` |
  | `len` | `minLength` and `maxLength` set to the same value |
  | `regexp` | `pattern` |
  | `oneof` | `enum`, with the values as strings |
  | `eq`, `ne` | `const`, `not: {const}`, with the value always written as a string |
  | `default` | `default`, typed for strings, integers, floats and booleans |
  | `title`, `description`, `examples=[...]`, `deprecated` | the same-named keywords |
  | Many format constraints, for example `email`, `uuid`, `ipv4`, `ipv6`, `hostname`; `url` becomes `format: uri` | `format` |
  | `ascii`, `alpha`, `alphanum`, `contains`, `excludes`, `startswith`, `endswith`, `lowercase`, `uppercase` | a generated `pattern` |

  Some format constraints emit nothing, among them `uri`, `http_url`, `https_url`, `uuid3`, `uuid4`, `uuid5`, `datauri`, `base32`, `hostname_port`, `timezone`, `datetime` and `hexadecimal` (`schemagen.go:308-330`). Rules with no schema form, such as `unique`, `dive` and cross-field rules, do not appear.

  For slices, the schema reads the tag without tracking `dive`, so rules written after `dive` are applied to the field's own schema as well as to the items (`validator/schema.go:15-17`). On a slice or map, the element type's schema also receives `min` and `max` (as lengths for strings and as `minimum` and `maximum` for numbers), `gt`, `gte`, `lt`, `lte`, `email`, `url`, `uuid`, `ipv4`, `ipv6`, `regexp` and `oneof` (`schemagen.go:449-516`). `minItems`, `maxItems` and `uniqueItems` are never emitted. At runtime the same un-dived `min=3` counts elements, so compare the schema with the validation rule before you rely on it.
- **One pattern per field.** `regexp` and the pattern-generating rules above all write the schema's single `pattern`. Rules are applied by ranging over a map, so when two of them sit on one field, only one pattern is kept and which one can vary (`schemagen.go:276-446`).

## Discriminated unions

- **Entry points.** `validator.NewUnion[T](opts UnionOptions) (*UnionValidator[T], error)` and `validator.VariantFor[T](discriminatorValue string) UnionVariant`.
- **Example.** From `validator/union_test.go:14-36,224-273`:

  ```go
  type Cat struct {
      Name  string `json:"name" validate:"required"`
      Lives int    `json:"lives" validate:"min=1,max=9"`
  }
  type Dog struct {
      Name  string `json:"name" validate:"required"`
      Breed string `json:"breed"`
  }
  type Pet struct{} // only the type parameter; it holds no fields

  pets, err := validator.NewUnion[Pet](validator.UnionOptions{
      DiscriminatorField: "pet_type",
      Variants: []validator.UnionVariant{
          validator.VariantFor[Cat]("cat"),
          validator.VariantFor[Dog]("dog"),
      },
  })
  result, err := pets.Unmarshal([]byte(`{"pet_type":"cat","name":"Whiskers","lives":7}`))
  // result holds a Cat value, not a pointer: switch on result.(type) with case Cat, case Dog.
  ```

  `NewUnion` returns an error for an empty discriminator field (`union_test.go:42-53`).
- **Detail.** The union validator runs a smaller pipeline than `Unmarshal`: it decodes the variant with `encoding/json` and then applies the tag rules field by field, with `required` meaning a non-zero value (`validator/union.go:81-133,175-253`). It does not apply defaults or nested-struct rules, and it does not call a variant's `Validate()` method (read in the source; no test pins it). For variants that need those, switch on the discriminator yourself and call `Unmarshal[VariantType]`.

## Secrets

- **Types.** `validator.SecretStr` and `validator.SecretBytes`. Their string form and JSON form are masked (`validator/secret.go:40-55`, `docs/advanced/secrets.md`). `min` and `max` always fail on these types, because they are structs (`validator/internal/constraints/numeric.go:63-89`, `docs/advanced/secrets.md`). Express length rules in a `Validate() error` method that reads `.Value()`.

## Marshalling

- **Entry points.** `Marshal[T](obj *T) ([]byte, error)` validates first, then encodes. `MarshalWithOptions[T](obj *T, opts MarshalOptions)` with `MarshalOptions{Context string, OmitZero bool}` and an `exclude:<context>` tag drop fields per audience. `Dict[T](obj *T) (map[string]interface{}, error)` returns a map.
- **Detail.** Build options with `validator.ForContext("response")` (it sets `OmitZero` true). A literal `MarshalOptions{Context: "response"}` leaves `OmitZero` false (`validator/marshal_options.go:24-29`). Contexts in an `exclude:` tag are separated with `|`, because commas separate constraints. `Dict` takes no context, and it validates only when the type has an extras field (`validator/validator.go:938-960`).

## Partial validation

- **Entry points.** `ValidatePartial[T](obj *T, fields ...string)` and `ValidateExcept[T](obj *T, excludeFields ...string)`. The names are JSON field names.
- **Detail.** Only top-level field constraints and cross-field rules run. Nested structs, `dive`, `omitempty`, `skip_unless` and `Validatable` are not applied, and a name that matches no field is ignored without an error (`validator/validator.go:1033-1197`; `validator_partial_test.go:75`). This suits PATCH requests that touch flat fields.

## Custom rules

- **Entry points.** `validator.RegisterValidation(name string, fn ValidationFunc) error`, where `fn` is `func(value any, param string) error`; `RegisterValidationCtx` for a context-aware rule used through `ValidateCtx` and `UnmarshalCtx`; `RegisterAlias(alias, expandsTo string) error`; and the `Validatable` interface (`Validate() error`) on a struct for rules across fields.
- **Order.** A validator resolves custom tags once, when it is built (`validator/internal/constraints/constraints.go:297-303`). Register a rule before you build any validator that uses it with `validator.New` or `validator.Register`. Registering afterwards clears the Simple API cache, so Simple API calls rebuild with the new rule, but a validator you built yourself keeps the old view (`validator/registry.go:391-396`). Package-level `var x = validator.New[T]()` runs before any `init()` in the same package, so do registration in a package those declarations import, or construct validators inside `init()` or `main()` after registering.
- **Example.** From `validator/registry_test.go:14-33`:

  ```go
  err := validator.RegisterValidation("custom_min5", func(value any, param string) error {
      s, ok := value.(string)
      if !ok {
          return errors.New("expected string")
      }
      if len(s) < 5 {
          return errors.New("must be at least 5 characters")
      }
      return nil
  })
  // then: Code string `json:"code" validate:"custom_min5"`
  ```

  The function receives the raw field value, including zero values and pointers, so handle those yourself. An empty name or a nil function returns an error (`registry_test.go:35-50`).
- **Where `Validatable` runs.** After the field rules, on the root and on nested struct types, even when field rules already failed (`validator/validator.go:316-337`). Elements of slices and maps need `dive` for their `Validate()` to run. It is not called by `ValidatePartial`, `ValidateExcept`, `Var` or the union validator. A `Validate()` that calls back into pedantigo on the same value is guarded against infinite recursion.
- **Context rules.** `RegisterValidationCtx` rules run only through `ValidateCtx` and `UnmarshalCtx`, and only after the regular rules passed (`validator/validator.go:1203-1226`); a plain `Validate` or `Unmarshal` skips them. `UnmarshalCtx` returns `nil` for the value on any error.
- **Names.** `RegisterValidation` refuses a list of built-in names (`validator/registry.go:400-431`). A built-in name that is not on that list can still be registered. For names with a case in the build switch (for example `alphaspace`), the built-in rule runs and the custom one is never reached (`validator/internal/constraints/constraints.go:235-301`). For cross-field names such as `required_with`, the tag is passed both to the builder for ordinary rules, where an unknown name falls through to custom rules, and to the cross-field builder, so a custom rule and the built-in rule can both run (`validator/validator.go:174,190-191`, `validator/internal/constraints/crossfield.go:179`; no test covers it). Choose a name that is not a built-in constraint.

## Nested and recursive types

- **Detail.** Self-referential types are cut off at `Options.MaxRecursionDepth`, default 3. Distinct nested types are not limited (`validator/options.go:15-19,41-45`).

## Single values

- **Entry point.** `validator.Var(value any, tag string) error` validates one value against a tag string, for example `validator.Var("test@example.com", "email")` (`validator/var_test.go:14-51`).
- **Detail.** Here `required` means a non-empty string, a non-nil pointer, or a non-empty slice or map: `""`, `nil`, a nil pointer and an empty slice or map fail, while `0` and `false` pass (`validator/var_test.go:53-79`; `validator/simple_api.go:350-362`). A nil pointer given to another rule such as `email` passes (`var_test.go:39-40`).

## Custom field types

- A field type that implements `json.Unmarshaler` is decoded through its own `UnmarshalJSON` in strict mode (`validator/internal/deserialize/interpreter.go:208-221`).
- A type that implements `validator.WalkerDecoder` can decode a field whose JSON shape varies, and pedantigo still enforces `required` inside it (`validator/walker_decoder.go`; test `walker_decoder_test.go:43-64`). The same decode path applies defaults, but no test covers that.

## Options

`validator.Options` has four fields (`validator/options.go:21-46`):

| Field | Meaning | In `DefaultOptions()` |
|---|---|---|
| `StrictMissingFields` | Enforce `required` and `default=` during decode | `true` |
| `ExtraFields` | `ExtraIgnore` ignores unknown JSON keys, `ExtraForbid` rejects them, `ExtraAllow` captures them in the `extra_fields` map | `ExtraIgnore` |
| `TagName` | Struct tag name for this validator; empty means the global name, which is `validate` | empty |
| `MaxRecursionDepth` | How often one self-referential type may re-enter along one path | 3 |

- `validator.SetTagName(name)` sets the global tag name. It panics if any validator already exists, so call it at the start of `main()` or in `init()` before any pedantigo call (`validator/config.go:22-50`). `Options.TagName` overrides it for one validator.
- With `ExtraForbid`, an unknown key is rejected by a pre-check that runs a standard decoder with unknown fields disallowed. Any failure of that pre-check, including a wrong-typed value, comes back as one root error saying `unknown field in JSON` (`validator/validator.go:654-667`).

## Where another tool fits better

- **Request binding outside JSON bodies.** On Echo, GET, DELETE and HEAD requests use Echo's own binder for path and query parameters, and pedantigo does not run (`plugins/web/pedantigoecho/v2/binder.go:40-44`).
- **Non-JSON formats.** Pedantigo decodes JSON. Decode other formats yourself, then pass the result to `NewModel` as a `map[string]any`.
- **Top-level arrays.** `Unmarshal` decodes the root as a JSON object. Put the array inside a struct field (`validator/validator.go:670-678`).
- **Byte slices from base64.** The strict decoder reads a slice field from a JSON array, so a `[]byte` field filled from a base64 string is rejected (`validator/internal/deserialize/interpreter.go:257-261`). No test covers it. `SecretBytes` is the type that expects base64.
- **Type conversion.** JSON numbers decode through `float64` and are converted into the field's numeric type, so a fractional number stored into an integer field is truncated and large integers can lose precision. Strings are not converted to numbers. Check ranges with constraints, and carry large identifiers as strings (`validator/validator.go:670-671`; `validator/internal/deserialize/setter.go:146-190`).

## Familiar features that are not in pedantigo

Use the alternative in the right-hand column.

| Familiar from | Not present | Use instead |
|---|---|---|
| go-playground/validator | `Struct()`, `StructCtx`, `VarWithValue` | `Validate`, `ValidateCtx`, `Var` |
| go-playground/validator | A `FieldLevel` parameter in custom rules | `RegisterValidation` with `func(value any, param string) error`; `Validatable` for whole structs |
| go-playground/validator | A `ValidationErrors` type with `Tag()` and `Namespace()` | `*validator.ValidationError` with `Errors []FieldError{Field, Code, Message, Value}` |
| go-playground/validator | Translations and i18n | none |
| go-playground/validator | Tags such as `omitnil`, `isdefault`, `unix_addr`, `bic`, `ean`, `cve` | a custom validator |
| Pydantic | Parsing or validating unfinished JSON | `StreamParser` waits for complete JSON |
| Pydantic | Field aliases | the `json` tag name |
| Pydantic | Coercing `"123"` to `123` | decode to the right type first |
| Pydantic | A top-level array or scalar as the decode target | a struct with a field for the array |
| Pydantic | A union as a field of another struct | decode the variant yourself on the discriminator |
| Pydantic | Per-field custom error messages | map `FieldError.Code` to your own text |
| Both | Loading from environment variables or YAML | decode elsewhere, then `NewModel(map)` |
| Both | A request-body size limit | cap the reader before decoding |
| Both | JSON repair | none |

Each name was searched for in the module's non-test source and not found as a feature. `docs/migration/api-parity.md` lists several of the same gaps.
