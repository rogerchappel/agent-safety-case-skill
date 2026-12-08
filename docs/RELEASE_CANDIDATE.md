# Release Candidate Notes

## Classification

ship

The classification means the current `main` source passes the repository's release-readiness checks and local release verification. It is not an approval to publish, a claim that a release has been published, or a guarantee about behavior outside the documented limits below.

## Verification

- `npm run release:check`

### 2026-12-09 local verification

- Result: **passed** on the fetched `origin/main` source (`7a680baaeb6ef67f3efdf7c0aa79f328a76b67a0`).
- Evidence: local command output from this review; the release gate reported `release readiness ok`, 30 tests passed (0 failed), CLI help and fixture smoke succeeded, and package-bin verification plus `npm pack --dry-run` succeeded (21 packed files).
- Scope: one local run on the review host. This is not a GitHub Actions result or a published release; the CI workflows separately run checks on Node.js 20–26 for PRs and pushes to `main`.

## Known Limits

- Deterministic parser only.
- Conservative warning terms.
- Local fixtures only.

## RC Review Delta

- Opened for release-candidate review on 2026-07-04 after main bootstrap push.
