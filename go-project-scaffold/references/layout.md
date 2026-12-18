# Layout

Use a small layered layout; add only layers the service needs.

```text
cmd/
  main.go            # entrypoint: load config, wire IoC, start transport
  config.go          # env load + defaults + validate
  ioc.go             # DI registration / composition root
internal/
  domain/
    entity/          # pure domain types + validation + behavior
    gateway/         # port interfaces (repository/service contracts)
    usecase/         # application logic; depends on gateway interfaces
  infrastructure/
    repository/      # DB adapters implementing gateway interfaces
  mcpserver/         # MCP transport/server wiring (when MCP)
    tools/           # one MCP tool per file + register/resolver helpers
  <ctx>/infrastructure/delivery/  # HTTP handlers (when HTTP)
migrations/          # SQL migrations (when DB)
```

## Naming

- Package names: short, lower-case (`entity`, `usecase`, `repository`, `delivery`).
- One concept per file: `stock_check.go`, `stock_check_test.go`.
- Interfaces describe capability: `Delete`, `InventoryRepository`, `Runnable[In,Out]`.
- Constructors: `NewXxx(dep Interface) Interface` (return interface).
- Keep `internal/domain` free of transport/db/framework imports.
