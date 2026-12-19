# User Guide (English)

Guide for building and running **COSMIC Desktop Environment** (`epoch-1.12.0`) on **Void Linux** and its glibc derivatives using the templates in the `t4n-cosmic` repository.

## Explanation

`t4n-cosmic` holds 32 `xbps-src` templates to build COSMIC Desktop from source:

- Compositor and session: `cosmic-comp`, `cosmic-session`.
- Core apps: `cosmic-applets`, `cosmic-applibrary`, `cosmic-bg`, `cosmic-edit`, `cosmic-files`, `cosmic-icons`, `cosmic-idle`, `cosmic-launcher`, `cosmic-monitor`, `cosmic-notifications`, `cosmic-osd`, `cosmic-osk`, `cosmic-panel`, `cosmic-player`, `cosmic-randr`, `cosmic-screenshot`, `cosmic-settings`, `cosmic-settings-daemon`, `cosmic-sound-theme`, `cosmic-store`, `cosmic-term`, `cosmic-viewer`, `cosmic-wallpapers`, `cosmic-workspaces-epoch`.
- Extras: `cosmic-greeter`, `cosmic-initial-setup`, `cosmic-tweaks`, `xdg-desktop-portal-cosmic`.
- Metapackages: `cosmic-desktop-minimal`, `cosmic-desktop-full`.

All templates have checksums filled in. Templates target **glibc** only (not musl).

Templates are adapted from `https://github.com/oSoWoSo/oco`.

## Requirements

- Void Linux **glibc/musl**, arsitektur `x86_64/aarch64`.
- Base packages: `git`, `base-devel` (for `xbps-src`).
- Internet access (to fetch sources, Cargo crates, and binary bootstrap).
- Enough disk space for sources and build artifacts (at least several GB; 20 GB or more is better).
- Time: building COSMIC from source (Rust) takes a long time.
- Wayland: install GPU drivers before running COSMIC.
  - Intel / AMD: `mesa-dri`.
  - NVIDIA: `nvidia` (proprietary) or `mesa-dri` (nouveau).
- Audio (recommended): `pipewire`, `wireplumber`.
- Session/seat management: `dbus`, `elogind`.
- For `cosmic-store` (optional): `flatpak` and AppStream.

## Step-by-Step Build

Run all commands as a normal user (not root). `xbps-src` asks for your `sudo` password when needed.

### 1. Clone `void-packages` and bootstrap

```bash
git clone --depth=1 https://github.com/void-linux/void-packages.git
cd void-packages
./xbps-src binary-bootstrap
```

### 2. Copy templates from this repository

```bash
cp -r /path/to/t4n-cosmic/srcpkgs/* /path/to/void-packages/srcpkgs/
```

Example if both repos are in `~/`:

```bash
cp -r ~/t4n-cosmic/srcpkgs/* ~/void-packages/srcpkgs/
```

### 3. (Optional) Refresh checksums

Checksums are already filled in. Refresh them only after a version change or source change:

```bash
cd ~/void-packages

for tpl in srcpkgs/cosmic-*/template srcpkgs/xdg-desktop-portal-cosmic/template; do
    grep -q '^distfiles=' "$tpl" || continue
    pkg=$(basename "$(dirname "$tpl")")
    echo "==> Fetching $pkg..."
    ./xbps-src fetch "$pkg"
    xgensum -f "$tpl"
done
```

### 4. Build in order

Build must follow dependency order:

```bash
# 1. Foundation
./xbps-src pkg cosmic-comp
./xbps-src pkg cosmic-icons

# 2. Core components
./xbps-src pkg cosmic-applets
./xbps-src pkg cosmic-applibrary
./xbps-src pkg cosmic-bg
./xbps-src pkg cosmic-edit
./xbps-src pkg cosmic-files
./xbps-src pkg cosmic-idle
./xbps-src pkg cosmic-launcher
./xbps-src pkg cosmic-monitor
./xbps-src pkg cosmic-notifications
./xbps-src pkg cosmic-osd
./xbps-src pkg cosmic-osk
./xbps-src pkg cosmic-panel
./xbps-src pkg cosmic-player
./xbps-src pkg cosmic-randr
./xbps-src pkg cosmic-screenshot
./xbps-src pkg cosmic-session
./xbps-src pkg cosmic-settings-daemon
./xbps-src pkg cosmic-sound-theme
./xbps-src pkg cosmic-term
./xbps-src pkg cosmic-tweaks
./xbps-src pkg cosmic-viewer
./xbps-src pkg cosmic-wallpapers
./xbps-src pkg cosmic-workspaces-epoch
./xbps-src pkg xdg-desktop-portal-cosmic

# 3. Apps that need the components above
./xbps-src pkg cosmic-settings
./xbps-src pkg cosmic-store
./xbps-src pkg cosmic-greeter
./xbps-src pkg cosmic-initial-setup

# 4. Metapackages (always last)
./xbps-src pkg cosmic-desktop-minimal
./xbps-src pkg cosmic-desktop-full
```

### 5. Install

