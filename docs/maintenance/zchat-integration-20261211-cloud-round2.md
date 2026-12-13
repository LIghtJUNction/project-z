# zchat registration: Cloud recheck, 2026-12-11 (round 2)

Source: project-z PR #11 at `0f82b5a949b36cf3748895a9474fdc5c03bd9efa`. This record does not claim a synchronized or merge-ready aggregate.

## Checkout repair

The selected Cloud clone had an interrupted checkout of `OniMods/tools/OniHarness`: only `.git` existed and tracked files appeared deleted. Restored missing files from its already recorded commit, without changing any gitlink. Both nested repositories now report clean:

- Jlib: `315a4806e52dabc3d32886cd7f458b3e43d4b4b9`
- OniHarness: `3618c90a6a300318186264b17d46f9d6ab44c5a0`

The prior missing-current-revision/Jlib and dirty-OniHarness symptoms are no longer current blockers. No third-party or archived remote was written.

## Remaining source gates

Re-ran `python3 scripts/project_z.py check` and `resolve --all` with the Cloud Rust 1.100 client. Both returned 1; resolution still stops during prerequisite validation, before Cargo. Recorded SSMCP `83ae9113f10c86709404ebb4ea0cf6307ca31b2f` retains version+Git development selectors for internal packages. The check also identifies stale zchat locks (zcall, zconv, zgpui, zmcpio, zplugin/macros, zsys) and the zuse writer's zgpui lock.

Fetched current default branches read-only for comparison:

- ssmcp: `152131c660e23c81caca7db4aa5d30a32038df6f` (0.21.1, versus recorded 0.10.61); its current manifest no longer declares those old internal edges. This broad application change requires its actual consumer/CLI/service acceptance, not a mechanical gitlink replacement.
- zchat: `56adc9c6fd9f05d9aad21a122565128053dd8125`; compared with recorded `8da8def04b0529a6f9a03709be8e043f043ea57b`, only the zmcpio lock changes. Its other old provider locks still need a real consumer refresh and validation.
- zuse: `4fec4d91c82682ff2ec9033054951ed56550697f`; its writer lock now uses zgpui `bd482f6868718b9766840db8ac5a04031ee4ea9d`, but the component delta is 39 files and needs application validation before aggregate acceptance.

No source guards were changed, no arbitrary lock text was substituted, and no unverified component/gitlink update is included with this record.

## Independent zplugin prerequisite

Draft zplugin #6 now integrates current main at `6ed9e4f7e00823fba84bcb1a5f2dd48bdbe5231e`. Linux source, native, feature, Python, real Wasm, clean registry projection/package and publish-dry-run checks passed without upload. Its draft status is unchanged.

Actual published zplugin 0.3.1 still requires optional Wasmi =2.0.0; fresh registry resolution with wasm enabled fails because that version is yanked. Wasmi 2.0.3 is available. A successful local package does not replace the existing registry artifact. The candidate must first receive an explicit draft-ready/merge decision and a separately authorized, verified new paired zplugin-macros/zplugin release (next patch 0.3.2, macros first). Downstream consumers then need real Git/lock propagation. No release, draft conversion or aggregate merge was performed in this round.
