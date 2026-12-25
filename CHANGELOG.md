# Changelog

## 0.1.2 — 2026-12-25

- Load on DSH 0.4.x: widen `engines.dsh` to `>=0.2.1-rc.2 <0.5.0-0`. The old range excluded every
  0.4.0 prerelease, so DSH 0.4.0-alpha.1 skipped the bundle before its code ran.
- Verified against 0.4.0-alpha.1: `SystemPromptService.context(PromptContext)` and its `name`, `order`,
  `interpolate` and `text` fields are unchanged, and order 205 still sits between `HARNESS_SOURCE`
  (200) and `WEB_SURFACE` (210). No code or test change.

## 0.1.1 — 2026-12-14

- Load on DSH 0.3.x: widen `engines.dsh` to `>=0.2.1-rc.2 <0.4.0-0`. The old range excluded every
  0.3.0 prerelease, so DSH 0.3.0-rc.1 skipped the bundle before its code ran.
- Verified against 0.3.0-rc.1: `SystemPromptService.context(PromptContext)` and its `name`, `order`,
  `interpolate` and `text` fields are unchanged, and order 205 still sits between `HARNESS_SOURCE`
  (200) and `WEB_SURFACE` (210). No code or test change.

## 0.1.0 — 2026-11-12

- Initial release: OS, Nix, git-signing and gpg-keyring facts injected as runtime context.
- Zero runtime dependencies; cross-platform probes with a ten-minute cache.
- Unit tests, bilingual documentation and a tag-triggered OIDC release workflow.
