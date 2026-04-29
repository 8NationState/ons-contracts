# ons-contracts

**Octra Name Service** — human-readable names for Octra addresses.

Part of the [8NationState](https://github.com/8NationState) privacy-infrastructure stack.

## Status

**Design phase.** Contracts not yet drafted. Reference architecture below.

## Design

ONS copies the ENS architecture — deliberately. ENS is the most battle-tested naming system in crypto ($800M+ treasury, 8+ years in production, zero root-level exploits).

### Contracts

| Contract | Purpose | File |
|---|---|---|
| `Registry` | Owner of record for every `*.oct` name | `registry.aml` |
| `BaseRegistrar` | Mints 2nd-level names (`alice.oct`) | `base_registrar.aml` |
| `Registrar` | Commit-reveal + pricing + renewals | `registrar.aml` |
| `PublicResolver` | Maps name → address / text records | `resolver.aml` |
| `ReverseRegistrar` | Maps address → primary name | `reverse_registrar.aml` |

### Pricing (anti-squat)

Annual rent, length-based:

| Length | Annual fee (OCT) |
|---|---|
| 1 char | 64 |
| 2 char | 32 |
| 3 char | 16 |
| 4 char | 4 |
| 5+ char | 1 |

Numbers are placeholders pending tokenomics finalization. Final schedule goes through `8NS-dao-governance.md`.

### Commit-reveal

Front-running mitigation borrowed from ENS:

1. User submits `commit(hash(name, secret, owner))`.
2. Wait ≥ 60 seconds, ≤ 24 hours.
3. User submits `reveal(name, secret, owner, duration)` with payment.

### Integration with 8mail

Once ONS ships, `8mail send alice.oct "hi"` resolves `alice.oct` → octra address via `Resolver`, then proceeds with normal FHE send.

## Roadmap

- [ ] Phase 0 — draft contracts (this repo)
- [ ] Phase 1 — deploy to Octra mainnet alpha, reserve root ownership to 8NS multisig
- [ ] Phase 2 — public registration opens, 8mail-cli adds `8mail register-name`
- [ ] Phase 3 — hand registrar/root-node control to 8NS DAO

## License

Apache-2.0.
