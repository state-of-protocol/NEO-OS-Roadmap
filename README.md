# NEO-OS-Roadmap

![Status](https://img.shields.io/badge/Status-Peringkat%20Perancangan-blue)
![Lesen](https://img.shields.io/badge/Lesen-MIT-green)

Repositori ini adalah **pusat perancangan strategik** untuk ekosistem **NEO Language (NL)** dan **NEO OS**. Ia mengandungi pelan induk (master plan), senarai semak (checklist) teknikal, dan dokumen visi yang memandu pembangunan daripada pengkompil MVP sehingga ke sistem pengendalian yang berdikari.

---

## 🗺️ Gambaran Keseluruhan

NEO Language bermula sebagai pengkompil sistem ringkas yang menggabungkan keselamatan Rust dan kesederhanaan Go. Repositori ini wujud untuk menjawab satu soalan besar:

> **"Bagaimana kita pergi dari pengkompil yang berfungsi kepada sistem pengendalian sepenuhnya yang ditulis dalam bahasa kita sendiri?"**

Jawapannya ada dalam **Pelan Induk** (Master Plan) yang terbahagi kepada beberapa fasa realistik:

1. **FASA 1**: Pustaka Runtime `libnl` – membebaskan NL daripada `libc`.
2. **FASA 2**: Penjana Kod LLVM – menjana kod mesin terus.
3. **FASA 3**: Penyepaduan – menjadikan NL "self-sufficient".
4. **FASA 4**: Kernel Mikro NEO OS – nadi sistem pengendalian sendiri.

Setiap fasa mempunyai senarai semak langkah demi langkah, penanda aras kejayaan, dan kebergantungan antara satu sama lain.

---

## 📂 Struktur Repositori

- **[NL_Master_Plan.md](NL_Master_Plan.md)** – Dokumen utama yang mengandungi kesemua fasa, objektif, checklist, dan penanda aras.
- **[log_workflow.md](log_workflow.md)** *(pilihan)* – Rekod perjalanan pembangunan dari awal hingga kini (boleh dirujuk dari repositori utama).
- **[README.md](README.md)** – Anda sedang membacanya.

---

## 🚀 Bagaimana Menggunakan Repositori Ini

### Untuk Penyumbang Baru
1. Baca `NL_Master_Plan.md` untuk memahami hala tuju besar.
2. Lihat fasa yang sedang aktif (contohnya **FASA 1: libnl**).
3. Semak senarai semak dan cari item yang belum ditanda `[ ]`.
4. Buka isu di [repositori utama `nl-compiler`](https://github.com/state-of-protocol/nl-compiler) untuk berbincang atau memulakan tugasan.

### Untuk Pemerhati & Komuniti
- Repositori ini adalah **telus** – anda boleh melihat kemajuan projek melalui checklist yang ditanda `[x]`.
- Setiap perubahan utama akan dikemas kini dalam `log_workflow.md` (jika ada).
- Jangan ragu untuk memberikan maklum balas melalui isu di sini atau di repositori utama.

---

## 🔗 Pautan Berkaitan

- **Repositori Pengkompil NL:** [state-of-protocol/nl-compiler](https://github.com/state-of-protocol/nl-compiler)
- **Dokumen Visi:** [vision_process.md](https://github.com/state-of-protocol/nl-compiler/blob/main/vision_process.md)
- **Ilustrasi Seni Bina:** [Illustration of NL-Compiler.md](https://github.com/state-of-protocol/nl-compiler/blob/main/Illustration%20of%20NL-Compiler.md)

---

## 📜 Lesen

Kandungan repositori ini dilesenkan di bawah [Lesen MIT](LICENSE) kecuali dinyatakan sebaliknya. Anda bebas menggunakan, mengubah suai, dan berkongsi pelan ini dengan atribusi yang sewajarnya.

---

## 📬 Hubungan

- **Penjaga:** @state-of-protocol
- **E-mel:** [rafee@openshelf-tools.com] (pilihan)
- **Isu:** Sila gunakan tab "Issues" di repositori ini untuk perbincangan khusus tentang pelan.

---

*"Setiap perisian hebat bermula dengan pelan yang jelas. Ini adalah pelan kita."*
