---
type: notion
name: program-in-ethos
edition: "{ Ethos First Main }"
version: 0.1.0
status: proposed
---

```mermaid
flowchart LR
    s["the Ethos syntax"] -- "is pushed to where" --> p["basically 99% of the program is written in Ethos"]
```

### `budget.library` today: all of it in Ethos, but what `spend` does

```library
[]
⦃ ReaderBudget.{ Limit.Integer Spent.Integer } ⦄
⦃ Spendable.[ spend![ Boolean ] ] ⦄
⦃ ReaderBudget.[ Spendable ] ⦄
```
