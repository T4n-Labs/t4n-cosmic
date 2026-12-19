# Panduan Pengguna (Bahasa Indonesia)

Panduan untuk membangun dan menjalankan **COSMIC Desktop Environment** (`epoch-1.12.0`) di **Void Linux** dan turunannya (glibc) memakai template di repositori `t4n-cosmic`.

## Penjelasan

Repositori `t4n-cosmic` berisi 32 template `xbps-src` untuk membangun COSMIC Desktop dari source:

- Compositor dan session: `cosmic-comp`, `cosmic-session`.
- Aplikasi inti: `cosmic-applets`, `cosmic-applibrary`, `cosmic-bg`, `cosmic-edit`, `cosmic-files`, `cosmic-icons`, `cosmic-idle`, `cosmic-launcher`, `cosmic-monitor`, `cosmic-notifications`, `cosmic-osd`, `cosmic-osk`, `cosmic-panel`, `cosmic-player`, `cosmic-randr`, `cosmic-screenshot`, `cosmic-settings`, `cosmic-settings-daemon`, `cosmic-sound-theme`, `cosmic-store`, `cosmic-term`, `cosmic-viewer`, `cosmic-wallpapers`, `cosmic-workspaces-epoch`.
- Tambahan: `cosmic-greeter`, `cosmic-initial-setup`, `cosmic-tweaks`, `xdg-desktop-portal-cosmic`.
- Metapackage: `cosmic-desktop-minimal`, `cosmic-desktop-full`.

Semua template sudah memiliki checksum yang terisi. Template hanya untuk **glibc** (bukan musl).

Template diadaptasi dari `https://github.com/oSoWoSo/oco`.

## Kebutuhan (Requirement)

- Void Linux **glibc/musl**, arsitektur `x86_64/aarch64`.
- Paket dasar: `git`, `base-devel` (untuk `xbps-src`).
- Koneksi internet (fetch source, crate Cargo, dan binary-bootstrap).
- Ruang disk cukup untuk source dan hasil build (minimal beberapa GB, lebih baik 20 GB ke atas).
- Waktu: build COSMIC cukup lama (kompilasi Rust dari source).
- Wayland: driver GPU harus terpasang sebelum menjalankan COSMIC.
  - Intel / AMD: `mesa-dri`.
  - NVIDIA: paket driver `nvidia` (proprietary) atau `mesa-dri` (nouveau).
- Audio (disarankan): `pipewire`, `wireplumber`.
- Session/seat management: `dbus`, `elogind`.
- Untuk `cosmic-store` (opsional): `flatpak` dan AppStream.

## Langkah Build (Step-by-Step)

Jalankan semua perintah di bawah sebagai user biasa (bukan root). `xbps-src` akan meminta password `sudo` saat perlu.

### 1. Clone `void-packages` dan bootstrap

```bash
git clone --depth=1 https://github.com/void-linux/void-packages.git
cd void-packages
./xbps-src binary-bootstrap
```

### 2. Salin template dari repositori ini

```bash
cp -r /path/to/t4n-cosmic/srcpkgs/* /path/to/void-packages/srcpkgs/
```

Contoh jika kedua repo berada di `~/`:

```bash
cp -r ~/t4n-cosmic/srcpkgs/* ~/void-packages/srcpkgs/
```

### 3. (Opsional) Perbarui checksum

Checksum sudah terisi di template. Perbarui hanya jika versi diubah atau source berubah:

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

### 4. Build berurutan

Build harus mengikuti urutan dependensi:

```bash
# 1. Fondasi
./xbps-src pkg cosmic-comp
./xbps-src pkg cosmic-icons

# 2. Komponen inti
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

# 3. Aplikasi yang butuh komponen di atas
./xbps-src pkg cosmic-settings
./xbps-src pkg cosmic-store
./xbps-src pkg cosmic-greeter
./xbps-src pkg cosmic-initial-setup

# 4. Metapackage (selalu terakhir)
./xbps-src pkg cosmic-desktop-minimal
./xbps-src pkg cosmic-desktop-full
```

### 5. Install

```bash
# Install metapackage (tarik semua dependency)
sudo xbps-install --repository=hostdir/binpkgs cosmic-desktop-minimal
# atau versi lengkap:
sudo xbps-install --repository=hostdir/binpkgs cosmic-desktop-full

# Atau install manual per paket
sudo xbps-install --repository=hostdir/binpkgs \
    cosmic-comp cosmic-session cosmic-settings cosmic-applets \
    cosmic-panel cosmic-bg cosmic-launcher cosmic-files \
    cosmic-term cosmic-edit
```

### 6. Aktifkan services

```bash
# D-Bus (wajib)
sudo ln -s /etc/sv/dbus /var/service

# elogind (wajib untuk session/seat management)
sudo ln -s /etc/sv/elogind /var/service

# PipeWire (sangat disarankan untuk audio)
sudo ln -s /etc/sv/pipewire /var/service
sudo ln -s /etc/sv/wireplumber /var/service
```

