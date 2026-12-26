<p align="center">
  <img src="https://raw.githubusercontent.com/StellarSigncheck/.github/main/assets/logo.svg" alt="StellarSigncheck" width="96" height="96" />
</p>

<h1 align="center">StellarSigncheck</h1>

<p align="center">
  Offline-first, read-only pre-signing XDR verification, TOML v1 policy enforcement, and CI gating for Stellar Classic and Soroban (Protocol 30).
</p>

---

## Repositories (`v0.1.0`)

| Repository | Release | Role |
| :--- | :---: | :--- |
| [StellarSigncheck/signcheck](https://github.com/StellarSigncheck/signcheck) | [v0.1.0](https://github.com/StellarSigncheck/signcheck/releases/tag/v0.1.0) | Rust CLI (`stellar-signcheck`) and TOML v1 policy engine with `SHA256SUMS`, 4 cross-platform binaries, and CycloneDX 1.5 SBOM. |
| [StellarSigncheck/signcheck-packs](https://github.com/StellarSigncheck/signcheck-packs) | [v0.1.0](https://github.com/StellarSigncheck/signcheck-packs/releases/tag/v0.1.0) | 5 curated TOML v1 policy packs (`treasury-strict`, `treasury-strict-mainnet`, `treasury-strict-testnet`, `soroban-defi-standard`, `ci-release-gate`), `manifest.json` SHA-256 index, and 10 synthetic Protocol 30 fixtures. |
| [StellarSigncheck/signcheck-action](https://github.com/StellarSigncheck/signcheck-action) | [v0.1.0](https://github.com/StellarSigncheck/signcheck-action/releases/tag/v0.1.0) | Zero-dependency composite GitHub Action with hardcoded SHA-256 verification, zero shell interpolation of inputs, and SARIF 2.1.0 reporting. |

## Quick Start

### CLI Verification

```bash
stellar-signcheck check <tx.xdr.b64> \
  --policy packs/treasury-strict-testnet/policy.toml \
  --network testnet \
  --format human
```

### GitHub Actions Gate

```yaml
- name: Verify unsigned Stellar XDR
  uses: StellarSigncheck/signcheck-action@v0.1.0
  with:
    xdr-path: path/to/tx.xdr.b64
    policy-pack: treasury-strict-testnet
    network: testnet
```

## Security and Trust Boundaries

- **Offline-first and read-only by default:** Never requests, parses, or stores Stellar secret keys (`S...`).
- **Fail-closed network pinning:** Network-pinned packs fail closed (`exit 3` when network context is omitted, `exit 2` / `SC-POLICY-001` on network mismatch).
- **CAP-85 offline boundary:** Offline checks cannot resolve CAP-85 external executable Wasm hashes and fail closed (`SC-CAP85-001`).
- **Verified artifacts:** All release binaries and curated policy packs are verified against published SHA-256 checksums.

## Roadmap (`v0.2.0` Planned)

The following capabilities are planned for `v0.2.0` and are not shipped in `v0.1.0`:

- Offline transaction `diff` command for comparing unsigned XDR payloads.
- Opt-in `--rpc-url` enrichment, including CAP-85 external executable Wasm hash resolution.
