# IoC / DI (golobby/container)

- Use `github.com/golobby/container/v3`.
- Split into two places to avoid import cycles:
  - `internal/ioc/resolver.go` (package `ioc`): generic handler resolver. Imports ONLY `container` + `net/http`. No handler/webapi imports.
  - `cmd/ioc.go` (package `main`): composition root. Imports concrete packages (handler, webapi, usecase, repository) to register constructors. Lives next to `main.go`.
- `webapi/routes.go` imports `internal/ioc` (resolver) + `handler` package (types) — no cycle.
- `main` calls `setupIoC()` from `cmd/ioc.go` (same package `main`) — no cycle.

## `cmd/ioc.go` (composition root, next to main)

```go
package main

import (
	"fmt"

	"github.com/golobby/container/v3"
	"your/module/internal/<ctx>/domain/usecase"
	"your/module/internal/<ctx>/infrastructure/delivery/webapi"
	"your/module/internal/<ctx>/infrastructure/delivery/webapi/handler"
	"your/module/internal/<ctx>/infrastructure/repository"
)

func setupIoC() error {
	container.Reset()
	resolvers := []any{
		repository.NewDBClient,
		repository.NewXRepository, // returns gateway interface
		usecase.NewXUsecase,       // depends on gateway interface
		handler.NewUser,           // returns handler.UserHandler interface
		webapi.NewWebAPI,          // returns delivery.Strategy
	}
	for _, r := range resolvers {
		if err := container.SingletonLazy(r); err != nil {
			return fmt.Errorf("register %T: %w", r, err)
		}
	}
	return nil
}
```

## `internal/ioc/resolver.go` (generic handler resolver, no concrete imports)

```go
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
// Usage in routes: router.Post("/v2", ioc.Handler[handler.UserHandler])
func Handler[T HTTPHandler](w http.ResponseWriter, r *http.Request) {
	var h T
	if err := container.Resolve(&h); err != nil {
		panic(fmt.Errorf("resolve handler %T: %w", *new(T), err))
	}
	h.Handle(w, r)
}
```

Rules:
- `internal/ioc` MUST NOT import `handler`, `webapi`, `usecase`, or `repository` packages.
- `cmd/ioc.go` is the only place that imports concrete delivery/handler packages for wiring.
- Register with `container.SingletonLazy(resolver)` so registration does not open connections.
- Resolve critical handles eagerly in `main` (DB) to surface bad config early.
