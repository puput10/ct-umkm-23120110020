# 04 · Algorithm Design: Flowchart dan Pseudocode per Fitur Wajib

**Minggu:** PTS−1 · **Dinilai di:** PTS, kriteria *Algorithm (flowchart + pseudocode)* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Algorithm Design.** Setiap Fitur Wajib ditulis sebagai langkah yang cukup kaku untuk diterjemahkan ke kode, dan cukup jelas untuk dibaca pemilik UMKM. Bagian kasus tepi melatih **Evaluation**: kamu mencari di mana algoritmamu bisa salah sebelum kodenya ada.

## 1. Yang harus ada

Untuk **setiap** Fitur Wajib (FW1, FW2, dan seterusnya, sama dengan README bagian 5), ada empat bagian:

- [ ] **Input dan output**: data apa yang masuk (nama atribut dari `03`) dan apa yang keluar, termasuk pesan galat.
- [ ] **1 flowchart Mermaid** dengan node `Mulai` dan `Selesai`, dan **minimal 1 keputusan** (belah ketupat) yang punya **tepat 2 cabang berlabel** (misalnya `Ya` dan `Tidak`).
- [ ] **Pseudocode** yang memakai **nama atribut yang sama persis** dengan model data di `03`.
- [ ] **Minimal 1 kasus tepi**, dengan hasil yang diharapkan.

Ditambah satu bagian untuk seluruh file:

- [ ] **1 uji tangan** untuk FW yang paling rumit: satu contoh input yang kamu jalankan sendiri baris demi baris sampai keluar output.

## 2. Cara mengerjakan

### 2.1 Aturan pseudocode

- Kata kunci: `JIKA ... MAKA ... SELAIN ITU`, `UNTUK SETIAP ... DALAM ...`, `SELAMA`, `KEMBALIKAN`. Nama proses ditulis `NAMA_PROSES(input)`.
- Satu langkah satu baris. Isi blok ditulis menjorok.
- Tidak ada kata yang tidak bisa diprogram: "secukupnya", "segera", "biasanya", "kalau perlu".
- Angka aturan ditulis jelas, dan asalnya ada di `03` (misalnya `estimasiHari` dari pola P2).

### 2.2 Aturan flowchart

- Oval untuk mulai dan selesai: `S(["Mulai"])`. Kotak untuk langkah: `A["Hitung total"]`. Belah ketupat untuk keputusan: `D{"Stok kurang dari 5?"}`.
- Setiap keputusan punya tepat 2 cabang berlabel: `D -- "Ya" --> ...` dan `D -- "Tidak" --> ...`. Cabang tanpa label adalah tempat bug bersembunyi.
- Perulangan digambar sebagai panah yang kembali ke keputusan sebelumnya.
- Label selalu diberi tanda kutip, dan jangan memakai `end` sebagai ID node.

### 2.3 Mencari kasus tepi

Bug paling sering muncul di batas, bukan di tengah. Tanyakan untuk setiap input:

- Bagaimana kalau kosong, nol, atau negatif?
- Bagaimana kalau tepat di batas aturan, dan satu langkah di luar batas?
- Bagaimana kalau datanya sangat banyak atau sangat besar?
- Bagaimana kalau ada dua pilihan sekaligus, atau data yang sama dimasukkan dua kali?
- Bagaimana kalau hasilnya jatuh di hari libur atau jam tutup?

Kasus tepi di sini menjadi bahan kasus uji di `05-testing.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini hanya menunjukkan **satu** fitur (FW2), dan FW2 juga dipilih untuk uji tangan karena paling rumit. File milikmu memuat empat bagian untuk **setiap** FW, ditambah satu uji tangan.

### FW2 · Janji ambil otomatis

**Input:** `tglMasuk` (tanggal), `kodePekerjaan` (daftar kode), tabel `JENIS_PEKERJAAN` (`kode`, `estimasiHari`).
**Output:** `janjiAmbil` (tanggal), atau pesan galat. Kios tutup hari Minggu, jadi lama pengerjaan dihitung dalam hari kerja.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca tglMasuk dan kodePekerjaan"]
    I --> D1{"kodePekerjaan kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Pilih minimal satu pekerjaan"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> L0["lama ← 0"]
    L0 --> D2{"Masih ada kode yang belum dicek?"}
    D2 -- "Ya" --> D3{"Kode ada di JENIS_PEKERJAAN?"}
    D3 -- "Tidak" --> E2["Tampilkan galat: Pekerjaan tidak dikenal"]
    E2 --> X
    D3 -- "Ya" --> M["lama ← MAKS(lama, estimasiHari)"]
    M --> D2
    D2 -- "Tidak" --> J0["janjiAmbil ← tglMasuk; sisa ← lama"]
    J0 --> D4{"sisa > 0?"}
    D4 -- "Ya" --> J1["janjiAmbil ← janjiAmbil + 1 hari"]
    J1 --> D5{"janjiAmbil hari Minggu?"}
    D5 -- "Ya" --> D4
    D5 -- "Tidak" --> J2["sisa ← sisa - 1"]
    J2 --> D4
    D4 -- "Tidak" --> O["Tampilkan janjiAmbil"]
    O --> X
```

