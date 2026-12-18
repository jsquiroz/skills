# MCP Tool Handler (go-sdk/mcp)

- Use when transport is MCP. One tool per file in `internal/mcpserver/tools/`.
- Define typed contract: `Runnable[In, Out any]` with `Handle(ctx, *mcp.CallToolRequest, In) (*mcp.CallToolResult, Out, error)`.
- Input/output DTOs: plain structs with `json` + `jsonschema` tags.
- Tool struct holds usecase dep; constructor returns `Runnable[In,Out]`.
- `Handle`: normalize input -> call usecase -> map domain result to output DTO -> return `nil, out, err`.
- `Bindings()` returns constructors for DI. `Register(server)` adds tools with name/description and a typed resolver.
- Resolver resolves by generic type from container; panic on missing binding (fail-fast).

```go
package tools

type checkStockInput struct {
	ProductID int64  `json:"product_id,omitempty" jsonschema:"product id or sku"`
	SKU       string `json:"sku,omitempty" jsonschema:"product SKU"`
	Quantity  int64  `json:"quantity" jsonschema:"units needed; must be positive"`
}
type checkStockOutput struct { Available bool `json:"available"`; Quantity int64 `json:"quantity"` }

type checkStockTool struct { check usecase.StockCheckUsecase }
func NewCheckStockTool(check usecase.StockCheckUsecase) Runnable[checkStockInput, checkStockOutput] {
	return &checkStockTool{check: check}
}
func (t *checkStockTool) Handle(_ context.Context, _ *mcp.CallToolRequest, in checkStockInput) (*mcp.CallToolResult, checkStockOutput, error) {
	avail, err := t.check.Exec(in.ProductID, in.SKU, in.Quantity, nil)
	if err != nil { return nil, checkStockOutput{}, err }
	return nil, checkStockOutput{Available: avail.IsAvailable(), Quantity: avail.Available()}, nil
}
```

Register:

```go
func Bindings() []any { return []any{NewCheckStockTool /* ... */} }
func Register(server *mcp.Server) {
	mcp.AddTool(server, &mcp.Tool{Name: "inventory_check_stock", Description: "..."}, toolResolver[checkStockInput, checkStockOutput]())
}
```
