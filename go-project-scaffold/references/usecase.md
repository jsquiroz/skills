# Usecase

- One usecase per file in `internal/domain/usecase`.
- Interface + unexported impl + constructor returning interface.
- Impl depends on gateway interface(s), never on infra concrete types.
- `Exec`/`Execute` validates input, maps bad input to sentinel errors, resolves refs, calls gateway, returns domain result.
- Keep shared validation/reference helpers in same package (small, focused).

```go
package usecase

import "context"
import "your/module/internal/domain/entity"
import "your/module/internal/domain/gateway"

type StockCheckUsecase interface {
	Exec(ctx context.Context, productID int64, sku string, quantity int64, locationID *int64) (entity.StockAvailability, error)
}

type stockCheckUsecase struct { repository gateway.InventoryRepository }

func NewStockCheckUsecase(repository gateway.InventoryRepository) StockCheckUsecase {
	return &stockCheckUsecase{repository: repository}
}

func (u *stockCheckUsecase) Exec(ctx context.Context, productID int64, sku string, quantity int64, locationID *int64) (entity.StockAvailability, error) {
	if quantity <= 0 { return entity.StockAvailability{}, entity.ErrInvalidQuantity }
	product, err := resolveProduct(ctx, u.repository, productID, sku) // shared helper: exactly one identifier
	if err != nil { return entity.StockAvailability{}, err }
	levels, err := u.repository.ListStock(ctx, product.ID(), locationID)
	if err != nil { return entity.StockAvailability{}, err }
	var available int64
	for _, l := range levels { available += l.Quantity() }
	return entity.NewStockAvailability(quantity, available), nil
}
```

Rules:
- No transport/db imports.
- Accept `context.Context` when calling I/O gateways.
- Return domain errors; let delivery map them to status/transport errors.
