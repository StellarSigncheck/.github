<p align="center">
  <img src="https://raw.githubusercontent.com/StellarSigncheck/.github/main/assets/logo.svg" alt="StellarSigncheck" width="96" height="96" />
</p>

<h1 align="center">StellarSigncheck</h1>

<p align="center">
  Offline-first, read-only pre-signing XDR verification, structural diffing, TOML v1 policy enforcement, and CI gating for Stellar Classic and Soroban (Protocol 30).
</p>

---

## Repositories (`v0.2.0`)

| Repository | Release | Role |
| :--- | :---: | :--- |
| [StellarSigncheck/signcheck](https://github.com/StellarSigncheck/signcheck) | [v0.2.0](https://github.com/StellarSigncheck/signcheck/releases/tag/v0.2.0) | Rust CLI (`stellar-signcheck`) with TOML v1 policy engine, offline structural `diff` command, isolated opt-in read-only `--rpc-url` enrichment (`crates/signcheck-rpc`) for CAP-85 Wasm hash resolution and `SetOptions` hydration, 4 target binaries, `SHA256SUMS`, CycloneDX 1.5 SBOM, and 4 `cargo-fuzz` targets. |
| [StellarSigncheck/signcheck-packs](https://github.com/StellarSigncheck/signcheck-packs) | [v0.2.0](https://github.com/StellarSigncheck/signcheck-packs/releases/tag/v0.2.0) | 6 curated TOML v1 policy packs (`treasury-strict`, `treasury-strict-mainnet`, `treasury-strict-testnet`, `soroban-defi-standard`, `soroban-cap85-governed`, `ci-release-gate`), SHA-256 `manifest.json` index, and deterministic offline `diff` regression fixture pairs verified against `stellar-signcheck 0.2.0`. |
| [StellarSigncheck/signcheck-action](https://github.com/StellarSigncheck/signcheck-action) | [v0.2.0](https://github.com/StellarSigncheck/signcheck-action/releases/tag/v0.2.0) | Composite GitHub Action pinning `stellar-signcheck v0.2.0` binaries (4 targets) and `signcheck-packs v0.2.0` packs (6 packs) via hardcoded SHA-256 digests, supporting `mode: check`, offline `mode: diff`, env-scoped opt-in `rpc-url` with masked `SIGNCHECK_RPC_HEADER`, and SARIF 2.1.0 Code Scanning upload on Linux and macOS runners. |

## Quick Start

### CLI Verification and Offline Diff

```bash
stellar-signcheck check <tx.xdr.b64> \
  --policy packs/treasury-strict-testnet/policy.toml \
  --network testnet \
  --format human

stellar-signcheck diff <baseline.xdr.b64> <candidate.xdr.b64> \
  --ignore-sequence \
  --fail-on-escalation \
  --format human
```

### GitHub Actions Gate

```yaml
- name: Verify unsigned Stellar XDR
  uses: StellarSigncheck/signcheck-action@v0.2.0
  with:
    xdr-path: path/to/tx.xdr.b64
    policy-pack: treasury-strict-testnet
    network: testnet
```

## Security and Trust Boundaries

- **Offline-first and read-only by default:** Never requests, parses, or stores Stellar secret keys (`S...`), and never signs or submits transactions. Core crates (`signcheck-xdr`, `signcheck-policy`, `signcheck-report`) contain zero HTTP, TLS, or async dependencies.
- **Fail-closed network pinning:** Network-pinned packs fail closed (`exit 3` when network context is omitted, `exit 2` / `SC-POLICY-001` on network mismatch).
- **CAP-85 resolution boundary:** Offline checks fail closed (`SC-CAP85-001`) on CAP-85 external executable references. Opt-in `--rpc-url` resolves Wasm hashes against a user-supplied Soroban RPC endpoint, subject to the inherent on-chain mutability window between inspection and execution.
- **Verified artifacts and runner scope:** All release binaries and curated policy packs are verified against published SHA-256 checksums. `signcheck-action` supports Linux and macOS runners.
