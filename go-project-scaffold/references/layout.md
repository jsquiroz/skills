# Layout

Use a small layered layout; add only layers the service needs.

```text
cmd/
  main.go            # entrypoint: load config, wire dependencies, resolve Strategy, Start()
  config.go          # env load + defaults + validate
  ioc.go             # composition root: registers constructors (imports handler/webapi/...)
internal/
  ioc/
    resolver.go      # generic handler resolver (importable by webapi) — NO handler/webapi imports
  domain/
    entity/          # pure domain types + validation + behavior
    gateway/         # port interfaces (repository/service contracts)
    usecase/         # application logic; depends on gateway interfaces
  infrastructure/
    repository/      # DB adapters implementing gateway interfaces
  <ctx>/infrastructure/delivery/
    strategy.go      # Strategy interface (Start) — transport entry contract
    webapi/          # HTTP transport (when HTTP)
      webapi.go      # Strategy impl: builds server/router and starts it
      routes.go      # route registration (clean, declarative)
      handler/       # one HTTP handler per file
  mcpserver/         # MCP transport/server wiring (when MCP)
    tools/           # one MCP tool per file + register/resolver helpers
migrations/          # SQL migrations (when DB)
```

## Naming

- Package names: short, lower-case (`entity`, `usecase`, `repository`, `delivery`, `webapi`, `handler`).
- One concept per file: `stock_check.go`, `stock_check_test.go`.
- Interfaces describe capability: `Delete`, `InventoryRepository`, `Runnable[In,Out]`, `Strategy`.
- Constructors: `NewXxx(dep Interface) Interface` (return interface).
- Keep `internal/domain` free of transport/db/framework imports.
- `delivery.Strategy` is the only transport contract `main` needs; transport details stay in `webapi`/`mcpserver`.
