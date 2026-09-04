# Building and Contributing

SaveState Desktop is released under GPL-3.0-only. Contributions are welcome through GitHub pull requests.

## Build requirements

- Windows 10 or Windows 11 on x64
- Node.js 22
- Stable Rust toolchain
- Windows prerequisites for Tauri v2

## Local validation

From the repository root:

```powershell
npm ci
npm run bundle:kopia
node --check src/app.js
node --check scripts/bundle-kopia.mjs
cargo fmt --manifest-path src-tauri/Cargo.toml --all -- --check
cargo test --manifest-path src-tauri/Cargo.toml
cargo check --release --manifest-path src-tauri/Cargo.toml
```

`bundle:kopia` downloads the pinned Kopia build and verifies its SHA-256 hash before bundling it.

## Contribution rules

1. Create a focused branch from `main`.
2. Keep credentials, customer data, personal paths, logs, and private operational runbooks out of commits.
3. Add or update tests for behavior changes.
4. Run the validation commands above.
5. Describe user-visible impact, security implications, and completed validation in the pull request.

Authentication, encryption, updater, storage-authorization, CI, and build-script changes require especially careful review.

By contributing, you agree that the contribution is licensed under GPL-3.0-only. The license does not grant permission to represent a fork as an official SaveState product. Read [`TRADEMARKS.md`](https://github.com/SaveState-Cloud/savestate-desktop/blob/main/TRADEMARKS.md).

## Release boundary

Local `npm run build` creates unsigned local installers. Production releases are made from semantic-version tags contained in `main` by the protected release workflow. The workflow builds once, publishes the same installer bytes to the release destinations, and records checksums and provenance.

Do not commit or request updater signing keys, storage credentials, or infrastructure secrets. Those belong only in protected CI secret storage.

## Security reports

Do not submit an undisclosed vulnerability in a public issue or pull request. Use [private vulnerability reporting](https://github.com/SaveState-Cloud/savestate-desktop/security/advisories/new).

Read [`CONTRIBUTING.md`](https://github.com/SaveState-Cloud/savestate-desktop/blob/main/CONTRIBUTING.md) for the source-of-truth contribution policy.

