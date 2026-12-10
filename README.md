# 💸 Pencatat Pengeluaran dengan CFG

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TBO](https://img.shields.io/badge/Teori_Bahasa_%26_Otomata-Context--Free_Grammar-7C3AED?style=for-the-badge)

Aplikasi pencatat pengeluaran harian berbasis web yang mengimplementasikan **Tata Bahasa Bebas Konteks (*Context-Free Grammar* / CFG)** sebagai mesin validasi sintaksis dan *parser*. 

Proyek ini dibuat untuk memenuhi tugas mata kuliah **Teori Bahasa dan Otomata (TBO)** Program Studi Teknik Informatika, Universitas Lampung, dengan membuktikan bahwa konsep bahasa formal dapat diterapkan secara praktis pada pengelolaan data terstruktur.

---

## ✨ Fitur Utama

* 🔄 **Sinkronisasi Dua Arah (*Form* ↔ *CFG Text*):** Tambah pengeluaran melalui formulir interaktif atau ketik langsung menggunakan sintaksis bahasa formal CFG.
* 🔍 **Analisis Leksikal & *Recursive Descent Parser*:** Memvalidasi masukan karakter demi karakter (*lexer*) dan mencocokkannya dengan aturan produksi secara rekursif (*parser*) tanpa *library* eksternal.
* 🌳 **Visualisasi *Parse Tree* Interaktif:** Menampilkan struktur pohon penurunan dari simbol awal (`CATATAN`) hingga simbol terminal secara *real-time*.
* ⚠️ **Deteksi Kesalahan Presisi:** Memberikan pesan error yang spesifik beserta posisi karakter jika terjadi kesalahan leksikal maupun sintaksis.
* 📊 **Ringkasan Keuangan Otomatis:** Menghitung subtotal tiap kategori dan total keseluruhan pengeluaran dalam bentuk tabel rapi.
* 💾 **Penyimpanan Lokal & *Dark Mode*:** Data otomatis tersimpan di peramban (`localStorage`) dan tampilan menyesuaikan tema terang/gelap perangkat.

---

## 📐 Definisi Formal Tata Bahasa $G = (V, T, P, S)$

Aplikasi ini mengenali bahasa pengeluaran dengan struktur pengelompokan bersarang (*nested parentheses*), sehingga termasuk dalam kelas **Context-Free Language (Tipe-2 Hierarki Chomsky)**.

* **Himpunan Non-Terminal ($V$):**  
  `{ CATATAN, KATEGORI, DAFTAR, ITEM, NAMA, ANGKA }`
* **Himpunan Terminal ($T$):**  
  `{ huruf (a–z, A–Z), digit (0–9), spasi, "(", ")", ",", ";" }`
* **Simbol Awal ($S$):**  
  `CATATAN`

### Aturan Produksi ($P$)

```text
CATATAN  → KATEGORI | KATEGORI ";" CATATAN
KATEGORI → NAMA "(" DAFTAR ")"
DAFTAR   → ITEM | ITEM "," DAFTAR
ITEM     → NAMA ANGKA
NAMA     → huruf NAMA | huruf   (mendukung spasi antarkata)
ANGKA    → digit ANGKA | digit
