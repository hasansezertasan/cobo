# Line endings

## `--eol` keeps upstream line endings by default; `lf` rewrites line terminators only

**Id:** 88315d17-55c9-4d69-85b2-65b6feed7866
**Type:** decision
**Status:** active
**Evidence:** confirmed
**Source:** issues #120 and #124; PRs #121 and #226; maintainer interview, 2026-10-28
**Verification:** corroborated
**Revisit when:** the `--eol` option is removed or its default changes

By default (`preserve`), cobo seals a managed block with its upstream line endings untouched, including CRs such as the macOS `Icon[\r]` line. This is a line-ending policy, not a byte-exact copy: trailing LF bytes of the block body are still collapsed to one before sealing (CRs before them stay). Consumers that rewrite line endings (git `eol=lf`, copier's Jinja renderer, EditorConfig) change those bytes, and the block then no longer matches its sealed hash, so `cobo check` reports it as locally modified until the block is dumped again, and the next such rewrite breaks the seal again. `--eol lf` normalizes line terminators (`\r\n`, a CR run before LF, a trailing CR) before sealing, so the seal survives consumers that only normalize line terminators, such as git `eol=lf`. It does not survive tools that turn every CR into LF (Jinja, Prettier, EditorConfig), because `lf` deliberately keeps a lone CR inside a line and those tools rewrite it. The choice is recorded on the lock fragment: a locked dump without `--eol` reuses the policy an existing fragment recorded, and `preserve` is the fallback only for a new output.

**Reason for `lf` keeping lone CRs:** in `Icon[\r]` the CR is a gitignore character-class byte, not a line ending. The first version turned every CR into LF, which split the pattern into `Icon[` and `]` and stopped the macOS icon file being ignored (#124, fixed in #226).

**Reason for `preserve` as the default:** the issue states it as non-breaking, so existing locks and seals stay byte-identical. Whether `lf` as the default was weighed is unknown.

**Rejected alternative:** none recorded for the default itself.

**See:** managed-blocks.md#a-sealed-block-is-never-rewritten-to-survive-a-renderer — 0c0e0cba-a41c-4aaf-aded-76fda373a076 — as of 2026-10-28
