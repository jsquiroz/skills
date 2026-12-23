---
name: go-project-scaffold
description: "Trigger: new Go project, scaffold, clean architecture, IoC, usecase, handler, repository. Scaffold layered Go services."
license: Apache-2.0
metadata:
  author: "gentle-ai"
  version: "1.0"
---

## Activation Contract

Load when creating a new Go project/service or adding a feature layer (entity, gateway, usecase, repository, handler, config, IoC wiring) that must follow a consistent layered structure.

## Hard Rules

- Load only the reference file(s) needed for the requested layer; do not load all references by default.
- Keep domain pure: `internal/domain` has no infrastructure/transport imports.
- Dependencies point inward: delivery/infrastructure -> usecase/gateway interfaces -> entity.
- Constructors return interfaces; structs hold dependencies as interfaces.
- Validate input at boundaries (config, handler DTO, usecase args, entity constructors).
- Fail fast on bad config/DI wiring; do not start serving with a broken graph.
- No absolute filesystem paths in generated code/comments/docs.

## Decision Gates

| Need | Load reference |
|------|----------------|
| New project layout / where files go | `references/layout.md` |
| Env config, defaults, validation, main wiring | `references/config-main.md` |
| Dependency injection / container registration | `references/ioc.md` |
| Domain entity/value object | `references/domain-entity.md` |
| Domain port/gateway interface | `references/domain-gateway.md` |
| Use case (application logic) | `references/usecase.md` |
| DB/repository adapter | `references/repository.md` |
| HTTP delivery (Strategy + webapi/routes/handler, chi) | `references/handler-http.md` |
| MCP tool handler (go-sdk/mcp Runnable style) | `references/handler-mcp-tool.md` |

## Execution Steps

1. Confirm module name, transport (HTTP/MCP/CLI), and the first vertical slice.
2. Read `references/layout.md`, then create only the directories/files needed.
3. For each requested layer, read its reference and generate the minimal code.
4. Wire constructors in IoC; resolve critical deps eagerly in `main` to fail fast.
5. Add focused tests next to code (`*_test.go`); run the narrow package tests first.

## Output Contract

Return:
- Files created/modified, grouped by layer.
- Which reference files were loaded.
- Commands run and observed result (or not run).
- Assumptions and any missing inputs needed to compile/run.

## References

- `references/layout.md` — directory and naming conventions.
- `references/config-main.md` — config and main wiring pattern.
- `references/ioc.md` — golobby container DI pattern.
- `references/domain-entity.md` — entity constructor/validation pattern.
- `references/domain-gateway.md` — repository/port interface pattern.
- `references/usecase.md` — use case interface/impl pattern.
- `references/repository.md` — DB adapter and mapping pattern.
- `references/handler-http.md` — HTTP delivery pattern (Strategy, webapi, routes, handler).
- `references/handler-mcp-tool.md` — MCP tool handler pattern.