Gunakan `sudo ln -sfn` jika service sudah aktif agar tidak error.

### 7. Reboot dan jalankan COSMIC

```bash
sudo reboot
```

`cosmic-greeter` belum stabil di Void Linux. Pilih salah satu cara berikut:

**Cara A — Manual dari TTY (paling sederhana):**

```bash
start-cosmic
```

**Cara B — Auto-start saat login TTY:**

Tambahkan ke `~/.bash_profile` (bash) atau `~/.zprofile` (zsh):

```bash
if [ -z "$WAYLAND_DISPLAY" ] && [ "$XDG_VTNR" -eq 1 ]; then
    exec start-cosmic
fi
```

**Cara C — Menggunakan LightDM:**

```bash
sudo xbps-install lightdm
sudo ln -s /etc/sv/lightdm /var/service
# Pilih session "COSMIC" dari menu login LightDM
```

## Troubleshooting

### Error saat build

**`vinstall: cannot find 'LICENSE'`**

File license di source COSMIC umumnya bernama `LICENSE.md`, bukan `LICENSE`. Sesuaikan template:

```bash
ls masterdir/builddir/<pkgname>-1.12.0/ | grep -i license
# Ganti: vlicense LICENSE
# Jadi:  vlicense LICENSE.md
```

**`build_style=meta is deprecated`**

Terjadi pada metapackage. Ganti dengan `metapackage=yes`:

```bash
sed -i '/^build_style=meta/d' srcpkgs/<pkgname>/template
# Pastikan metapackage=yes sudah ada; tambahkan jika belum
```

**`Unable to find libclang`**

Terjadi pada paket yang memakai `bindgen` (misal `cosmic-settings`). Tambahkan `clang` ke `hostmakedepends`:

```text
hostmakedepends="pkg-config cargo rust clang"
```

**`cannot find -linput`**

Missing `libinput`. Tambahkan ke `makedepends`:

```text
makedepends="... libinput-devel"
```

**`Package oniguruma was not found`**

Terjadi pada `cosmic-edit`. Tambahkan ke `makedepends`:

```text
makedepends="... oniguruma-devel"
```

**`found a virtual manifest instead of a package manifest`**

Terjadi pada Cargo workspace. Override `do_install`:

```bash
do_install() {
    vbin target/${RUST_TARGET}/release/${pkgname}
    vlicense LICENSE.md
}
```

Lihat `cosmic-panel` sebagai contoh (binary di `cosmic-panel-bin/`).

**`binary already exists in destination`**

Sisa build sebelumnya masih ada. Bersihkan lalu build ulang:

```bash
./xbps-src clean <pkgname> && ./xbps-src pkg <pkgname>
```

**Warning compiler Rust**

Warning `unused variable`, `dead_code`, `unused import` tidak perlu dikhawatirkan. Itu dari kode upstream. Build sukses diakhiri dengan:

```text
Finished `release` profile [optimized] target(s) in Xm Xs
```

### Error saat runtime

**COSMIC tidak mau start dari TTY**

- Pastikan `dbus` dan `elogind` sudah aktif: `ls /var/service`.
- Pastikan driver GPU terpasang (`mesa-dri`, atau `nvidia`).
- Cek log: jalankan `start-cosmic` di TTY dan baca output error.

**Tidak ada suara**

- Pastikan `pipewire` dan `wireplumber` aktif.

**Layar/logout bermasalah**

- `cosmic-greeter` belum stabil. Gunakan `start-cosmic` atau LightDM.

## Catatan Penting

| Item | Keterangan |
| --- | --- |
| **Rust toolchain** | Beberapa komponen butuh versi Rust spesifik (lihat `rust-toolchain.toml` di source). `xbps-src` memakai toolchain dari template. |
| **GPU** | COSMIC **hanya berjalan di Wayland**. |
| **cosmic-greeter** | Belum berfungsi stabil di Void Linux — gunakan `start-cosmic` atau LightDM/SDDM. |
| **cosmic-store** | Butuh `flatpak` dan AppStream; tidak disertakan di `cosmic-desktop-minimal`. |
| **musl libc** | Template dibuat untuk **glibc**. Untuk musl perlu patch tambahan. |
| **Checksum** | Sudah terisi. Perbarui dengan `xgensum` setelah versi diubah. |
| **Upstream tag** | Sebagian besar memakai tag `epoch-1.12.0` dari repo `pop-os`. Pengecualian: `cosmic-tweaks` memakai tag `0.2.7` dari `cosmic-utils`. |

## Referensi

- Sumber template acuan: https://github.com/oSoWoSo/oco
- Upstream release: https://github.com/pop-os/cosmic-epoch/releases/tag/epoch-1.12.0
- xbps-src Manual: https://github.com/void-linux/void-packages/blob/master/Manual.md
