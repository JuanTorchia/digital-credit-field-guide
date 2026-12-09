# Evidence examples

The public examples are the versioned inputs in [`data/`](../data): scenarios, claims, sources, cards, Solana evidence, and the system trace.

```bash
corepack enable
pnpm install --frozen-lockfile
pnpm test
pnpm content:validate
```

Expected: model/state tests pass and every public claim resolves to its source ledger. These are editorial evidence fixtures, not financial advice or a live credit product.
