# Panduan Pengembang (Bahasa Indonesia)

Catatan untuk developer yang mengembangkan repositori **t4n-cosmic** (template `xbps-src` COSMIC Desktop).

## Lingkup Repositori

`t4n-cosmic` adalah kumpulan template `xbps-src` untuk COSMIC Desktop (`epoch-1.12.0`). Templat ini disalin ke `void-packages/srcpkgs/` untuk build.

Struktur saat ini:

```text
t4n-cosmic/
├── docs/
│   ├── INDEX.md
│   ├── EN/{USER,DEV}.md
│   └── ID/{USER,DEV}.md
├── srcpkgs/
│   ├── cosmic-<nama>/template
│   └── xdg-desktop-portal-cosmic/template
├── LICENSE
└── README.md
```

Total: 32 paket di `srcpkgs/`.

## Anatomi Template

Contoh template:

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

Field penting:

- `version`: versi upstream tanpa prefix `epoch-` (kecuali `cosmic-tweaks`).
- `revision`: naikkan saat template berubah (bukan saat versi upstream naik).
- `build_style`: `cargo`, atau `metapackage="yes"` untuk metapackage.
- `hostmakedepends`, `makedepends`, `depends`: dependensi build dan runtime.
- `distfiles`: URL tarball sumber; mayoritas memakai `epoch-${version}`.
- `checksum`: sha256 tarball; selalu perbarui dengan `xgensum` setelah mengubah versi/distfiles.

## Konvensi Repositori

- Maintainer: `gh0st4n <darskevoid@gmail.com>`.
- Target: Void Linux **glibc**, `x86_64`.
- Lisensi template mengikuti upstream (umumnya `GPL-3.0-only`).
- Upstream utama: `pop-os/cosmic-*`, tag `epoch-1.12.0`.
- Pengecualian: `cosmic-tweaks` dari `cosmic-utils/cosmic-tweaks`, versi `0.2.7`, tag `${version}` polos (tanpa `epoch-`).
- Metapackage memakai `metapackage="yes"` dan `skip_extraction=yes` (bukan `build_style=meta`).

## File Pendukung per Paket

Beberapa paket punya file tambahan yang ikut dipertahankan saat copy ke `void-packages`:

- `patches/`: patch upstream, contoh `cosmic-applets/patches/remove_cosmic_store.patch`, `cosmic-viewer/patches/use-system-libs.patch`, `cosmic-greeter/patches/*`.
- `files/`: file yang di-install, contoh `cosmic-greeter/files/` (service runit, PAM, config), `cosmic-session/files/cosmic.session.gsettings.override`, `cosmic-settings-daemon/files/custom`.
- `INSTALL` / `REMOVE`: hook xbps untuk `cosmic-greeter`.
- `update`: skrip `update-check` `xbps-src` (ada di 31 paket non-metapackage). Format:

```sh
site="https://github.com/pop-os/cosmic-comp/tags"
pattern="archive/refs/tags/epoch-\K[\d.]+(?=\.tar\.gz)"
```

Saat menambah paket baru dari `pop-os`, buat `update` dengan pola yang sama. Untuk `cosmic-tweaks`, sesuaikan `site` dan `pattern` ke `cosmic-utils/cosmic-tweaks`.

## Menambah Paket Baru

1. Buat `srcpkgs/<nama>/template`.
2. Isi semua field wajib.
3. Pakai tag `epoch-${version}` untuk `pop-os`. Jika upstream lain, sesuaikan.
4. Jalankan `./xbps-src fetch <nama>` lalu `xgensum -f srcpkgs/<nama>/template`.
5. Build: `./xbps-src pkg <nama>`. Pastikan selesai dengan `Finished release profile`.
6. Tambahkan ke `depends` metapackage yang sesuai (`cosmic-desktop-minimal` / `cosmic-desktop-full`) jika perlu.
7. Perbarui `README.md` (struktur/jumlah paket) dan `docs/` bila perlu.

## Memperbarui Versi Upstream

Alur kerja singkat:

1. Ubah `version=` di template terkait (atau pakai hasil `./xbps-src update-check <pkg>`).
2. `./xbps-src fetch <pkg>` lalu `xgensum -f srcpkgs/<pkg>/template`.
3. Naikkan `revision=1` (kembali ke 1 saat versi naik).
4. Build dan uji: `./xbps-src pkg <pkg>`.
5. Jika versi baru butuh patch berbeda, perbarui file di `patches/`.

## Troubleshooting Build (Catatan Dev)

Error umum dan perbaikan cepat:

- `vinstall: cannot find 'LICENSE'` → upstream pakai `LICENSE.md`; ubah `vlicense`.
- `build_style=meta is deprecated` → ganti dengan `metapackage="yes"`.
- `Unable to find libclang` → tambah `clang` ke `hostmakedepends` (paket dengan `bindgen`, misal `cosmic-settings`).
- `cannot find -linput` → tambah `libinput-devel` ke `makedepends`.
- `Package oniguruma was not found` → tambah `oniguruma-devel` ke `makedepends` (`cosmic-edit`).
- `found a virtual manifest instead of a package manifest` → Cargo workspace; override `do_install` (contoh `cosmic-panel`).
- `binary already exists in destination` → `./xbps-src clean <pkg>` lalu build ulang.

Lihat `docs/ID/USER.md` untuk detail lengkap tiap error.

## Pengujian Lokal

```bash
cd ~/void-packages
./xbps-src pkg <pkgname>
./xbps-src clean <pkgname>
```

Selalu build di `void-packages` terpisah (repo ini tidak menjalankan `xbps-src` sendiri). Jangan commit `masterdir/`, `hostdir/`, atau file hasil build.

## Konfigurasi COSMIC (Rencana)

Bagian ini disiapkan untuk konfigurasi COSMIC yang nantinya disertakan di repositori ini. Rencana awal:

- Konfigurasi default COSMIC (misal setting panel, dock, tema, shortcut) sebagai file referensi.
- Skrip instalasi konfigurasi untuk pengguna.
- Komponen dikustomisasi oleh T4n-Labs (misal `cosmic-tweaks`, `cosmic-session`, `cosmic-settings-daemon`).

Belum ada file konfigurasi di repo ini. Saat menambahkannya, letakkan di folder terpisah (misal `configs/`) dan dokumentasikan di `docs/ID/DEV.md` dan `docs/EN/DEV.md`.

## Checklist Sebelum Commit

- [ ] Template lolos `./xbps-src pkg <pkgname>`.
- [ ] Checksum diperbarui dengan `xgensum`.
- [ ] `revision` dinaikkan bila template berubah.
- [ ] File pendukung (`patches/`, `files/`, `INSTALL`, `REMOVE`, `update`) ikut disertakan.
- [ ] `README.md` dan `docs/` diperbarui bila ada paket baru atau perubahan perilaku.
- [ ] Lisensi upstream dihormati.

## Atribusi

Template diadaptasi dari `https://github.com/oSoWoSo/oco`. Konvensi dasar dari Void Linux `void-packages` (`xbps-src`). Kode sumber COSMIC dari `pop-os/cosmic-epoch`.
