# HTTP Handler (chi/net/http)

- Place in `internal/<ctx>/infrastructure/delivery/` (or project delivery package).
- Interface per handler: `Handle(w http.ResponseWriter, r *http.Request)`.
- Unexported struct holds usecase dependency (interface).
- Constructor returns interface: `func NewDeleteHandler(uc usecase.Delete) DeleteHandler`.
- `Handle`: extract params/body/auth -> call usecase with `r.Context()` -> map errors to status codes -> write response.
- No business logic; no DB imports.

```go
package delivery

import (
	"net/http"
	"github.com/go-chi/chi/v5"
	"your/module/internal/shared/identity"
	"your/module/internal/<ctx>/domain/usecase"
)

type DeleteHandler interface { Handle(w http.ResponseWriter, r *http.Request) }
type deleteHandler struct { usecase usecase.Delete }

func NewDeleteHandler(uc usecase.Delete) DeleteHandler { return &deleteHandler{usecase: uc} }

func (h *deleteHandler) Handle(w http.ResponseWriter, r *http.Request) {
	id := chi.URLParam(r, "id")
	caller, ok := identity.FromContext(r.Context())
	if !ok { w.WriteHeader(http.StatusUnauthorized); return }
	if caller.UserID != id { w.WriteHeader(http.StatusForbidden); return }
	if err := h.usecase.Execute(r.Context(), id); err != nil {
		w.WriteHeader(http.StatusInternalServerError) // map domain errors precisely in real code
		return
	}
	w.WriteHeader(http.StatusNoContent)
}
```

Error mapping rule: map known domain/validation errors to 4xx; unknown to 500; never leak internals.
