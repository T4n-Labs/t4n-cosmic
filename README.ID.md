# t4n-cosmic — Template COSMIC Desktop untuk Void Linux

Template `xbps-src` di bawah naungan **T4n-Labs** untuk membangun **COSMIC Desktop Environment** (`epoch-1.12.0`) di Void Linux dan turunannya.

**Baca dalam:** [English](README.md)

## Penjelasan Singkat

Repositori ini berisi 32 template paket `xbps-src` untuk COSMIC Desktop beserta window manager `cosmic-comp`, aplikasi inti, `cosmic-greeter`, `xdg-desktop-portal-cosmic`, dan metapackage `cosmic-desktop-minimal` / `cosmic-desktop-full`.

## Struktur

```text
.
├── docs/          # Dokumentasi (EN/ID, USER/DEV)
│   ├── INDEX.md
│   ├── EN/
│   └── ID/
├── srcpkgs/       # 32 template paket xbps-src
├── LICENSE
├── README.md
└── README.ID.md
```

## Dokumentasi

Mulai dari [`docs/INDEX.md`](docs/INDEX.md).

| Panduan | Bahasa Indonesia | English |
| --- | --- | --- |
| Pengguna (build & install) | [`docs/ID/USER.md`](docs/ID/USER.md) | [`docs/EN/USER.md`](docs/EN/USER.md) |
| Pengembang (kontribusi & maintenance) | [`docs/ID/DEV.md`](docs/ID/DEV.md) | [`docs/EN/DEV.md`](docs/EN/DEV.md) |

## Lisensi & Atribusi

Proyek ini menggunakan **BSD 2-Clause License** (lihat [`LICENSE`](LICENSE)).

- **T4n-Labs / Gh0sT4n** — kurasi, penyesuaian template/patch/service, dan dokumentasi (`Copyright (c) 2026, T4n Labs`).
- **oSoWoSo/oco** (`https://github.com/oSoWoSo/oco`) — sumber acuan template dan adaptasi `xbps-src` COSMIC DE.
- **Void Linux** (`void-packages` / `xbps-src`) — dasar template dan konvensi `xbps-src`.
- **COSMIC Desktop Environment** (`pop-os/cosmic-epoch`) — kode sumber upstream, dengan lisensi masing-masing proyek.

---

<div align="center">

[@T4n-Labs](https://t4nlabs.web.id) · [@Gh0sT4n](https://gh0st4n.my.id)

</div>
