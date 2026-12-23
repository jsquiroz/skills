# Config + Main

## Config (`cmd/config.go`)

- `type config struct { ... }` holds runtime options (transport, addr, DSN env name usage).
- Package constants for defaults: `defaultX = ...`.
- `loadConfig() config`: read `os.Getenv`, apply defaults when empty, return struct.
- `(c config) validate() error`: reject unknown/invalid values with `fmt.Errorf("... %q ...", v)`; return `nil` on success.
- Validate before DB/DI work so misconfig fails clearly.

```go
func loadConfig() config {
	v := os.Getenv("X")
	if v == "" { v = defaultX }
	return config{v: v}
}
func (c config) validate() error { /* switch/ checks; return descriptive error */ }
```

## Main (`cmd/main.go`)

- `main()` -> `run(context.Background())`; `log.Fatal(err)` on error.
- `run(ctx)`: load config -> validate -> `setupIoC()` (from `cmd/ioc.go`) -> eagerly resolve critical infra (e.g. DB) to fail fast -> `defer close` -> resolve `delivery.Strategy` -> `strategy.Start()`.
- Keep transport details out of `main`; `main` only knows the `Strategy` contract.
- Keep stdout reserved when transport requires it (e.g. MCP stdio); log diagnostics to stderr.

```go
func run(ctx context.Context) error {
	cfg := loadConfig()
	if err := cfg.validate(); err != nil { return err }
	if err := setupIoC(); err != nil { return fmt.Errorf("configure dependencies: %w", err) }

	var db *bun.DB
	if err := container.Resolve(&db); err != nil { return fmt.Errorf("connect: %w", err) }
	defer db.Close()

	var app delivery.Strategy
	if err := container.Resolve(&app); err != nil { return fmt.Errorf("resolve strategy: %w", err) }
	app.Start()
	return nil
}
```
