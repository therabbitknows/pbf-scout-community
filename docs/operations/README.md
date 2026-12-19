# PBF Scout Community Public Operations Index

- Status: `PENDING REVIEW`
- Owner: PBF Scout / Wearables
- Audience: contributors and approved operators
- Source base revision: `ce79770`
- Last verified: 2026-12-19 against `origin/main`
- Reviewed revision: `PENDING` until the approved merge revision is recorded

## December 19 source checkpoint

Shared main remains at `ce79770`. Policy PR #1 remains under review. The
documented reference service returned HTTP 200 for health and 503 for
readiness on December 19. Provider configuration and active-session/device
acceptance require separate verification. Keep this index public-safe.

This public repository is canonical only for its public community-app surface.
Private operational records stay in their respective private GitHub
repositories. NotebookLM may use public-safe content or a separately approved,
redacted, product-specific snapshot tied to an immutable revision and complete
manifest with checksums; it has no authority and must not use automatic sync.
GitBook is historical and non-operational. Do not onboard, create, edit,
publish, invite, sync, integrate, subscribe, migrate, import from, or export to
GitBook. Existing private GitBook material must remain private and unchanged;
prior handoffs are historical evidence, never executable instructions. A
reversal requires a new explicit operator decision and separate reviewed
change; none is authorized.

## Minimal handbook pages

1. Start here and public boundary — `AGENTS.md`, `README.md`, and this page.
2. Capture and provider behavior — the architecture and provider sections of
   `README.md`.
3. Voice bridge — `docs/R1_MENTRA_VOICE_BRIDGE.md`.
4. Security, release, and recovery — `SECURITY.md`, `CONTRIBUTING.md`, and the
   repository release history.

This app owns a user-configured Mentra community service. It has no authority
over private hosted services, the R1 Creation, private gateways, Discord
destinations, OddCor inventory, purchases, pricing, Stripe, or fulfillment.
Camera and voice actions remain explicit and bounded; private captures and
transcripts must not enter commits or logs.

Before any NotebookLM use, approve a manifest containing the product name,
source repository, immutable Git revision, exact public-safe included paths,
export date, redaction reviewer role, file count, and SHA-256 checksum for every
file. Never mix private sources into a public notebook or repository.
Acceptance requires diff review, a clean secret-pattern scan, and independent
confirmation that the public/private boundary did not expand. Before merge,
close the PR to roll back; after merge, revert through a reviewed PR.
