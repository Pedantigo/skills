# Sources

## Documentation pages (markdown, from pedantigo.dev)

The site's index at https://pedantigo.dev/llms.txt lists a markdown URL for each page, in the form `/docs/<section>/<page>.md`.

- Quick start: https://pedantigo.dev/docs/getting-started/quickstart.md
- Installation: https://pedantigo.dev/docs/getting-started/installation.md
- Validation basics: https://pedantigo.dev/docs/concepts/validation.md
- Constraints overview: https://pedantigo.dev/docs/concepts/constraints.md
- Cross-field validation: https://pedantigo.dev/docs/concepts/cross-field.md
- JSON Schema generation: https://pedantigo.dev/docs/concepts/schema.md
- Streaming validation: https://pedantigo.dev/docs/concepts/streaming.md
- Discriminated unions: https://pedantigo.dev/docs/concepts/unions.md
- Simple API: https://pedantigo.dev/docs/api/simple-api.md
- Validator API: https://pedantigo.dev/docs/api/validator.md
- Initialization and configuration: https://pedantigo.dev/docs/api/initialization.md
- Error handling: https://pedantigo.dev/docs/api/errors.md
- Custom validators: https://pedantigo.dev/docs/advanced/custom-validators.md
- Secret types: https://pedantigo.dev/docs/advanced/secrets.md
- Echo binder plugin: https://pedantigo.dev/docs/plugins/web/echo.md
- Migrating from go-playground/validator: https://pedantigo.dev/docs/migration/from-validator.md
- Migrating from v1 to v2: https://pedantigo.dev/docs/migration/v1-to-v2.md

## The module itself

The module's source and tests are the reference for exact behaviour. Under a project's `vendor/` directory, or in the module cache, the packages of the version in use are available. Files outside importable package directories, such as the repository's top-level `docs/`, are not part of the vendored copy.

Where each rule in this skill is defined is cited next to it, as a path inside the module (`validator/...`).

## Versions

- Module: `github.com/Pedantigo/pedantigo/v2`, Go 1.21 (`go.mod`).
- First release under this module path: v2.1.5, for the core and for the Echo plugin. Earlier v2 releases used `github.com/SmrutAI/pedantigo/v2` (checked with `git show v2.1.4:go.mod` and `git show v2.1.5:go.mod`).
- Retracted: v2.0.0 and v2.1.0 (comments in `go.mod`).
- Echo plugin tags: `plugins/web/pedantigoecho/v2.1.1` through `v2.1.5`; only `v2.1.5` is under the `Pedantigo` module path.