**Pseudocode**

```text
HITUNG_JANJI_AMBIL(tglMasuk, kodePekerjaan, JENIS_PEKERJAAN)
  JIKA kodePekerjaan kosong MAKA
    KEMBALIKAN galat "Pilih minimal satu pekerjaan"
  lama ← 0
  UNTUK SETIAP kode DALAM kodePekerjaan
    JIKA kode tidak ada di JENIS_PEKERJAAN MAKA
      KEMBALIKAN galat "Pekerjaan tidak dikenal: " + kode
    lama ← MAKS(lama, JENIS_PEKERJAAN[kode].estimasiHari)
  janjiAmbil ← tglMasuk
  sisa ← lama
  SELAMA sisa > 0
    janjiAmbil ← janjiAmbil + 1 hari
    JIKA janjiAmbil bukan hari Minggu MAKA
      sisa ← sisa - 1
  KEMBALIKAN janjiAmbil
```

`MAKS`, bukan jumlah: jam T11 (mesin dan kaca) selesai dalam 4 hari kerja, sama dengan lama mesin saja. Cek ke data `01`: dengan aturan ini, 20 dari 20 tiket contoh selesai paling lambat pada janji ambilnya.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `kodePekerjaan` kosong | Galat "Pilih minimal satu pekerjaan"; tiket tidak disimpan | FW1: setiap tiket memuat pekerjaan |
| K2 | Masuk Sabtu, pekerjaan `KCA` (1 hari) | `janjiAmbil` = Senin, Minggu dilewati | Kios tutup Minggu (`01`) |
| K3 | Pekerjaan `MSN` dan `KCA` sekaligus | `lama` = 4, bukan 5 | Pola P2 dan tiket T11 |

**Uji tangan (FW2, fitur paling rumit):** masuk Rabu, `kodePekerjaan` = `["MSN", "KCA"]`

| Langkah | `lama` | `janjiAmbil` | `sisa` |
|---|---|---|---|
| Kode `MSN`: MAKS(0, 4) | 4 | | |
| Kode `KCA`: MAKS(4, 1) | 4 | | |
| Mulai hitung hari | 4 | Rabu | 4 |
| +1 hari | 4 | Kamis | 3 |
| +1 hari | 4 | Jumat | 2 |
| +1 hari | 4 | Sabtu | 1 |
| +1 hari, Minggu dilewati | 4 | Minggu | 1 |
| +1 hari | 4 | Senin | 0 |

Output: `janjiAmbil` = **Senin**.

## 4. Cek sebelum commit

- [ ] Setiap FW di README punya bagian di file ini.
- [ ] Setiap flowchart punya Mulai, Selesai, dan keputusan dengan dua cabang berlabel, serta tampil sebagai gambar di github.com.
- [ ] Nama atribut di pseudocode sama persis dengan model data di `03`.
- [ ] Setiap FW punya minimal 1 kasus tepi, dan ada 1 uji tangan untuk FW paling rumit yang sudah kujalankan sendiri.
- [ ] Langkah dan keputusan di flowchart sama dengan pseudocode-nya (cek diri, supaya kode nanti tidak bingung mengikuti yang mana).

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

Salin blok FW di bawah ini sekali untuk setiap FW. Nomori kasus tepi berurutan di seluruh file (K1, K2, dan seterusnya). Uji tangan ditulis sekali saja, di bagian paling bawah.

