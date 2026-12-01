# Echo binder

The Echo plugin is a separate Go module from the core. Its module path is `github.com/Pedantigo/pedantigo/plugins/web/pedantigoecho/v2`, and its `go.mod` declares Go 1.25.0 and requires `github.com/labstack/echo/v4 v4.16.0` (read from the module's `go.mod`).

## Install

```bash
go get github.com/Pedantigo/pedantigo/plugins/web/pedantigoecho/v2@latest
```

`v2.1.5` is the only plugin version under the `github.com/Pedantigo/...` path. The tags `v2.1.1` to `v2.1.4` carry the older `github.com/SmrutAI/...` module path, so `go get` on this path cannot resolve them. Use `@latest` or `@v2.1.5`, and keep the core and the plugin at the same version.

## Wire it up

```go
import "github.com/Pedantigo/pedantigo/plugins/web/pedantigoecho/v2"

e := echo.New()
e.Binder = pedantigoecho.NewBinder()
```

## Register every request type

`c.Bind(&req)` finds the validator for `req`'s runtime type in a registry, so each request struct is registered once, at package level:

```go
var _ = validator.Register(validator.New[CreateRequest]())
```

- A type that is never registered makes `UnmarshalInto` panic with a message naming the type.
- Registering the same type twice panics.
- `Register` uses its own registry, separate from the Simple API's cache, so `validator.Unmarshal[T]` does not use a validator you registered.
- If you pass options, build them from `validator.DefaultOptions()` so `required` and `default=` stay on.
- All registered validators must use one tag name per process. The default `validate` fits.

## What the binder does

Read from `plugins/web/pedantigoecho/v2/binder.go:35-57`:

1. It binds path parameters for every method.
2. For GET, DELETE and HEAD it binds query parameters with Echo's `DefaultBinder` and stops. Pedantigo does not run.
3. For other methods it reads the whole body. An empty body returns `nil` without validating, so `required` is not enforced for a request with no body.
4. A non-empty body goes to `validator.UnmarshalInto(body, target)`, which enforces `required`, defaults and all constraints. Any failure becomes an `echo.HTTPError` with status 400 and `err.Error()` as the message.

Content-Type is not consulted: a body on POST, PUT or PATCH is always read as JSON. No test covers a non-JSON Content-Type.

**Path parameters and the body.** `UnmarshalInto` copies the freshly decoded struct over the whole target (`validator/validator.go:1270-1277`). Echo binds path parameters through `param:"name"` tags before that copy. On POST, PUT and PATCH with a non-empty body, a value that came only from the path is replaced by the decoded struct's value, which is the zero value when the body leaves the field out. Read path parameters with `c.Param("id")` rather than binding them into the request struct, or repeat the value in the body.

## Handler shape

```go
func (h *Handler) Create(c echo.Context) error {
    var req CreateRequest
    if err := c.Bind(&req); err != nil {
        return err
    }
    // use req
}
```

When moving from a hand-written `io.ReadAll` plus `Unmarshal`, remove those lines and any `e.Validator` / `c.Validate(...)` calls that applied a second library to the same tags.

## Check these in a test

Cover at least: a valid body, a body missing a required key, an empty body (which passes without validation), a path parameter next to a body, and a GET request (which skips pedantigo). Concurrent use of the binder has not been exercised; see `references/unverified.md`.
