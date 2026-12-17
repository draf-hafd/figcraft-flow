# Design Workspace (`figcraft-flow` v2 — Anchor-First)

Panduan penggunaan workspace **Spec-Driven, Anchor-First Design** berbasis **FigCraft Live** + **`figcraft-flow`** + **`impeccable`** + **`ui-ux-pro-max`**.

Dirancang agar fleksibel untuk semua topik produk & gaya visual (mobile app, web dashboard, landing page, hingga produk multi-platform `Mobile + Web`) — dengan gaya visual yang selalu disesuaikan dengan karakter produknya, bukan dipaksa ke satu gaya flat yang seragam.

---

## Struktur Workspace

```text
design/
├── AGENTS.md                        # Aturan wajib workspace (otomatis aktif)
├── README.md                        # Panduan penggunaan ini
├── .agents/
│   └── skills/
│       └── figcraft-flow/           # Skill orkestrasi 6 fase + craft playbook + template
└── projects/                        # Satu folder untuk setiap proyek desain
    ├── REGISTRY.md                  # Peta identitas visual tiap proyek (anti-seragam lintas proyek)
    └── <nama-projek>/
        ├── PRODUCT.md               # Konteks produk, target user, alur, daftar screen
        ├── DESIGN.md                # Visual world, surface ladder, warna, tipografi, materiality
        ├── references/              # (Opsional) Screenshot aplikasi nyata sebagai acuan visual
        ├── screens/                 # Spec per screen:
        │   ├── <screen>.spec.md     #   - proyek 1 platform (single-surface), ATAU
        │   ├── mobile/<screen>.spec.md  # - proyek multi-surface
        │   └── web/<screen>.spec.md
        ├── assets/                  # Foto realistis, peta, ikon & hasil export PNG/SVG
        └── <nama-projek>.figcraft   # File desain native FigCraft
```

---

## Persiapan Sebelum Mulai (Setiap Sesi)

1. **Jalankan `FigCraft Live.app`** (bukan `FigCraft.app` biasa).
   - `FigCraft Live.app` membuka FigCraft dengan flag `--control 47800` agar AI bisa mengakses canvas secara real-time.
   - Jika `FigCraft.app` biasa sedang terbuka, tutup dulu (`Cmd + Q`) lalu buka `FigCraft Live.app`.
2. **Buka folder ini sebagai workspace di Antigravity** supaya `AGENTS.md` dan skill `.agents/skills/figcraft-flow/` otomatis aktif.
3. *(Opsional)* Jika MCP `figcraft` belum muncul setelah `FigCraft Live` dibuka, buka menu **Additional Options (`...`) → MCP Servers** lalu refresh server `figcraft`.

---

## Alur Kerja v2 (Anchor-First, Systematize-Second)

```text
1. Discover & Direction    2. Shape Anchor       3. Art Direction Sprint
(PRODUCT + DESIGN draft +  ──▶ (Spec 1 screen    ──▶ (2–3 konsep visual berbeda
 optional references/)          utama + aset)         di FigCraft → pilih 1 winner)
                                                               │
6. Handoff                 ◀── 5. Review, Taste  ◀── 4. Systematize & Scale
(Export & Kode)                & Polish              (Lock DESIGN.md, ekstrak
                               (Hygiene + Craft       Components dari winner,
                                + Edge States)        bangun screen lainnya)
```

> **Prinsip utama:** Kunci dulu **rasa & kualitas visual** lewat 2–3 konsep nyata di **1 Anchor Screen** (Fase 3) sebelum membangun penuh halaman `Components` dan ekspansi ke layar lainnya (Fase 4).

---

### Fase 1 — Discover & Visual Direction (`PRODUCT.md` + `DESIGN.md` Draft)
Mengunci konteks produk, memeriksa **`projects/REGISTRY.md`** (agar tidak mengulang warna, font, polaritas, atau layout proyek lain), memeriksa screenshot referensi (jika ada di `references/`), dan menyusun **3 arah visual berbeda — termasuk minimal 1 arah *bespoke* di luar tabel arketipe** (serta opsi *Creative Constraint Seed* & rekomendasi font baru jika perlu).