### FW1 · Katalog produk oleh-oleh.

**Input:** kodeProduk (teks), namaProduk (teks), harga (angka), beratGram (angka), masaSimpanHari (angka), dan daftar data PRODUK.
**Output:** Daftar produk yang menampilkan nama, harga, berat, dan masa simpan. Jika belum ada produk, tampilkan pesan bahwa katalog masih kosong.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca daftar PRODUK"]
    I --> D1{"Daftar PRODUK kosong?"}
    D1 -- "Ya" --> E["Tampilkan pesan: Katalog belum tersedia"]
    D1 -- "Tidak" --> P["Ambil namaProduk, harga, beratGram, masaSimpanHari"]
    P --> O["Tampilkan daftar katalog produk"]
    E --> X(["Selesai"])
    O --> X
```
**Pseudocode**

TAMPILKAN_KATALOG(PRODUK)
  JIKA PRODUK kosong MAKA
    KEMBALIKAN pesan "Katalog belum tersedia"

  daftarKatalog ← daftar kosong

  UNTUK SETIAP produk DALAM PRODUK
    TAMBAHKAN produk.namaProduk, produk.harga, produk.beratGram, produk.masaSimpanHari ke daftarKatalog

  KEMBALIKAN daftarKatalog

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | Daftar produk kosong |Tampilkan "Katalog belum tersedia". | FW1 |
| K2 | Harga produk bernilai negatif | Aplikasi menampilkan pesan "Katalog belum tersedia". | Produk ditolak dan tidak ditampilkan sebagai produk valid. | Aturan validasi harga
| K3 | Masa simpan produk bernilai 0 | Produk ditampilkan dengan masa simpan 0 hari. | FW1 |

### FW2 · Pencarian dan filter produk
**Input:** namaProduk (teks), harga (angka), masaSimpanHari (angka), kataKunci (teks pencarian), hargaMaksimum (angka), dan masaSimpanMinimum (angka).

**Output:** Daftar produk yang sesuai dengan kata kunci, batas harga, dan masa simpan. Jika tidak ditemukan, tampilkan pesan "Produk tidak ditemukan".

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Masukkan kataKunci, hargaMaksimum, masaSimpanMinimum"]
    I --> D1{"Kriteria pencarian valid?"}
    D1 -- "Tidak" --> E["Tampilkan pesan: Kriteria pencarian tidak valid"]
    D1 -- "Ya" --> L["Periksa setiap produk dalam PRODUK"]
    L --> D2{"Produk sesuai semua kriteria?"}
    D2 -- "Ya" --> A["Tambahkan produk ke hasil pencarian"]
    D2 -- "Tidak" --> B["Lewati produk"]
    A --> D3{"Masih ada produk lain?"}
    B --> D3
    D3 -- "Ya" --> L
    D3 -- "Tidak" --> D4{"Hasil pencarian kosong?"}
    D4 -- "Ya" --> E2["Tampilkan: Produk tidak ditemukan"]
    D4 -- "Tidak" --> O["Tampilkan hasil pencarian"]
    E --> X(["Selesai"])
    E2 --> X
    O --> X
```
 **Pseudocode**

CARI_PRODUK(PRODUK, kataKunci, hargaMaksimum, masaSimpanMinimum)
  JIKA hargaMaksimum < 0 ATAU masaSimpanMinimum < 0 MAKA
    KEMBALIKAN galat "Kriteria pencarian tidak valid"

  hasilPencarian ← daftar kosong

  UNTUK SETIAP produk DALAM PRODUK
    cocokNama ← kataKunci kosong ATAU kataKunci terdapat dalam produk.namaProduk
    cocokHarga ← hargaMaksimum kosong ATAU produk.harga <= hargaMaksimum
    cocokMasaSimpan ← masaSimpanMinimum kosong ATAU produk.masaSimpanHari >= masaSimpanMinimum

 JIKA cocokNama DAN cocokHarga DAN cocokMasaSimpan MAKA
      TAMBAHKAN produk ke hasilPencarian

  JIKA hasilPencarian kosong MAKA
    KEMBALIKAN pesan "Produk tidak ditemukan"

  KEMBALIKAN hasilPencarian

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K4 | Kata kunci tidak cocok dengan nama produk mana pun | Tampilkan "Produk tidak ditemukan". | FW2 |
| K5 | Harga produk tepat sama dengan hargaMaksimum. | Produk tetap masuk hasil pencarian.| FW2, aturan harga maksimum |
| K6 | masaSimpanMinimum lebih besar daripada masa simpan semua produk | Tampilkan "Produk tidak ditemukan". | FW2 |

