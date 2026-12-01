# Testing your structs

A table-driven test per input struct shows what each tag does. Each row is one input and the outcome you expect. The rows below follow behaviour read in the pedantigo source; the field names in `wantFields` are explained in `handling-errors.md`.

## Contents

- A worked test
- Rows to include
- Echo handlers

## A worked test

```go
package orders_test

import (
	"errors"
	"testing"

	"github.com/Pedantigo/pedantigo/v2/validator"
)

type createOrder struct {
	Email    string `json:"email" validate:"required,min=1,email"`
	Quantity int    `json:"quantity" validate:"required,gt=0"`
	Note     string `json:"note,omitempty" validate:"omitempty,max=200"`
}

func fieldsOf(err error) map[string]bool {
	got := map[string]bool{}
	var ve *validator.ValidationError
	if errors.As(err, &ve) {
		for _, fe := range ve.Errors {
			got[fe.Field] = true
		}
	}
	return got
}

func TestCreateOrderInput(t *testing.T) {
	tests := []struct {
		name       string
		body       string
		wantErr    bool
		wantFields []string // Field values that must appear among the errors
	}{
		{"valid", `{"email":"a@b.co","quantity":2}`, false, nil},
		{"missing email key", `{"quantity":2}`, true, []string{"email"}},
		{"empty email", `{"email":"","quantity":2}`, true, []string{"Email"}},
		{"null email", `{"email":null,"quantity":2}`, true, []string{"Email"}},
		{"zero quantity", `{"email":"a@b.co","quantity":0}`, true, []string{"Quantity"}},
		{"quantity sent as a string", `{"email":"a@b.co","quantity":"2"}`, true, nil},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := validator.Unmarshal[createOrder]([]byte(tt.body))
			if (err != nil) != tt.wantErr {
				t.Fatalf("err = %v, wantErr %v", err, tt.wantErr)
			}
			if err == nil && got == nil {
				t.Fatal("nil result without an error")
			}
			fields := fieldsOf(err)
			for _, f := range tt.wantFields {
				if !fields[f] {
					t.Errorf("no error for field %q; got %v", f, fields)
				}
			}
		})
	}
}
```

What the rows show:

- A missing `email` key is reported by `required` under the JSON name `email`. The decoded struct is validated as well, so the zero value also fails `min=1` under `Email`. The test asks only that the expected field appears, because both errors are returned.
- An empty `email` passes `required` because the key is present, so `min=1` is what rejects it. Without `min=1`, `email` skips an empty string and the row would pass.
- `null` for a string field becomes the zero value, so it fails `min=1` the same way.
- `quantity: 0` passes `required`, so `gt=0` is what rejects it.
- A string sent for an integer field is not converted, so the input is rejected.

## Rows to include

For every input struct:

1. A fully valid input.
2. Each `required` key missing, one row each.
3. Each string field sent as `""`, and each number field sent as `0`, when those values should be rejected.
4. Each field sent as `null`.
5. A wrong JSON type for at least one field.
6. For each constraint with a limit: one value just inside it and one just outside.
7. For each optional field: the key omitted, and the key sent with a valid value.
8. For each slice of structs: one invalid element, to confirm `dive` is in place.
9. Anything listed in `references/unverified.md` that your code relies on.

Assert on `Field` and `Code`, not on message text or order (see `handling-errors.md`).

## Echo handlers

Use `net/http/httptest` with an Echo instance whose `Binder` is `pedantigoecho.NewBinder()`. Cover: a valid body, a body missing a required key (expect a 400), an empty body (it passes without validation), a path parameter next to a body, and a GET request (pedantigo does not run). Remember that each request type must be registered once with `validator.Register`.
