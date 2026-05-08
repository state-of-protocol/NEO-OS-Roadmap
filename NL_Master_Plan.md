# NEO Language (NL) - Pelan Induk Pembangunan (Master Plan)

Dokumen ini adalah pusat rujukan untuk semua fasa pembangunan **NEO Language** selepas kejayaan MVP (Minimum Viable Product) awal. Ia menggabungkan perancangan untuk **Pustaka Runtime `libnl`** dan **Penjana Kod LLVM (`nl-codegen-llvm`)** sebagai dua tunjang utama menuju **NEO OS** yang berdikari.

---

## Visi Besar (The Grand Vision)

Membebaskan NEO Language daripada kebergantungan kepada kod C dan kompiler luaran. Mewujudkan persekitaran pembangunan yang tulen di mana aturcara NL berkomunikasi terus dengan sistem pengendalian melalui pustaka runtime sendiri (`libnl`), dan akhirnya, membina kernel NEO OS sepenuhnya dalam NL.

---

## 🗺️ Gambaran Keseluruhan Fasa

| Fasa | Fokus Utama | Tempoh Anggaran | Status |
|------|-------------|-----------------|--------|
| **FASA 0** | MVP Awal (Lekser, Parser, Penjana C) | Selesai | ✅ Selesai |
| **FASA 1** | Pustaka Runtime `libnl` | Minggu 1-4 | ⏳ Akan Datang |
| **FASA 2** | Penjana Kod LLVM (`nl-codegen-llvm`) | Minggu 5-10 | ⏳ Akan Datang |
| **FASA 3** | Penyepaduan `libnl` & LLVM (Berdikari) | Minggu 11-12 | 🔒 Terkunci |
| **FASA 4** | Kernel Mikro NEO OS (NEDO) | Jangka Panjang | 🔒 Terkunci |

---

## FASA 1: Pustaka Runtime `libnl`

**Objektif:** Menyediakan fungsi asas sistem (cetakan, input, memori, rentetan, fail) melalui pustaka yang ditulis dalam NL sendiri. Ini membuktikan NL mampu untuk pengaturcaraan sistem tanpa `libc`.

### Checklist Langkah Demi Langkah
- [ ] **L0: Penilaian Awal** - Kenalpasti fungsi terbina (contoh: `assert`) untuk ditulis semula dalam NL.
- [ ] **L1: Struktur Peti** - Cipta `crates/libnl` dengan `Cargo.toml`, `lib.rs`, `io.nl`, `mem.nl`, `string.nl`.
- [ ] **L2: Modul I/O** - Fungsi `nl_print`, `nl_println` (syscall write), `nl_read`.
- [ ] **L3: Modul Memori** - Fungsi `nl_alloc`, `nl_free`, ujian alokasi dinamik.
- [ ] **L4: Modul Rentetan** - Struktur `String` NL dan fungsi manipulasi.
- [ ] **L5: Integrasi Kompiler** - Kompiler NL auto-sertakan `libnl`, contoh `hello_libnl.nl` tanpa `printf` terus.
- [ ] **L6: Dokumentasi & Ujian** - `README.md` untuk `libnl`, skrip ujian, tolak ke GitHub.

**Penanda Aras Kejayaan:** Aturcara NL boleh berinteraksi dengan OS hos sepenuhnya melalui `libnl` tanpa satu panggilan terus ke fungsi C.

---

## FASA 2: Penjana Kod LLVM (`nl-codegen-llvm`)

**Objektif:** Menambah keupayaan kompiler untuk menjana kod mesin terus melalui LLVM, membuka jalan untuk pengoptimuman tinggi dan sasaran pelantar yang lebih luas.

### Checklist Langkah Demi Langkah
- [ ] **L0: Persekitaran** - Pasang LLVM 16+, tambah `inkwell` ke `Cargo.toml`.
- [ ] **L1: Struktur Peti** - Cipta `crates/nl-codegen-llvm` dengan `codegen.rs` dan `target.rs`.
- [ ] **L2: Terjemahan AST → LLVM IR** - Fungsi, jenis data, kawalan aliran (`if`, `while`, `for`).
- [ ] **L3: Modul Sasaran** - Konfigurasi untuk x86-64, aras pengoptimuman.
- [ ] **L4: Integrasi CLI** - Bendera `--emit=llvm` untuk `nl build`.
- [ ] **L5: Pengujian** - Program `hello_llvm.nl`, pautkan dengan `ld`, bandingkan prestasi.
- [ ] **L6: Dokumentasi** - Kemas kini `README.md`, log prestasi, tolak ke GitHub.

**Penanda Aras Kejayaan:** Menghasilkan fail objek `.o` terus dari sumber NL yang boleh dipaut dan dijalankan.

---

## FASA 3: Penyepaduan & Berdikari

**Objektif:** Menghubungkan penjana LLVM dengan `libnl` supaya aturcara NL boleh berjalan **tanpa `libc` hos**.

### Checklist Langkah
- [ ] Ubah suai `libnl` untuk menggunakan syscall terus, bukan membalut fungsi C.
- [ ] Penjana LLVM menjana kod yang memanggil simbol `libnl` yang dieksport.
- [ ] Ujian integrasi: Aturcara NL + LLVM + `libnl` berjalan dalam persekitaran `no_std`.

**Penanda Aras Kejayaan:** NEO Language mencapai tahap "self-sufficient" untuk aturcara pengguna.

---

## FASA 4: Ke Arah Kernel NEO OS (NEDO)

**Objektif:** Menggunakan timbunan perisian NL yang sudah berdikari untuk menulis kernel mikro.

### Checklist Jangka Panjang (Tertakluk kepada perancangan semula)
- [ ] Tulis kernel mikro dalam NL yang boleh boot dalam QEMU.
- [ ] Pengurusan proses dan memori maya asas.
- [ ] Pemacu papan kekunci dan framebuffer ringkas.
- [ ] Shell pertama NEO OS dalam NL.

---

**Dicipta pada:** 8 Mei 2026  
**Kemas Kini Terakhir:** 8 Mei 2026  
**Penjaga:** @state-of-protocol