### FW3 · Keranjang belanja dan perhitungan bagasi
**Input:** kodeKeranjang (teks), kodeItem (teks), kodeProduk (teks), jumlah (angka), harga (angka), beratGram (angka), dan kapasitasBagasiGram (angka).

**Output:**  totalHarga (angka), totalBeratGram (angka), dan pesan apakah berat belanjaan masih sesuai kapasitas bagasi atau sudah melebihi batas.

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Pilih kodeProduk dan masukkan jumlah"]
    I --> D1{"Produk ditemukan dan jumlah lebih dari 0?"}
    D1 -- "Tidak" --> E["Tampilkan galat: Produk atau jumlah tidak valid"]
    D1 -- "Ya" --> A["Tambahkan item ke ITEM_KERANJANG"]
    A --> B["Hitung totalHarga dan totalBeratGram"]
    B --> D2{"totalBeratGram lebih besar dari kapasitasBagasiGram?"}
    D2 -- "Ya" --> W["Tampilkan peringatan berat melebihi kapasitas"]
    D2 -- "Tidak" --> O["Tampilkan total harga dan berat"]
    W --> X(["Selesai"])
    O --> X
    E --> X

```
 **Pseudocode**
 
HITUNG_KERANJANG(KERANJANG, ITEM_KERANJANG, PRODUK, kodeProduk, jumlah)
  JIKA kodeProduk tidak ditemukan dalam PRODUK ATAU jumlah <= 0 MAKA
    KEMBALIKAN galat "Produk atau jumlah tidak valid"

  totalHarga ← 0
  totalBeratGram ← 0

  TAMBAHKAN item dengan kodeProduk dan jumlah ke ITEM_KERANJANG

  UNTUK SETIAP item DALAM ITEM_KERANJANG
    produk ← PRODUK[item.kodeProduk]
    totalHarga ← totalHarga + (produk.harga * item.jumlah)
    totalBeratGram ← totalBeratGram + (produk.beratGram * item.jumlah)

  KERANJANG.totalHarga ← totalHarga
  KERANJANG.totalBeratGram ← totalBeratGram

  JIKA totalBeratGram > KERANJANG.kapasitasBagasiGram MAKA
    KEMBALIKAN pesan "Berat melebihi kapasitas bagasi", totalHarga, totalBeratGram

  KEMBALIKAN pesan "Berat masih sesuai kapasitas bagasi", totalHarga, totalBeratGram

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K7 | Jumlah produk 0 | Produk tidak ditambahkan dan muncul pesan galat. | FW3 |
| K8 | Total berat tepat sama dengan kapasitas bagasi | Belanjaan masih dinyatakan sesuai kapasitas.| FW3 |
| K9 | Total berat lebih besar 1 gram dari kapasitas bagasi | Aplikasi menampilkan peringatan kelebihan berat. | FW3 |
| K10 | Kode produk tidak ditemukan | Produk tidak ditambahkan dan muncul pesan galat. | FW3 |

### Uji tangan: FW3

Input yang dicoba: 
- Produk: Keripik Pisang
- kodeProduk = PRD001
- harga = Rp15.000
- beratGram = 200 gram
- jumlah = 2
- kapasitasBagasiGram = 500 gram
- kodeKeranjang = KRG001

| Langkah | Jumlah | TotalHarga	 | TotalBeratGram |
|---|---|---|

| Mulai | 2	 | 0 |  0 |
| Ambil harga produk | 2 | 15.000 × 2 |  0 |
| Hitung total harga | 2 | 30.000 | 0 |
| Ambil berat produk | 2 | 30.000 | 200 × 2 |
| Hitung total berat | 2 | 30.000 |  400 |
| Bandingkan dengan kapasitas 500 gram | 2 | 30.000	 | 400 |

Output: 
Total harga: Rp30.000
Total berat: 400 gram
Kapasitas bagasi: 500 gram
Sisa kapasitas: 100 gram
Status: Berat masih sesuai kapasitas bagasi.