**Opsi A — Brief diketik langsung di chat:**
```text
Gunakan figcraft-flow fase 1 untuk project `<nama-projek>`.
Target surface: <Mobile 390x844 / Web 1440x900 / Mobile + Web>, surface mode: <Operate / Persuade / Read / Experience>.
Brief: <jelaskan produk, target pengguna, fitur utama, dan batasan>.
Berikan rekomendasi 2-3 arah gaya visual yang paling cocok dengan topik produknya. Jangan gambar di FigCraft dulu.
```

**Opsi B — Brief berasal dari dokumen (PDF / PRD / Markdown) + referensi gambar:**
```text
Gunakan figcraft-flow fase 1 untuk project `<nama-projek>`.
Baca brief dari `<path-ke-file-brief>` (dan cek referensi di `projects/<nama-projek>/references/` jika ada).
Target surface: <Mobile 390x844 / Web 1440x900 / keduanya>, surface mode: <Operate / Persuade / Read / Experience>.
Jangan gambar di FigCraft dulu.
```

**Yang kamu lakukan:** Review `PRODUCT.md` & draft `DESIGN.md`, pilih arah yang mau dieksplorasi di Fase 3 (bisa 2–3 kandidat sekaligus).

---

### Fase 2 — Shape Anchor Screen (Spec 1 Screen Utama)
Merancang hirarki konten, focal point, data realistis, **rencana visual anchors** (foto, peta, micro-chart, ikon), dan edge states untuk **1 Anchor Screen (`P0`)** dulu.

```text
Lanjut figcraft-flow fase 2 untuk project `<nama-projek>`: shape anchor screen `<nama-screen>` (atau `<mobile/nama-screen>` jika multi-surface).
```

**Yang kamu lakukan:** Review `screens/<nama-screen>.spec.md` — pastikan susunan informasi, data, dan aset visualnya sudah pas.

---

### Fase 3 — Art Direction Sprint di FigCraft (2–3 Konsep *Axis-Forced*)
Membangun **2–3 konsep visual yang wajib berbeda di 4 sumbu (*Axis Forcing*)** — berbeda **keluarga font, paradigma layout & navigasi, hue primer, serta polaritas/material** (bukan sekadar ganti 1 warna atau hero) untuk **Anchor Screen** secara berdampingan di page `Exploration` FigCraft Live.
- **Khusus proyek Multi-Surface (`Mobile + Web`)**: Secara **otomatis** Fase 3 mengeksplorasi pasangan Anchor **Mobile + Web** di page `Exploration` agar kamu bisa menilai kecocokan gayanya lintas platform tanpa perlu meminta secara eksplisit.

```text
Lanjut figcraft-flow fase 3 untuk project `<nama-projek>`: lakukan Art Direction Sprint — buatkan 3 konsep visual berbeda untuk `<nama-screen>` di page Exploration FigCraft, lalu tunjukkan perbandingan screenshot-nya.
```

**Yang kamu lakukan:** Bandingkan langsung 2–3 konsepnya! Pilih 1 pemenang (atau minta gabungkan elemen favorit, mis. *"Hero dari Konsep A + Bento & Nav dari Konsep B"*) sampai tampilannya benar-benar **ciamik**.

---

### Fase 4 — Systematize Foundation & Scale Screens
Mengunci `DESIGN.md` sesuai pemenang Fase 3, memperbarui **`projects/REGISTRY.md`**, memeriksa `design.rules` lalu menyetel **`design.configure {grid, radii, brand, disabled}`** agar preset audit FigCraft menghormati brief, membuat Styles & Variables, membangun **Visual Design System Board** (Colors + White-Label Modes, Typography Scale, Spacing/Radii/Surface Ladder, `Icon/*`, dan section komponen reusable) di page `Components`, mengganti Anchor Screen ke live instances, lalu menskalakan ke screen-screen berikutnya.

