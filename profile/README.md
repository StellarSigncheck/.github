<p align="center">
  <img src="https://raw.githubusercontent.com/StellarSigncheck/.github/main/assets/logo.svg" alt="StellarSigncheck" width="96" height="96" />
</p>

<h1 align="center">StellarSigncheck</h1>

<p align="center">
  Offline-first, read-only pre-signing XDR verification, structural diffing, TOML v1 policy enforcement, and CI gating for Stellar Classic and Soroban (Protocol 30).
</p>

---

## Repositories (`v0.3.0`)

| Repository | Release | Role |
| :--- | :---: | :--- |
| [StellarSigncheck/signcheck](https://github.com/StellarSigncheck/signcheck) | [v0.3.0](https://github.com/StellarSigncheck/signcheck/releases/tag/v0.3.0) | Rust CLI (`stellar-signcheck`) with `inspect`, `check`, `diff` (including `--format sarif`, `SC-DIFF-001..004`), `policy validate`, and `policy explain`; Protocol 30 offline rules (`soroban_resources`, `soroban_state_lifecycle`, `classic_issuer_controls`); isolated opt-in read-only `--rpc-url` enrichment (`crates/signcheck-rpc`) for CAP-85 and invoked contract-instance Wasm hashes (`[rules.soroban_contract_wasm]`); 4 target binaries, `SHA256SUMS`, CycloneDX 1.5 SBOM, and SLSA build provenance attestations. |
| [StellarSigncheck/signcheck-packs](https://github.com/StellarSigncheck/signcheck-packs) | [v0.3.0](https://github.com/StellarSigncheck/signcheck-packs/releases/tag/v0.3.0) | 8 curated TOML v1 policy packs (`treasury-strict`, `treasury-strict-mainnet`, `treasury-strict-testnet`, `soroban-defi-standard`, `soroban-cap85-governed`, `soroban-upgrade-governed`, `classic-issuer-strict`, `ci-release-gate`), SHA-256 `manifest.json` index, synthetic Protocol 30 fixtures, and offline `policy validate`, `policy explain`, and `diff --format sarif` verification against `stellar-signcheck 0.3.0`. |
| [StellarSigncheck/signcheck-action](https://github.com/StellarSigncheck/signcheck-action) | [v0.3.0](https://github.com/StellarSigncheck/signcheck-action/releases/tag/v0.3.0) (`@v0`) | Composite GitHub Action pinning `stellar-signcheck v0.3.0` binaries (4 targets) and `signcheck-packs v0.3.0` packs (8 packs) via hardcoded SHA-256 digests, supporting `mode: check` and `mode: diff` SARIF 2.1.0 Code Scanning upload, env-scoped opt-in `rpc-url` with masked `SIGNCHECK_RPC_HEADER` and Step Summary reporting, and verified E2E across `ubuntu-latest`, `ubuntu-24.04-arm`, and `macos-latest`. |

## Quick Start

### CLI Verification, Policy Diagnostics, and Offline Diff

```bash
stellar-signcheck policy validate packs/soroban-upgrade-governed/policy.toml --format json

stellar-signcheck check <tx.xdr.b64> \
  --policy packs/treasury-strict-testnet/policy.toml \
  --network testnet \
  --format human

stellar-signcheck diff <baseline.xdr.b64> <candidate.xdr.b64> \
  --ignore-sequence \
  --fail-on-escalation \
  --format sarif
```

### GitHub Actions Gate

```yaml
- name: Verify unsigned Stellar XDR
  uses: StellarSigncheck/signcheck-action@v0.3.0
  with:
    xdr-path: path/to/tx.xdr.b64
    policy-pack: treasury-strict-testnet
    network: testnet
```

## Security and Trust Boundaries

- **Offline-first and read-only by default:** Never requests, parses, or stores Stellar secret keys (`S...`), and never signs or submits transactions. Core crates (`signcheck-xdr`, `signcheck-policy`, `signcheck-report`) contain zero HTTP, TLS, or async dependencies.
- **Fail-closed network pinning:** Network-pinned packs fail closed (`exit 3` when network context is omitted, `exit 2` / `SC-POLICY-001` on network mismatch).
- **CAP-85 and contract-instance Wasm resolution boundary:** Offline checks fail closed (`SC-CAP85-001`, `SC-SOROBAN-WASM-004`) when external executable or contract-instance Wasm hashes cannot be resolved. Opt-in `--rpc-url` resolves hashes against a user-supplied Soroban RPC endpoint, subject to the inherent on-chain mutability window (TOCTOU boundary) between `resolved_at_ledger` and execution.
- **Verified artifacts and runner scope:** All release binaries and curated policy packs are verified against published SHA-256 checksums, and `signcheck v0.3.0` release artifacts carry GitHub SLSA build provenance attestations (`actions/attest`). `signcheck-action` is verified on `ubuntu-latest`, `ubuntu-24.04-arm`, and `macos-latest`.
