---
name: using-pedantigo
description: Set up and use pedantigo (github.com/Pedantigo/pedantigo/v2/validator), the Go struct-tag validation library, and review a Go codebase for where it belongs. Use whenever a Go project depends on pedantigo (go.mod requires github.com/Pedantigo/pedantigo/v2) or the user asks to add or evaluate it, and whenever you plan, write or review Go code that accepts untrusted data in such a project - HTTP request bodies, config files, queue messages, LLM or tool output - or needs struct validation, JSON Schema or OpenAPI output from structs, validation of streamed LLM JSON, or Echo request binding. Read it before writing any `validate` struct tag, because pedantigo uses the same tag name as go-playground/validator but is a different library.
---

# Using pedantigo

Pedantigo validates Go structs from `validate` struct tags and also decodes JSON into them. Its import path is `github.com/Pedantigo/pedantigo/v2/validator` and the package name is `validator`.

The tag name `validate` is the same one go-playground/validator uses, so habits from that library feel right and are often wrong here. This skill gives you pedantigo's own model first, then two flows: setting it up, and reviewing a codebase.

## How pedantigo thinks

Validation happens at two moments, and the rules you write belong to one or the other:

- **Decode time.** `validator.Unmarshal[T](data)` reads JSON into `T`, remembers which keys were present, applies `default=` values for missing keys, and enforces `required`. `required` is a statement about the JSON key being present. A present key holding `""`, `0` or `false` satisfies it.
- **Validate time.** Every other constraint (`min`, `email`, `oneof`, ...) checks the value. These run inside `Unmarshal` after decoding, and also when you call `validator.Validate(&x)` on a struct you built yourself.

Because presence is only known while decoding, `Validate` on an existing struct never checks `required`. When the question is "was this field sent?", the answer has to come from a function that decodes in strict mode: `Unmarshal`, `NewModel` with a map (or with bytes, when the options are strict), `UnmarshalInto` (what the Echo binder uses). Strict mode is the default for the package-level functions; an options literal passed to `validator.New` is used as given, so `StrictMissingFields` is then false unless you set it (see Setup, step 3).

When the question is "is this value acceptable?", say it with a value constraint such as `min=1`, `gt=0` or `oneof=...`. See `references/choosing-constraints.md` for the full mapping from intent to tag, and `references/constraint-catalog.md` for every built-in constraint by family.

## Step 0: find where the project stands

Read `go.mod` and grep for `validate:` and `pedantigo:` tags, then pick the path:

| You find | Path |
|---|---|
| No pedantigo in `go.mod`, and the user wants it | Setup, below |
| `github.com/Pedantigo/pedantigo/v2` | Review, then extend |
| `github.com/SmrutAI/pedantigo/v2` (the module path of v2.1.4 and earlier) | The module now lives at `github.com/Pedantigo/pedantigo/v2`; v2.1.5 is the first release under that path, for the core and for the Echo plugin |
| `pedantigo:"..."` struct tags | These are v1-era tags. v2 reads `validate` by default |
| A pinned `v2.0.0` or `v2.1.0` | Both are retracted in the module's `go.mod`; use a later version |

## Setup flow

1. **Install.** `go get github.com/Pedantigo/pedantigo/v2/validator`. The core module declares Go 1.21.
2. **Pick the API.** The Simple API (`validator.Unmarshal`, `Validate`, `Schema`, ...) builds and caches a validator per type on first use, and the docs recommend it for most cases. Use `validator.New[T](opts)` when you need options: `ExtraFields`, `StrictMissingFields`, `TagName`, `MaxRecursionDepth`.
3. **Build options from `validator.DefaultOptions()`.** `New` uses the options you pass as given and does not merge them with the defaults, so an `Options{...}` literal starts with `StrictMissingFields` false. Strict mode is what enforces `required` and `default=` in `Unmarshal`. Take `opts := validator.DefaultOptions()`, change what you need, and pass `opts`. Two exceptions you may meet: `ExtraAllow` keeps the strict decode even when `StrictMissingFields` is false, and `NewModel` with a map always decodes strictly.
4. **Write the struct.** Put the JSON key in a `json` tag and the rules in `validate`:

   ```go
   type User struct {
       Email    string `json:"email" validate:"required,email"`
       Age      int    `json:"age" validate:"required,min=18,max=120"`
       Username string `json:"username" validate:"required,min=3,max=20"`
       Website  string `json:"website,omitempty" validate:"url"`
   }
   ```

5. **Parse at the boundary.** `user, err := validator.Unmarshal[User](data)` returns `(*T, error)`. Check `err` before using `user`; on a validation failure you can get a partly filled struct back together with the error. `references/handling-errors.md` covers the error type and how to pass errors to clients.
6. **Web handlers on Echo.** Follow `references/echo-binder.md`.
7. **Prove it with a test** (see "Verify your work").

## Where pedantigo fits

Reach for pedantigo wherever data enters a Go program from outside the type system. `references/where-to-use.md` lists each use with its entry point and where another tool fits better. In short:

- HTTP request bodies (JSON), including through the Echo binder.
- Config and file input decoded from JSON.
- LLM and tool output: schema generation for tool calling, validation of a streamed reply once its JSON is complete, and capturing unknown keys.
- JSON Schema and OpenAPI generated from the same structs.
- Discriminated unions, secrets, marshalling with exclusion contexts, custom rules.

## When you plan a change

A plan that adds or changes code taking external data is incomplete until each input has its validation written down. Validation left for later tends to shrink into "check that the key exists". For every input, the plan names:

1. **The struct**, with a `json` name for every field.
2. **The rule for each field**, chosen by intent from `references/choosing-constraints.md`: must the key be sent, must the value be non-empty or non-zero, is the field optional.
3. **The function that parses it**: `validator.Unmarshal`, `NewModel` with a map, or the Echo binder. A plain `json.Unmarshal` followed by `Validate` cannot check presence.
4. **How errors reach the caller**, using `references/handling-errors.md`.
5. **The test rows**, from `references/testing-your-structs.md`.

## Review flow

Use this when asked to review a codebase, or when planning a change that touches input handling. `references/reviewing-a-codebase.md` has the checklist and search patterns. The sequence:

1. **List the boundaries**: HTTP handlers, CLI flags and config loaders, message consumers, LLM and tool-call results, anything that parses JSON.
2. **For each boundary, note what validates it today**: pedantigo, another library, hand-written checks, or nothing.
3. **For every pedantigo struct at a boundary, ask**: what function parses it, whether each `required` means "key present" or was meant as "non-empty", how optional fields are expressed, whether collections use `dive`, and how options were built.
4. **Report** with `file:line`, grouped by boundary, saying what the code does today and what the one-line change would be. Edit only when asked.

## Verify your work

Write a table-driven test per input struct before calling the work done. `references/testing-your-structs.md` has a worked example and the list of rows: a valid input, a missing key, an empty string, a zero number, an explicit `null`, a wrong type, and one row per constraint you care about. Run the project's own test target (check its Makefile) and read the failures: each row shows what the tag you wrote really means.

Some behaviours are described in `references/unverified.md` because they were read in the source but never run. When your task depends on one of them, add a row for it and let the test decide.

## Reading further

`references/sources.md` lists the documentation pages and the places in the source where each rule is defined.
