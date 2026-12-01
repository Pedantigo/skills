# Reviewing a codebase

Use this when asked to review a Go codebase, or when planning a change that touches input handling. The aim is to answer two questions for every place data enters the program: is it validated, and does the validation mean what its author thought?

## Contents

- Step 1: find the boundaries
- Step 2: classify each boundary
- Step 3: read each pedantigo struct
- Search patterns
- Reporting

## Step 1: find the boundaries

A boundary is any place where bytes from outside become Go values. Search for:

- HTTP handlers: `c.Bind(`, `json.NewDecoder(r.Body)`, `io.ReadAll(` on a request body.
- Config and file loading: `json.Unmarshal(` on file bytes, `os.ReadFile`.
- Message consumers: queue, pub/sub or webhook handlers that parse a payload.
- LLM and tool results: code that parses model output or tool-call arguments.
- Any `encoding/json` decode into a struct from outside the process.

## Step 2: classify each boundary

| Class | Meaning | Next step |
|---|---|---|
| A | Parsed with pedantigo (`validator.Unmarshal`, `NewModel`, the Echo binder) | Step 3 |
| B | Parsed with `json.Unmarshal` and then checked with `validator.Validate` | Step 3, and ask where presence is checked |
| C | Validated by another library (for example go-playground/validator) | Report it as a candidate, and say which tags would carry over |
| D | Parsed with no validation | Report it, ranked by what the data can reach |

## Step 3: read each pedantigo struct

For every struct at an A or B boundary ask:

1. **Which function parses it?** Presence (`required`, `default=`) is known only while decoding: `Unmarshal`, `NewModel` with bytes or a map, `UnmarshalInto`. `Validate(&x)` skips `required`.
2. **What does each `required` mean to its author?** If they meant "not empty" or "not zero", the tag needs a value rule next to it (`min=1`, `gt=0`).
3. **How are optional fields written?** A pointer field, or `omitempty,<rules>`. A string with `min=3` and no `omitempty` rejects an absent key's empty string.
4. **Do collections use `dive`?** Element rules and nested-struct checks inside a slice or map need it.
5. **How were the options built?** From `validator.DefaultOptions()`, or as a bare `Options{...}` literal?
6. **Do the tags name real constraints?** A misspelt name is ignored silently, so each rule should have a test row that fails on a bad value.
7. **Are custom rules registered before the first `New`?** Look for `RegisterValidation` after a validator exists, or next to package-level `validator.New[...]` declarations.
8. **Does optional nested data use a pointer?** A nested struct that is not a pointer has its constraints run on its zero value when the key is absent.
9. **Are error messages returned to clients?** `FieldError` carries `Value`, which echoes the rejected input, so map errors to a response type before sending them. See `references/handling-errors.md`.
10. **On Echo, does every request type have a `Register` call?** And are leftover `e.Validator` / `c.Validate` calls still applying a second library?

## Search patterns

| Pattern | What it shows |
|---|---|
| `go-playground/validator` in `go.mod` or imports | Another validation library in use |
| `binding:"` struct tags | Rules under another tag name; pedantigo reads `validate` unless `Options.TagName` says otherwise |
| `pedantigo:"` struct tags | v1-era tags; v2 reads `validate` |
| `SmrutAI/pedantigo/v2` | The module path of v2.1.4 and earlier |
| `json.Unmarshal(` followed within a few lines by `.Validate(` or `validator.Validate(` | A class B boundary |
| `validator.Options{` | Options built as a literal; check for `StrictMissingFields: true` |
| `required` on `string`, `int` or `bool` fields next to no value rule | Possible "non-empty" intent |
| `[]` or `map[` fields whose elements are structs or have rules, with no `dive` | Element rules that do not run |
| `RegisterValidation(` | Check ordering against the first `New` |
| `validator.New[` at package level | Construction order relative to `init()` |
| `e.Validator` or `c.Validate(` together with `pedantigoecho.NewBinder()` | A second library on the same tags |

## Reporting

Group findings by boundary. For each give `file:line`, what the code does today, and the smallest change. Keep every claim about pedantigo's behaviour tied to a rule in `references/choosing-constraints.md`, or write a test row for it first. Edit only when asked.
