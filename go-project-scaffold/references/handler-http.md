# HTTP Handler (chi/net/http) — delivery Strategy + webapi

Use this structure for HTTP services so `main` stays transport-agnostic and `routes.go` stays clean.

## `internal/<ctx>/infrastructure/delivery/strategy.go`

- Defines the transport entry contract.
- `Start()` returns nothing (launches server; handle fatal/start errors per project convention).

```go
package delivery

type Strategy interface {
	Start()
}
```

## `internal/<ctx>/infrastructure/delivery/webapi/webapi.go`

- Implements `delivery.Strategy`.
- Constructor returns `delivery.Strategy`.
- Holds config/address (and any server deps) as injected fields.
- `Start()` builds router, mounts routes, and runs the server.

```go
package webapi

import (
	"log"
	"net/http"

	"your/module/internal/<ctx>/infrastructure/delivery"
)

type webAPI struct {
	addr string
}

func NewWebAPI(addr string /* inject deps as needed */) delivery.Strategy {
	return &webAPI{addr: addr}
}

func (a *webAPI) Start() {
	router := Routes()
	log.Fatal(http.ListenAndServe(a.addr, router))
}
```

> If the project prefers `Start() error`, adapt consistently; the key shape is `main -> resolve Strategy -> strategy.Start()`.

## `internal/<ctx>/infrastructure/delivery/webapi/routes.go`

- Declares routes only. No business logic.
- One clean line per route: resolve the handler via generic IoC helper.
- Keep route declarations declarative; no container boilerplate here.

```go
package webapi

import (
	"net/http"

	"github.com/go-chi/chi/v5"
	"your/module/internal/<ctx>/infrastructure/delivery/webapi/handler"
	"your/module/internal/ioc"
)

func Routes() http.Handler {
	router := chi.NewRouter()

	router.Post("/v2", ioc.Handler[handler.UserHandler])

	return router
}
```

## Resolver placement (avoid import cycle)

- `internal/ioc/resolver.go` (package `ioc`): ONLY generic resolver + `container` + `net/http`. **Must NOT import handler/webapi/usecase/repository**.
- `cmd/ioc.go` (package `main`): composition root next to `main.go`; imports concrete handlers/webapi/usecase/repo and registers constructors.
- `routes.go` imports `ioc` + `handler` (types only) — safe, no cycle.
- `handler` packages do NOT import `ioc`.

```go
// internal/ioc/resolver.go
package ioc

import (
	"fmt"
	"net/http"

	"github.com/golobby/container/v3"
)

type HTTPHandler interface {
	Handle(http.ResponseWriter, *http.Request)
}

// Handler resolves handler T from the container and delegates the request.
// T must be an interface type whose constructor is registered in cmd/ioc.go (setupIoC).
func Handler[T HTTPHandler](w http.ResponseWriter, r *http.Request) {
	var h T
	if err := container.Resolve(&h); err != nil {
		panic(fmt.Errorf("resolve handler %T: %w", *new(T), err))
	}
	h.Handle(w, r)
}
```

Notes:
- `ioc.Handler[handler.UserHandler]` is a valid `http.HandlerFunc` value (no call parens), so routes stay one-liners.
- Register the constructor in `cmd/ioc.go` (`setupIoC`): `container.SingletonLazy(handler.NewUser)` (returns `handler.UserHandler`).
- Keep the resolver generic and tiny; no route knowledge, no business logic.

## `internal/<ctx>/infrastructure/delivery/webapi/handler/<name>.go`

- One handler per file, package `handler`.
- Interface per handler: `Handle(w http.ResponseWriter, r *http.Request)`.
- Unexported struct holds usecase dependency (interface).
- Constructor returns interface: `func NewUser(uc usecase.CreateUser) UserHandler`.
- `Handle`: extract/decode/validate -> call usecase with `r.Context()` -> map errors to status -> write response.
- No business logic; no DB imports.

```go
package handler

import (
	"net/http"

	"your/module/internal/<ctx>/domain/usecase"
)

type UserHandler interface { Handle(w http.ResponseWriter, r *http.Request) }

type userHandler struct { uc usecase.CreateUser }

func NewUser(uc usecase.CreateUser) UserHandler { return &userHandler{uc: uc} }

func (h *userHandler) Handle(w http.ResponseWriter, r *http.Request) {
	// decode input, call h.uc.Execute(r.Context(), ...), map errors, write response
	w.WriteHeader(http.StatusNotImplemented)
}
```

Error mapping rule: map known domain/validation errors to 4xx; unknown to 500; never leak internals.
