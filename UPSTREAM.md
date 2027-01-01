# Where this code comes from

VMmac is based on a copy (not a GitHub fork) of [UTM](https://github.com/utmapp/UTM).

- Version: `v5.0.9-2`
- Commit: `3d4b8d8cb1ce93a8b1a9610695c12487685f0c15`
- Copied: 2027-01-01

## Differences from that commit

- Left out: `.git`, `.claude/`, `.agents/`, `.opencode/`, `CLAUDE.md`, `AGENTS.md`.
- Moved `.github/workflows/*` and `.github/FUNDING.yml` to
  `Documentation/upstream-workflows/`, so GitHub does not run them here.
- `scripts/build_utm.sh` and `scripts/package_mac.sh` use the bundle ID prefix
  `com.vmmac` (override with `PRODUCT_BUNDLE_PREFIX`), so the app does not share
  settings or storage with an installed UTM.
- `.gitignore` also ignores `Sysroot-*.zip` and `/build/`.
- Replaced `README.md`. UTM's original is `Documentation/UTM-README.md`, with its
  relative links adjusted.
- Added this file.

## Obligations when distributing

- UTM is Apache-2.0: keep `LICENSE` and the copyright notices, and mark changed files.
  Apache-2.0 does not grant rights to UTM's name or trademarks, so a released
  product needs its own name, icon and bundle identifiers.
- UTM uses GPL/LGPL components (see the License section of
  `Documentation/UTM-README.md`), including
  QEMU and DXMT. Releases that include them must meet those licences, including
  making the corresponding source available.
- D3DMetal is an Apple component. Confirm the right to redistribute it before
  shipping it. DXMT is the DirectX 11 alternative.

## Updating

Upstream fixes do not arrive automatically. Compare the commit above with a newer
UTM tag, apply the changes, then update this file.
