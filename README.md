# Oath Wallet security review

Oath’s maintainers commissioned this **Codex-led review** of the public wallet source.
The review is **in progress**. Findings and tests apply to the source revisions and environments named in each report.

[Review report](review/REPORT.md) · [Findings](findings) · [Coverage](scope/inventory.json) · [Checklist](review/ACCEPTANCE.md) · [Test runs](https://github.com/OathWallet/oath-wallet-security-review/actions) · [Latest wallet releases](https://github.com/OathWallet/oath-wallet/releases)

**Review target:** [Oath Wallet 5.0.2 (104)](https://github.com/OathWallet/oath-wallet/releases/tag/v5.0.2-build104), released source commit `7ffd0f449c3312d9fafd01eda59c6b9eb813f9ca`. Apple approval was confirmed on 5 November 2026. [Publication status for build 104](review/CURRENT-PUBLICATION.md) distinguishes that release from the exact source commits tested in this review. The build-104 series began at `0b1b4aeabf01d03bc417f00d4eb022a5bb0c049d`; its inventory and historical results remain pinned. [Review series and validation](review/RELEASE-5.0.2-104.md) · [Pinned source manifest](scope/source.json) · [Historical build-103 checkpoints](review/RELEASE-5.0.1-103.md).

## [Review checkpoints](CHECKPOINTS.md)

## Reproduce

Use an isolated machine with Xcode 27.1, Swift 6.4 and Python 3.14.7.
Local exploratory runs used Xcode 27.0; each run records its actual toolchain.
The optional aezeed `--rebuild` proof requires Xcode 27.0 (27A266a), matching
the archive provenance. Omitting that flag verifies recorded hashes only.
Package downloads require network access; opt-in live-chain tests are not enabled.
No signing certificate, provider credential, real wallet or App Store access is needed.

```sh
python3 scripts/checkout.py
python3 scripts/request-lifetime.py .work/source --output .work/request-lifetime --scratch .work/request-build
python3 scripts/watcher-lifetime.py .work/source --output .work/watcher-lifetime --scratch .work/watcher-build
python3 scripts/cleanup-lifetime.py .work/source --output .work/cleanup-lifetime --scratch .work/cleanup-build
python3 scripts/auth-boundary.py .work/source --output .work/auth-boundary --scratch .work/auth-build
python3 scripts/link-boundary.py .work/source --output .work/link-boundary --scratch .work/link-build
python3 scripts/link-metadata.py .work/source --output .work/link-metadata --scratch .work/link-metadata-build
python3 scripts/response-routing.py .work/source --output .work/response-routing --scratch .work/response-routing-build
python3 scripts/history-atomicity.py .work/source --output .work/history-atomicity --scratch .work/history-atomicity-build
python3 scripts/history-generation.py .work/source --output .work/history-generation --scratch .work/history-generation-build
python3 scripts/relay-early-replies.py .work/source --output .work/early --scratch .work/early-build
python3 scripts/svg-reference-graph.py .work/source --output .work/svg --scratch .work/svg-build
python3 scripts/artwork-host-policy.py .work/source --output .work/hosts --scratch .work/hosts-build
python3 scripts/bitcoin-psbt-size.py .work/source --output .work/psbt --scratch .work/psbt-build
python3 scripts/bitcoin-parent-budget.py .work/source --output .work/fetch --scratch .work/fetch-build
python3 scripts/bundled-artwork.py .work/source --output .work/resources
python3 scripts/caip-boundary.py .work/source --output .work/caip-boundary --scratch .work/caip-build
python3 scripts/namespace-boundary.py .work/source --output .work/namespace-boundary --scratch .work/namespace-boundary-build
python3 scripts/session-expiry.py .work/source --output .work/session-expiry --scratch .work/session-expiry-build
python3 scripts/swap-approval.py .work/source --output .work/approval-after --scratch .work/approval-after-build
python3 scripts/swap-progress.py .work/source --output .work/swap-after --scratch .work/swap-after-build
python3 scripts/permission-batch-races.py .work/source --output .work/batch-after --scratch .work/batch-after-build
python3 scripts/permission-readback.py .work/source --output .work/readback-after --scratch .work/readback-after-build
python3 scripts/evm-response-boundary.py .work/source --output .work/evm-evidence/after --scratch .work/evm-after-build
python3 scripts/inventory.py .work/source --output scope/inventory.json
python3 -m unittest discover -s tests -p 'test_*.py'
sh scripts/parser-check.sh .work/source .work/parser
python3 scripts/run.py .work/source OathCloudBackup
python3 scripts/run.py .work/source OathDiagnostics
python3 scripts/run.py .work/source OathDatabase
python3 scripts/run.py .work/source OathBitcoin
python3 scripts/run.py .work/source OathAnkr
python3 scripts/run.py .work/source OathAezeed
python3 scripts/run.py .work/source OathWalletHandoff
python3 scripts/relay-envelope-check.py .work/source --output /tmp/relay-evidence
python3 scripts/response-topic-check.py .work/source --output /tmp/topic-evidence
python3 scripts/uri-boundary-check.py .work/source --output /tmp/uri-evidence
python3 scripts/pairing-link-check.py .work/source --output /tmp/uri-evidence
python3 scripts/ton-properties.py .work/source --output /tmp/ton-evidence --scratch .work/ton-properties
python3 scripts/solana-properties.py .work/source --output /tmp/solana-evidence --scratch .work/solana-properties
python3 scripts/tron-properties.py .work/source --output /tmp/tron-evidence --scratch .work/tron-properties
python3 scripts/diagnostic-modes.py .work/source --package OathAnkr --output .work/diagnostic-ankr --scratch .work/diagnostic-build/ankr
python3 scripts/diagnostic-modes.py .work/source --package OathDiagnostics --output .work/diagnostic-trace --scratch .work/diagnostic-build/trace
python3 scripts/refresh-cancellation.py .work/source --output .work/cancellation-after --scratch .work/cancellation-after-build
python3 scripts/aezeed-primitives.py .work/source --expected-commit 2eef5a4912ce1680cd174c7596471620ffcf129e --output /tmp/aezeed-primitives
python3 scripts/aezeed-provenance.py .work/source --expected-commit 2eef5a4912ce1680cd174c7596471620ffcf129e --output /tmp/aezeed-provenance
python3 scripts/ton-authorization.py .work/source --output /tmp/ton-authorization --scratch .work/ton-authorization
python3 scripts/run.py .work/source scanner
python3 scripts/run.py .work/source wallet-links
python3 scripts/run.py .work/source scanner-lifecycle
python3 scripts/run.py .work/source walletconnect-sdk
python3 scripts/run.py .work/source walletconnect-verify
python3 scripts/run.py .work/source security
python3 scripts/run.py .work/source cloud-restore
python3 scripts/run.py .work/source build
```

`scripts/run.py --help` lists the additional authorization harnesses. Those
harnesses replace hardware, networking and some derivation adapters with
fixtures: their outcomes do not establish end-to-end iOS signing behavior.
Read the original harness headers and the report before interpreting a pass.

For the baseline parser reproduction, check out the baseline commit separately
and run `parser-check.sh` against it. The object-limit assertion must fail there;
it must pass on the repaired revision. The parser harness compiles the actual
production files, without rewriting them.

## Evidence and claims

Findings retain the original defect, reproduction and fix. Results record exit status and skipped-test
summaries. A passing command may include explicitly skipped live/runtime tests.
Local logs are sanitized for paths before publication. GitHub artifacts are
retained for 90 days; release bundles preserve selected evidence longer.

No workflow deploys the app, uses production secrets or runs on a self-hosted
runner. Public PR checks use disposable GitHub-hosted machines and read-only
tokens. Changes after a reviewed commit require another review.

## Responsible use

All test credentials are public synthetic fixtures. Never fund them or supply
real credentials to these tests. Report newly discovered exploitable issues
through the application's [private reporting channel](https://github.com/OathWallet/oath-wallet/security/advisories/new).
Technical details should accompany tested fixes.

## Progress evidence release

The [historical progress 26 snapshot](https://github.com/OathWallet/oath-wallet-security-review/releases/tag/review-4.1.15-build100-progress26)
is a prerelease, not a completed audit. It identifies the original baseline and
fixed source target and attaches sanitized logs, result records and SHA-256
checksums. Failed attempts remain included. Workflow runs after the snapshot
are additional evidence; they do not retroactively change its coverage claims.

Package runs isolate each XCTest case in its own host process and retain its
actual skipped/passed/failed output. Swift Testing runs separately. Earlier
Swift parallel xUnit files remain in evidence, but their missing skip markers
must not be read as zero skipped tests; see the reporting correction in
`review/READ-NOTES.md`. No passing command converts an opt-in skip into evidence.


## Aezeed dependency reproduction

The workflow pins Go 1.26.5. From the audit root after checkout:

```sh
reviewed=$(python3 -c "import json; print(json.load(open('scope/source.json'))['reviewed_commit'])")
python3 scripts/go-source-inventory.py .work/source "$reviewed" .work/aezeed-source-inputs.json
python3 scripts/go_advisory_triage.py evidence/bridge/osv-go.json .work/aezeed-source-inputs.json .work/advisory-triage.json
python3 scripts/aezeed-repairs.py .work/source --expected-commit "$reviewed" --output .work/aezeed-paired
python3 scripts/aezeed-primitives.py .work/source --expected-commit "$reviewed" --output .work/aezeed-primitives
bash .work/source/Tools/AezeedBridge/test.sh
```

The committed OSV snapshot makes that classification replayable; CI also obtains
and preserves a fresh snapshot. Any new unresolved affected import fails triage.
For wordlist comparison, clone the pinned Wallet Core revision in
`scope/upstream-wallet-core.json`, then run
`python3 scripts/compare-aezeed-wordlists.py .work/source <WALLET_CORE> .work/wordlists.json`
from the audit root. The module inventory does not establish historical archive
identity or manually-reviewed coverage.

## Child-derivation reproduction

The [upstream child-derivation review](review/CHILD-DERIVATION-REVIEW.md) includes
actual C tests under memory/undefined-behavior sanitizers, an independently written
HMAC/integer oracle, and pinned public SLIP-0010 vectors. It separates passing
derivation cases from two API hazards (source repairs added in progress 15) and gives a clean-checkout
command. These results cover the tested source paths and constructor
reachability. The full wallet audit remains incomplete.

Progress 14 adds [multisig recovery review and mutations](review/MULTISIG-RECOVERY-REVIEW.md)
and [constructor/entropy-lifetime experiments](review/CONSTRUCTOR-LIFETIME-RESULTS.md).
Their original dependency failures remain preserved and distinct from later
source-repair regressions and the passing positive tests.

## Dependency source-repair follow-up

Four confirmed Core API/lifetime defects now have [tested source patches and
identical before/after evidence](review/CORE-SOURCE-REPAIRS.md). They are not yet
incorporated into Oath’s shipped frameworks; integration and the whole-wallet
review remain incomplete. No App Store upload was performed.

Progress 16 adds a [fifth tested Core repair and full native suites](review/CORE-NATIVE-AND-EXTENDED-KEY.md):
the same 94-case extended-key corpus has 21 failures before repair and none after;
2,363 upstream C++ tests and 113 C checks pass. Apple framework integration is
still outstanding. The [advisory gate correction](review/ADVISORY-GATE.md) retains
raw scanner findings and binds classification to the exact selected build graph.
That progress-16 snapshot recorded 7,679 outstanding items.

Progress 17 adds [three repaired aezeed dependency APIs and rebuilt archives](review/AEZEED-DEPENDENCY-REPAIRS.md),
merged in application PR 10. Identical before/after regressions, independent
primitive checks, host tests and generic iOS compilation pass. Current coverage
and missing exact-target checks remain explicit in the completion ledger.
