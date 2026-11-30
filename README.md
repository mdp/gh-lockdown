# gh-lockdown

Sandbox for testing two things before applying them to `rotp`:

1. **Locked `main`** — no direct pushes, no force pushes, no deletion, one
   approval and a green `guard` check required, rules enforced for admins too.
2. **Signed-tag release gate** — `.github/workflows/release.yaml` runs on
   `v*.*.*` tags and succeeds only when the tag is an annotated tag whose SSH
   signature verifies against the public key hard-coded in `ALLOWED_SIGNERS`.

## Signing a release tag

```sh
git config gpg.format ssh
git config user.signingkey ~/.ssh/gh-lockdown_ed25519
git tag -s v0.1.0 -m "v0.1.0"
git push origin v0.1.0
```
