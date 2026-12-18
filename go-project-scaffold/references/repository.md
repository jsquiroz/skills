# Repository Adapter

- Implements `domain/gateway` interface; package `repository` under infrastructure.
- Constructor returns the gateway interface: `func NewXRepository(db *bun.DB) gateway.XRepository`.
- DB models are unexported structs with DB tags; separate from domain entities.
- Map model <-> entity via small functions (`toXEntity`, `toXModel`, slice mappers).
- Map infra errors to domain sentinels (`sql.ErrNoRows` -> `entity.ErrNotFound`).
- Keep query composition in small helpers; no business rules.

```go
package repository

import (
	"context"; "database/sql"; "errors"
	"github.com/uptrace/bun"
	"your/module/internal/domain/entity"; "your/module/internal/domain/gateway"
)

type productRow struct { bun.BaseModel `bun:"table:products,alias:p"`; ID int64 `bun:"id,pk"`; Name string `bun:"name"` }
func toProductEntity(m productRow) entity.Product { return entity.NewProductWithID(m.ID, m.Name) }
func mapErr(err error) error {
	if errors.Is(err, sql.ErrNoRows) { return entity.ErrProductNotFound }
	return err
}

type inventoryRepository struct { db *bun.DB }
func NewInventoryRepository(db *bun.DB) gateway.InventoryRepository { return &inventoryRepository{db: db} }

func (r *inventoryRepository) GetProductByID(ctx context.Context, id int64) (entity.Product, error) {
	var m productRow
	if err := r.db.NewSelect().Model(&m).Where("p.id = ?", id).Scan(ctx); err != nil {
		return entity.Product{}, mapErr(err)
	}
	return toProductEntity(m), nil
}
```

DB client: read DSN from env, validate, set pool/timeouts, ping with timeout, return `*bun.DB`.
