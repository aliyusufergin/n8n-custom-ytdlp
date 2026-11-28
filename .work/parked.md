# Parked ideas

- **Sigstore verification for codex** (from the AI variant, 2026-11-22). codex release
  assets ship `.sigstore` bundles; the updater could verify them the way it verifies
  yt-dlp's signature. Today codex is pinned by the GitHub asset digest only.
  - Looked at 2026-11-29 and kept parked by the user. `codex-<target>.sigstore` is a legacy
    cosign bundle (`base64Signature`, `cert`, `rekorBundle`). It signs the binary inside the
    tarball, not the tarball. The signer is keyless from
    `https://github.com/openai/codex/.github/workflows/rust-release.yml@refs/tags/rust-vX.Y.Z`
    (issuer `https://token.actions.githubusercontent.com`). There are no GitHub artifact
    attestations for codex.
  - So verifying means downloading and extracting both ~125 MB tarballs whenever codex
    changes, then running `cosign verify-blob` (not on GitHub's runners by default). Merging
    it republishes both images once, like any code push to `main`.
