# Integration Map

How components connect and what data flows between them.

### Erc721-stylus --> Frontend-scaffold

- **Source**: Erc721-stylus (`89235cae`)
  - Output ports: NFT Contract (contract)
- **Target**: Frontend-scaffold (`547ea04d`)
  - Input ports: Contract ABI (contract), Network Config (config)

### Frontend-scaffold --> Wallet-auth

- **Source**: Frontend-scaffold (`547ea04d`)
  - Output ports: App Context (config)
- **Target**: Wallet-auth (`f013a586`)
  