```text
Lanjut figcraft-flow fase 4 untuk project `<nama-projek>`: systematize konsep pemenang jadi DESIGN.md final + Styles, Variables & Visual Design System Board (Components) di FigCraft, lalu simpan ke `projects/<nama-projek>/<nama-projek>.figcraft`.
```

Untuk ekspansi ke screen berikutnya (atau surface kedua seperti Web Dashboard):
1. **Shape**: `Lanjut figcraft-flow fase 2 untuk project <nama-projek>: shape screen <screen-berikutnya>.`
2. **Build & Scale**: `Lanjut figcraft-flow fase 4 untuk project <nama-projek>: bangun screen <screen-berikutnya> memakai Components & craft yang sudah dikunci.`

---

### Fase 5 — Review, Taste & Polish (3-Axis)
Mengevaluasi hasil desain lewat **3 sumbu sekaligus**:
1. **Technical Hygiene & Anti-Slop** (`design.audit` yang selaras dengan `design.configure`, kontras `>= 4.5:1`, tanpa cardception/placeholder kosong).
2. **Visual Craft & Material Integrity** (Squint test focal point, konsistensi Material Grammar, kesesuaian domain, dan kualitas showcase).
3. **Portfolio Distinctiveness** (dibandingkan sekilas dengan `projects/REGISTRY.md` — harus langsung terasa beda identitas dalam 2 detik).

```text
Lanjut figcraft-flow fase 5 untuk screen `<Nama Frame>`: jalankan design.audit, dual-axis critique, dan polish.
```

**Cara iterasi cepat di Fase 5:**
- **Edit berbasis selection**: Klik layer/frame di FigCraft → *"Ubah elemen yang sedang aku select menjadi ..."*
- **Edit berbasis Comment**: Taruh Comment di canvas FigCraft → *"Baca semua comment terbuka di FigCraft, perbaiki di canvas, lalu resolve."*
- **Refinement terarah** (`impeccable`):
  - Terlalu flat / polos → *"gunakan impeccable bolder / delight pada frame ini"*
  - Terlalu ramai → *"gunakan impeccable quieter / distill pada frame ini"*
  - Tipografi / copy kurang kuat → *"gunakan impeccable typeset / clarify"*
- **Tambah Edge States**: *"Tambahkan frame state Empty dan Error di samping screen `<Nama Frame>` memakai impeccable onboard & harden."*

---

### Fase 6 — Handoff ke Kode
Saat desain sudah disetujui dan siap diimplementasikan ke codebase:

1. Select frame target di FigCraft.
2. Kirim prompt:
```text
Jalankan figcraft-flow fase 6 untuk frame yang sedang aku select di FigCraft.
Export aset yang dibutuhkan dan implementasikan ke <stack, mis. React Tailwind / Flutter / SwiftUI> di `<path-repo-target>`, lalu verifikasi dengan compare_design.
```

---

## Troubleshooting Singkat

| Masalah | Solusi |
| :--- | :--- |
| AI tidak bisa terhubung ke FigCraft | Tutup FigCraft (`Cmd + Q`), buka **`FigCraft Live.app`**, lalu refresh MCP `figcraft` di Antigravity. |
| Hasil visual kurang pas / terlalu flat | Jalankan **Fase 3 Art Direction Sprint** (minta 2–3 arah visual baru) atau panggil `impeccable bolder / delight` di Fase 5. |
| Hasil edit AI kurang pas | Tekan `Cmd + Z` di FigCraft atau minta AI menjalankan `undo`. |
| Desain mulai tidak konsisten antar-screen | Minta AI membaca ulang `projects/<nama-projek>/DESIGN.md` dan menjalankan `design.audit`. |
| Ingin lanjut di sesi chat baru | Buka `projects/<nama-projek>/<nama-projek>.figcraft` di `FigCraft Live`, lalu sebutkan nama proyek & fase yang ingin dilanjutkan. |
