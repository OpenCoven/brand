# Changelog

## 1.1.0 — 2026-12-31

- Made Coven Lavender the only accent. Action, focus and presence are `#6859AC` on light surfaces (white text, 5.81:1) and `#9386D0` on dark (`#050409` text, 6.38:1). Hover is `#5C4E97` (7.02:1) and `#A095D6` (7.55:1).
- Retired the electric violet family: `#8E3DFF`, `#7A22EE`, `#6410CC`, `#6E19DA`, `#B991FF`, `#C9A7FF`, and the light presence `#5E2A8A`. Token names are unchanged.
- Aligned DESIGN.md's lavender scale with the profile. The social images still carry the retired hood mark, a violet glow and violet text; they need a redesign, not a recolor, and are left for a follow-up.

## Unreleased (folded into 1.1.0)

- Clarified that `web/profile.json`, `web/profile.css`, and `web/assets/mark.svg` are the single canonical public-web profile authority.
- Added fail-closed validation against parallel stable/canonical manifests and reserved `web/tokens.*` aliases.

## 1.0.0 — 2026-08-30

- Ratified the canonical flat crown/lotus mark for public web surfaces.
- Added framework-neutral light/dark/system semantic tokens.
- Added accessible action, presence, success, pending, blocked, and evidence states.
- Added typography, fluid type, spacing, radius, density, motion, forced-colors, imagery, and voice contracts.
- Added a machine-readable manifest, responsive specimen, migration notes, package exports, and deterministic validation.
- Deprecated the independent legacy `ui/*.css` token interpretations in favor of `web/profile.css`.