```bash
# Install metapackage (pulls all dependencies)
sudo xbps-install --repository=hostdir/binpkgs cosmic-desktop-minimal
# or the full version:
sudo xbps-install --repository=hostdir/binpkgs cosmic-desktop-full

# Or install manually per package
sudo xbps-install --repository=hostdir/binpkgs \
    cosmic-comp cosmic-session cosmic-settings cosmic-applets \
    cosmic-panel cosmic-bg cosmic-launcher cosmic-files \
    cosmic-term cosmic-edit
```

### 6. Enable services

```bash
# D-Bus (required)
sudo ln -s /etc/sv/dbus /var/service

# elogind (required for session/seat management)
sudo ln -s /etc/sv/elogind /var/service

# PipeWire (recommended for audio)
sudo ln -s /etc/sv/pipewire /var/service
sudo ln -s /etc/sv/wireplumber /var/service
```

Use `sudo ln -sfn` if a service link already exists.

### 7. Reboot and start COSMIC

```bash
sudo reboot
```

`cosmic-greeter` is not stable on Void Linux yet. Use one of these methods:

**Option A — Manual from TTY (simplest):**

```bash
start-cosmic
```

**Option B — Auto-start on TTY login:**

Add to `~/.bash_profile` (bash) or `~/.zprofile` (zsh):

```bash
if [ -z "$WAYLAND_DISPLAY" ] && [ "$XDG_VTNR" -eq 1 ]; then
    exec start-cosmic
fi
```

**Option C — Using LightDM:**

```bash
sudo xbps-install lightdm
sudo ln -s /etc/sv/lightdm /var/service
# Choose the "COSMIC" session from the LightDM menu
```

## Troubleshooting

### Build errors

**`vinstall: cannot find 'LICENSE'`**

COSMIC source files are usually named `LICENSE.md`. Adjust the template:

```bash
ls masterdir/builddir/<pkgname>-1.12.0/ | grep -i license
# Change: vlicense LICENSE
# To:     vlicense LICENSE.md
```

**`build_style=meta is deprecated`**

Use `metapackage=yes` instead:

```bash
sed -i '/^build_style=meta/d' srcpkgs/<pkgname>/template
# Make sure metapackage=yes exists; add it if missing
```

**`Unable to find libclang`**

Happens with packages that use `bindgen` (for example `cosmic-settings`). Add `clang` to `hostmakedepends`:

```text
hostmakedepends="pkg-config cargo rust clang"
```

**`cannot find -linput`**

Missing `libinput`. Add to `makedepends`:

```text
makedepends="... libinput-devel"
```

**`Package oniguruma was not found`**

Happens on `cosmic-edit`. Add to `makedepends`:

```text
makedepends="... oniguruma-devel"
```

**`found a virtual manifest instead of a package manifest`**

Happens with a Cargo workspace. Override `do_install`:

```bash
do_install() {
    vbin target/${RUST_TARGET}/release/${pkgname}
    vlicense LICENSE.md
}
```

See `cosmic-panel` for an example (binary is in `cosmic-panel-bin/`).

**`binary already exists in destination`**

Old build output is still present. Clean and rebuild:

```bash
./xbps-src clean <pkgname> && ./xbps-src pkg <pkgname>
```

**Rust compiler warnings**

Warnings such as `unused variable`, `dead_code`, and `unused import` are harmless. They come from upstream code. A successful build ends with:

```text
Finished `release` profile [optimized] target(s) in Xm Xs
```

### Runtime errors

**COSMIC does not start from TTY**

- Check that `dbus` and `elogind` are active: `ls /var/service`.
- Check that GPU drivers are installed (`mesa-dri`, or `nvidia`).
- Run `start-cosmic` in a TTY and read the error output.

**No audio**

- Check that `pipewire` and `wireplumber` are active.

**Screen or logout problems**

- `cosmic-greeter` is not stable yet. Use `start-cosmic` or LightDM.

## Notes

| Item | Notes |
| --- | --- |
| **Rust toolchain** | Some components need a specific Rust version (see `rust-toolchain.toml` upstream). `xbps-src` uses the toolchain from the template. |
| **GPU** | COSMIC runs on **Wayland only**. |
| **cosmic-greeter** | Not stable on Void Linux — use `start-cosmic`, LightDM, or SDDM. |
| **cosmic-store** | Needs `flatpak` and AppStream; not included in `cosmic-desktop-minimal`. |
| **musl libc** | Templates target **glibc**. musl needs extra patches. |
| **Checksum** | Already filled in. Refresh with `xgensum` after a version change. |
| **Upstream tag** | Most packages use tag `epoch-1.12.0` from `pop-os`. Exception: `cosmic-tweaks` uses tag `0.2.7` from `cosmic-utils`. |

## References

- Template source: https://github.com/oSoWoSo/oco
- Upstream release: https://github.com/pop-os/cosmic-epoch/releases/tag/epoch-1.12.0
- xbps-src Manual: https://github.com/void-linux/void-packages/blob/master/Manual.md
