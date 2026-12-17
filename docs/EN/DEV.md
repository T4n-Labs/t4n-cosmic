# Developer Guide (English)

Notes for developers working on the **t4n-cosmic** repository (`xbps-src` templates for COSMIC Desktop).

## Repository Scope

`t4n-cosmic` is a collection of `xbps-src` templates for COSMIC Desktop (`epoch-1.12.0`). Templates are copied into `void-packages/srcpkgs/` for building.

Current structure:

```text
t4n-cosmic/
├── docs/
│   ├── INDEX.md
│   ├── EN/{USER,DEV}.md
│   └── ID/{USER,DEV}.md
├── srcpkgs/
│   ├── cosmic-<name>/template
│   └── xdg-desktop-portal-cosmic/template
├── LICENSE
└── README.md
```

Total: 32 packages in `srcpkgs/`.

## Template Anatomy

Example template:

```text
# Template file for 'cosmic-comp'
pkgname=cosmic-comp
version=1.12.0
revision=1
build_style=cargo
configure_args="--no-default-features --features logind"
hostmakedepends="just pkg-config rust-std"
makedepends="eudev-libudev-devel libseat-devel libxkbcommon-devel libinput-devel
 pixman-devel libgbm-devel libdisplay-info-devel"
short_desc="Compositor for the COSMIC desktop environment"
maintainer="gh0st4n <darskevoid@gmail.com>"
license="GPL-3.0-only"
homepage="https://github.com/pop-os/cosmic-comp"
distfiles="https://github.com/pop-os/cosmic-comp/archive/refs/tags/epoch-${version}.tar.gz"
checksum=...
```

Key fields:

- `version`: upstream version without the `epoch-` prefix (except `cosmic-tweaks`).
- `revision`: bump when the template changes (not when the upstream version changes).
- `build_style`: `cargo`, or `metapackage="yes"` for metapackages.
- `hostmakedepends`, `makedepends`, `depends`: build and runtime dependencies.
- `distfiles`: source tarball URL; most use `epoch-${version}`.
- `checksum`: tarball sha256; always refresh with `xgensum` after changing version or distfiles.

## Repository Conventions

- Maintainer: `gh0st4n <darskevoid@gmail.com>`.
- Target: Void Linux **glibc**, `x86_64`.
- Template license follows upstream (mostly `GPL-3.0-only`).
- Main upstream: `pop-os/cosmic-*`, tag `epoch-1.12.0`.
- Exception: `cosmic-tweaks` from `cosmic-utils/cosmic-tweaks`, version `0.2.7`, plain `${version}` tag (no `epoch-`).
- Metapackages use `metapackage="yes"` and `skip_extraction=yes` (not `build_style=meta`).

## Per-Package Support Files

Some packages have extra files that are copied into `void-packages` with the template:

- `patches/`: upstream patches, for example `cosmic-applets/patches/remove_cosmic_store.patch`, `cosmic-viewer/patches/use-system-libs.patch`, `cosmic-greeter/patches/*`.
- `files/`: installed files, for example `cosmic-greeter/files/` (runit service, PAM, config), `cosmic-session/files/cosmic.session.gsettings.override`, `cosmic-settings-daemon/files/custom`.
- `INSTALL` / `REMOVE`: xbps hooks for `cosmic-greeter`.
- `update`: `xbps-src` `update-check` script (present in 31 non-metapackage packages). Format:

```sh
site="https://github.com/pop-os/cosmic-comp/tags"
pattern="archive/refs/tags/epoch-\K[\d.]+(?=\.tar\.gz)"
```

When adding a new package from `pop-os`, create an `update` script with the same pattern. For `cosmic-tweaks`, set `site` and `pattern` to `cosmic-utils/cosmic-tweaks`.

## Adding a New Package

1. Create `srcpkgs/<name>/template`.
2. Fill in all required fields.
3. Use tag `epoch-${version}` for `pop-os`. Adjust if the upstream is different.
4. Run `./xbps-src fetch <name>` then `xgensum -f srcpkgs/<name>/template`.
5. Build: `./xbps-src pkg <name>`. Check it ends with `Finished release profile`.
6. Add it to the matching metapackage `depends` (`cosmic-desktop-minimal` / `cosmic-desktop-full`) if needed.
7. Update `README.md` (structure/package count) and `docs/` if needed.

## Updating the Upstream Version

Short workflow:

1. Change `version=` in the template (or use the result of `./xbps-src update-check <pkg>`).
2. `./xbps-src fetch <pkg>` then `xgensum -f srcpkgs/<pkg>/template`.
3. Reset `revision=1` (when the version increases).
4. Build and test: `./xbps-src pkg <pkg>`.
5. If the new version needs different patches, update `patches/`.

## Build Troubleshooting (Dev Notes)

Common errors and quick fixes:

- `vinstall: cannot find 'LICENSE'` → upstream uses `LICENSE.md`; change `vlicense`.
- `build_style=meta is deprecated` → replace with `metapackage="yes"`.
- `Unable to find libclang` → add `clang` to `hostmakedepends` (packages with `bindgen`, e.g. `cosmic-settings`).
- `cannot find -linput` → add `libinput-devel` to `makedepends`.
- `Package oniguruma was not found` → add `oniguruma-devel` to `makedepends` (`cosmic-edit`).
- `found a virtual manifest instead of a package manifest` → Cargo workspace; override `do_install` (see `cosmic-panel`).
- `binary already exists in destination` → `./xbps-src clean <pkg>` then rebuild.

See `docs/EN/USER.md` for full details on each error.

## Local Testing

```bash
cd ~/void-packages
./xbps-src pkg <pkgname>
./xbps-src clean <pkgname>
```

Always build inside a separate `void-packages` checkout (this repository does not run `xbps-src` itself). Do not commit `masterdir/`, `hostdir/`, or build output.

## COSMIC Configuration (Planned)

This section is reserved for COSMIC configuration to be added to this repository later. Initial plan:

- Default COSMIC configuration (for example panel, dock, theme, shortcuts) as reference files.
- A script to install the configuration for users.
- Components customized by T4n-Labs (for example `cosmic-tweaks`, `cosmic-session`, `cosmic-settings-daemon`).

No configuration files exist in this repository yet. When adding them, place them in a separate folder (for example `configs/`) and document them in `docs/ID/DEV.md` and `docs/EN/DEV.md`.

## Pre-Commit Checklist

- [ ] Template passes `./xbps-src pkg <pkgname>`.
- [ ] Checksum refreshed with `xgensum`.
- [ ] `revision` bumped when the template changes.
- [ ] Support files (`patches/`, `files/`, `INSTALL`, `REMOVE`, `update`) are included.
- [ ] `README.md` and `docs/` updated for new packages or behavior changes.
- [ ] Upstream licenses are respected.

## Attribution

Templates adapted from `https://github.com/oSoWoSo/oco`. Base conventions from Void Linux `void-packages` (`xbps-src`). COSMIC source from `pop-os/cosmic-epoch`.
