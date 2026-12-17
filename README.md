# figcraft-flow — Workspace Desain Berbasis AI

Workspace untuk mendesain aplikasi (mobile, web, atau keduanya) **bersama AI**, langsung di canvas **FigCraft**. Kamu menjelaskan produknya, AI menyusun dokumen dan menggambar desainnya, dan kamu memilih yang paling bagus.

Alur kerjanya disebut **Spec-Driven, Anchor-First Design**. Artinya:

- **Spec-Driven:** tulis dulu apa yang mau dibuat (dokumen), baru digambar.
- **Anchor-First:** buktikan dulu tampilan **1 layar utama** (disebut *Anchor Screen*) sampai kamu puas. Setelah itu baru bangun komponen dan layar lainnya.

> Tujuannya agar hasil desain tidak seragam, dan tiap produk punya identitas visual sendiri yang cocok dengan domainnya.

---

## Daftar Isi
1. [Istilah yang Perlu Diketahui](#istilah-yang-perlu-diketahui)
2. [Prasyarat](#prasyarat)
3. [Mulai Cepat (5 Langkah)](#mulai-cepat-5-langkah)
4. [Struktur Folder](#struktur-folder)
5. [6 Fase Kerja](#6-fase-kerja)
6. [Tips Iterasi](#tips-iterasi)
7. [Troubleshooting](#troubleshooting)

---

## Istilah yang Perlu Diketahui

| Istilah | Arti singkat |
| :--- | :--- |
| **FigCraft** | Aplikasi desain (mirip Figma). File desainnya berekstensi `.figcraft`. |
| **FigCraft Live** | Versi FigCraft yang bisa dikontrol AI secara langsung. Wajib dipakai. |
| **MCP** | Jembatan yang membuat AI bisa "memegang" canvas FigCraft. |
| **Skill** | Paket instruksi untuk AI. Di sini ada `figcraft-flow`, `impeccable`, dan `ui-ux-pro-max`. |
| **Anchor Screen** | 1 layar utama yang didesain duluan untuk menentukan "rasa" visual proyek. |
| **PRODUCT.md** | Dokumen konteks produk: siapa penggunanya, fiturnya apa, layarnya apa saja. |
| **DESIGN.md** | Dokumen gaya visual: warna, font, bentuk, dan material. |
| **Spec** (`*.spec.md`) | Rencana tertulis untuk satu layar sebelum digambar. |
| **REGISTRY.md** | Catatan gaya visual yang sudah dipakai tiap proyek, supaya proyek baru tidak mirip. |
| **Surface** | Platform target: Mobile (390×844), Web (1440×900), atau keduanya. |

---

## Prasyarat

Pastikan ini sudah terpasang sebelum mulai:

- [ ] **FigCraft Live.app**
- [ ] **MCP server `figcraft`** aktif di tool AI kamu (Antigravity, atau agen lain yang mendukung `AGENTS.md`)
- [ ] Skill **`impeccable`** (kualitas dan arahan visual)
- [ ] Skill **`ui-ux-pro-max`** (palet, font, dan pedoman aksesibilitas)

Skill `figcraft-flow` sudah ada di repo ini, di folder `.agents/skills/figcraft-flow/`.

---

## Mulai Cepat (5 Langkah)

1. **Buka FigCraft Live**, bukan FigCraft biasa. Kalau FigCraft biasa sedang terbuka, tutup dulu dengan `Cmd + Q`.
2. **Buka folder repo ini** sebagai workspace di tool AI kamu. `AGENTS.md` dan skill akan aktif otomatis.
3. *(Kalau MCP belum muncul)* Buka menu **Additional Options (`...`) → MCP Servers**, lalu refresh server `figcraft`.
4. **Kirim prompt Fase 1** ke AI (contoh di bawah).
5. **Ikuti fase demi fase.** AI akan memandu, dan kamu yang memilih arah.

Contoh prompt pertama:

```text
Gunakan figcraft-flow fase 1 untuk project `kopi-kita`.
Target surface: Mobile 390x844, surface mode: Operate.
Brief: aplikasi kasir untuk kedai kopi kecil. Pengguna: barista dan pemilik. Fitur: catat pesanan, stok biji, laporan harian.
Berikan 2-3 arah gaya visual yang cocok. Jangan gambar di FigCraft dulu.
```

> Nama proyek (`kopi-kita`) hanya contoh. Pakai huruf kecil dan tanda hubung, karena nama ini jadi nama folder.

---

## Struktur Folder

```text
.
├── AGENTS.md                        # Aturan wajib workspace (dibaca AI otomatis)
├── README.md                        # Panduan ini
├── .agents/skills/figcraft-flow/    # Skill: alur 6 fase, panduan craft, template
└── projects/
    ├── REGISTRY.md                  # Peta identitas visual semua proyek
    └── <nama-projek>/
        ├── PRODUCT.md               # Konteks produk
        ├── DESIGN.md                # Gaya visual
        ├── references/              # (Opsional) Screenshot aplikasi nyata sebagai acuan
        ├── screens/                 # Spec per layar (<layar>.spec.md)
        │   ├── mobile/              #   dipakai kalau proyek multi-surface
        │   └── web/
        ├── assets/                  # Foto, peta, ikon, hasil export
        └── <nama-projek>.figcraft   # File desain FigCraft
```

Folder `<nama-projek>/` dibuat oleh AI saat Fase 1. Kamu tidak perlu membuatnya sendiri.

---

## 6 Fase Kerja

```text
1. Discover  →  2. Shape  →  3. Art Direction  →  4. Systematize  →  5. Review  →  6. Handoff
 (konteks)      (spec 1      (2–3 konsep visual    & Scale            & Polish      (ke kode)
                 layar)       → pilih 1)           (komponen + layar)
```

Fase 1–2 hanya menulis dokumen. Menggambar di canvas baru dimulai di Fase 3.

### Fase 1 — Discover (konteks dan arah visual)
**AI mengerjakan:** menulis `PRODUCT.md` dan draf `DESIGN.md`, mengecek `REGISTRY.md` supaya tidak mengulang gaya proyek lain, lalu menawarkan 3 arah visual yang berbeda.
**Kamu mengerjakan:** baca hasilnya dan pilih 2–3 arah untuk dicoba di Fase 3.

Brief bisa diketik langsung (lihat contoh di atas), atau dibaca dari dokumen:

```text
Gunakan figcraft-flow fase 1 untuk project `<nama-projek>`.
Baca brief dari `<path-ke-file-brief>` (dan cek referensi di `projects/<nama-projek>/references/` jika ada).
Target surface: <Mobile / Web / keduanya>, surface mode: <Operate / Persuade / Read / Experience>.
Jangan gambar di FigCraft dulu.
```

> **Surface mode** menjelaskan sifat produk: *Operate* (alat kerja harian), *Persuade* (landing page, penjualan), *Read* (konten bacaan), *Experience* (pengalaman imersif).

### Fase 2 — Shape (rencanakan 1 layar utama)
**AI mengerjakan:** menulis spec untuk Anchor Screen, yaitu urutan konten, titik fokus, data realistis, dan kondisi khusus seperti kosong atau error.
**Kamu mengerjakan:** periksa spec-nya dan setujui.

```text
Lanjut figcraft-flow fase 2 untuk project `<nama-projek>`: shape anchor screen `<nama-layar>`.
```

### Fase 3 — Art Direction Sprint (gambar 2–3 konsep)
**AI mengerjakan:** menggambar 2–3 konsep untuk layar yang sama di page `Exploration`. Tiap konsep sengaja dibuat berbeda jauh dalam font, tata letak, warna utama, dan material, bukan sekadar ganti warna. Untuk proyek Mobile + Web, kedua platform digambar berpasangan.
**Kamu mengerjakan:** bandingkan lalu pilih satu pemenang. Boleh juga minta digabung, misalnya *"Hero dari Konsep A, navigasi dari Konsep B"*.

```text
Lanjut figcraft-flow fase 3 untuk project `<nama-projek>`: lakukan Art Direction Sprint — buatkan 3 konsep visual berbeda untuk `<nama-layar>` di page Exploration FigCraft, lalu tunjukkan perbandingan screenshot-nya.
```

### Fase 4 — Systematize & Scale (bangun sistem, lalu perbanyak layar)
**AI mengerjakan:** mengunci `DESIGN.md` sesuai pemenang, memperbarui `REGISTRY.md`, membuat Styles dan Variables, lalu membangun papan komponen (warna, tipografi, spacing, ikon, dan variasi komponen) di page `Components`. Setelah itu Anchor Screen diganti ke komponen hidup, dan layar-layar lain dibangun.
**Kamu mengerjakan:** cek papan komponennya, lalu minta layar berikutnya satu per satu.

```text
Lanjut figcraft-flow fase 4 untuk project `<nama-projek>`: systematize konsep pemenang jadi DESIGN.md final + Styles, Variables & Visual Design System Board (Components) di FigCraft, lalu simpan ke `projects/<nama-projek>/<nama-projek>.figcraft`.
```

Untuk menambah layar baru, ulangi dua langkah ini:
1. `Lanjut figcraft-flow fase 2 untuk project <nama-projek>: shape screen <layar-berikutnya>.`
2. `Lanjut figcraft-flow fase 4 untuk project <nama-projek>: bangun screen <layar-berikutnya> memakai Components yang sudah dikunci.`

### Fase 5 — Review & Polish
**AI mengerjakan:** memeriksa desain dari 3 sisi:
1. **Kebersihan teknis:** audit otomatis, kontras teks minimal 4.5:1, tidak ada placeholder kosong.
2. **Kualitas visual:** titik fokus jelas, material konsisten, cocok dengan domain.
3. **Keunikan:** terlihat jelas berbeda dari proyek lain di `REGISTRY.md`.

```text
Lanjut figcraft-flow fase 5 untuk screen `<Nama Frame>`: jalankan design.audit, dual-axis critique, dan polish.
```

### Fase 6 — Handoff ke Kode
1. Select frame yang mau diimplementasikan di FigCraft.
2. Kirim prompt:

```text
Jalankan figcraft-flow fase 6 untuk frame yang sedang aku select di FigCraft.
Export aset yang dibutuhkan dan implementasikan ke <stack, mis. React Tailwind / Flutter / SwiftUI> di `<path-repo-target>`, lalu verifikasi dengan compare_design.
```

---

## Tips Iterasi

Gunakan ini di Fase 5, atau kapan saja hasilnya belum pas:

| Situasi | Yang diketik |
| :--- | :--- |
| Mau ubah satu elemen | Klik layer di FigCraft, lalu: *"Ubah elemen yang sedang aku select menjadi ..."* |
| Punya banyak catatan | Taruh Comment di canvas, lalu: *"Baca semua comment terbuka di FigCraft, perbaiki, lalu resolve."* |
| Terlalu polos | *"Gunakan impeccable bolder / delight pada frame ini."* |
| Terlalu ramai | *"Gunakan impeccable quieter / distill pada frame ini."* |
| Teks atau tipografi lemah | *"Gunakan impeccable typeset / clarify."* |
| Butuh kondisi kosong atau error | *"Tambahkan frame state Empty dan Error di samping screen `<Nama Frame>` memakai impeccable onboard & harden."* |
| Salah edit | Tekan `Cmd + Z` di FigCraft, atau minta AI menjalankan `undo`. |

---

## Troubleshooting

| Masalah | Solusi |
| :--- | :--- |
| AI tidak bisa terhubung ke FigCraft | Tutup FigCraft (`Cmd + Q`), buka **FigCraft Live.app**, lalu refresh MCP `figcraft` di tool AI. |
| Hasil visual terlalu flat | Jalankan ulang **Fase 3** untuk 2–3 arah baru, atau pakai `impeccable bolder / delight` di Fase 5. |
| Desain antar-layar mulai tidak konsisten | Minta AI membaca ulang `projects/<nama-projek>/DESIGN.md` dan menjalankan `design.audit`. |
| Mau lanjut di sesi chat baru | Buka file `.figcraft` proyeknya di FigCraft Live, lalu sebutkan nama proyek dan fase yang ingin dilanjutkan. |
| Skill `impeccable` / `ui-ux-pro-max` tidak ditemukan | Pasang kedua skill itu. Alur tetap berjalan tanpa keduanya, tapi kualitas rekomendasi visual dan aksesibilitas berkurang. |

---

## Aturan Penting (ringkasan `AGENTS.md`)

- Jangan menggambar sebelum `PRODUCT.md`, `DESIGN.md`, dan spec layar disetujui. Kecuali kamu minta sketsa cepat.
- Setiap proyek harus berbeda dari proyek lain (warna, font, tata letak, material).
- Setiap langkah di canvas dicek lewat screenshot dan audit.
- Data contoh harus realistis (Bahasa Indonesia atau English). Tidak boleh Lorem Ipsum.
- File `.figcraft` disimpan di setiap milestone.
