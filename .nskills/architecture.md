# Architecture

## Dependency Graph

```mermaid
graph TD
  89235cae["Erc721-stylus (erc721-stylus)"]
  547ea04d["Frontend-scaffold (frontend-scaffold)"]
  f013a586["Wallet-auth (wallet-auth)"]
  89235cae --> 547ea04d
  547ea04d --> f013a586
```

## Execution / Implementation Order

1. **Erc721-stylus** (`89235cae`)
2. **Frontend-scaffold** (`547ea04d`)
3. **Wallet-auth** (`f013a586`)
