# Domain Entity

- Package `entity`; pure Go (no db/http/framework imports).
- Private fields + exported getters.
- Sentinel errors: `var ErrInvalidX = errors.New("...")`.
- `NewX(...) (X, error)`: normalize/trim, validate invariants, return zero value + sentinel on error; set defaults.
- `NewXWithID(...) X` (rehydrate): build from persisted values; minimal normalization, no validation error.
- Behavior methods encode rules (`IsLow()`, `IsAvailable()`); no I/O.
- Use precise types (e.g. money minor units `int64`, not float).

```go
package entity

import "errors"

var ErrInvalidQuantity = errors.New("quantity must not be negative")

type StockLevel struct {
	productID  int64
	locationID int64
	quantity   int64
}

func NewStockLevel(productID, locationID, quantity int64) (StockLevel, error) {
	if quantity < 0 { return StockLevel{}, ErrInvalidQuantity }
	return StockLevel{productID: productID, locationID: locationID, quantity: quantity}, nil
}

func NewStockLevelWithID(productID, locationID, quantity int64) StockLevel {
	return StockLevel{productID: productID, locationID: locationID, quantity: quantity}
}

func (s StockLevel) ProductID() int64  { return s.productID }
func (s StockLevel) Quantity() int64   { return s.quantity }
```
