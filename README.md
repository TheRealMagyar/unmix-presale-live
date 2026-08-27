# unmix-presale-live

Anchor (Solana) program for Un-Mix: a staged USDC fundraise ("advanced fund me").

Full specification, admin/user flows, and per-level caps are in [Docs.md](Docs.md).

## Summary

Six funding levels with a shared USDC pool. Each level has a total cap; levels 1–3 also cap how much a single account can fund. Minimum fund is 1 USDC.

| Level | Total fund (USDC) | Per-account max (USDC) |
| --- | ---: | ---: |
| 1 | 5,400,000 | 500 |
| 2 | 88,000,000 | 999 |
| 3 | 173,000,000 | 5,000 |
| 4 | 116,250,000 | unlimited |
| 5 | 45,800,000 | unlimited |
| 6 | 37,200,000 | unlimited |

Tracked stats: total fund, total per level, total per user, fund per user per level, and whether a level is enabled.

**Admin**

- `Initialize` — initialize and enable the contract
- `EnableLevel` — enable or disable a level
- `Withdraw` — withdraw funds

**Users**

- `Fund` — fund a given level

## Layout

- `programs/unmix` — on-chain program
- `tests/` — TypeScript tests (`tests/TEST_README.md`)
- `Anchor.toml` — localnet program id and test script

## Tests

```bash
yarn install
anchor test
```

(`Anchor.toml` runs `ts-mocha` over `tests/**/*.ts`.)
