# IoC / DI (golobby/container)

- Use `github.com/golobby/container/v3`.
- `ioc()` is the composition root: `container.Reset()` then register constructors.
- Register with `container.SingletonLazy(resolver)` so registration does not open connections.
- Resolvers are plain constructors (infra, repo, usecase, delivery); append delivery bindings from a `Bindings()` slice.
- Fail fast on registration error: `fmt.Errorf("register %T: %w", resolver, err)`.
- Resolve critical handles eagerly in `main` (DB) to surface bad config early.
- Delivery resolvers may resolve by generic type and panic on missing binding (startup fail-fast).

```go
func ioc() error {
	container.Reset()
	resolvers := []any{
		repository.NewDBClient,
		repository.NewXRepository,   // returns gateway interface
		usecase.NewXUsecase,         // depends on gateway interface
	}
	resolvers = append(resolvers, delivery.Bindings()...)
	for _, r := range resolvers {
		if err := container.SingletonLazy(r); err != nil {
			return fmt.Errorf("register %T: %w", r, err)
		}
	}
	return nil
}
```

Generic resolver (when delivery needs typed resolution):

```go
func resolve[T any]() T {
	var v T
	if err := container.Resolve(&v); err != nil { panic(fmt.Errorf("resolve %T: %w", *new(T), err)) }
	return v
}
```
