# Domain Gateway (Port)

- Interface in `internal/domain/gateway`, named by capability (`InventoryRepository`).
- Methods accept/return domain entities or primitives; no DB/HTTP types.
- Keep scope explicit (read-only vs write); no extra methods.
- Document contracts in comments (nil filter meaning, ownership, not-found behavior).

```go
package gateway

import "context"
import "your/module/internal/domain/entity"

// InventoryRepository is a read-only port. nil locationID means "all locations".
type InventoryRepository interface {
	GetProductByID(ctx context.Context, id int64) (entity.Product, error)
	ListStock(ctx context.Context, productID int64, locationID *int64) ([]entity.StockLevel, error)
}
```

Notes:
- Add `context.Context` as first arg when implementations do I/O.
- Return domain sentinel errors (e.g. not found) from adapters, not driver errors.
