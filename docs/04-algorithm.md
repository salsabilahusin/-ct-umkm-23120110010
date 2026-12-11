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

### FW1 · Katalog

**Input:** `kodeProduk` (teks), `namaProduk` (teks), `harga` (angka, rupiah), `tersedia` (ya/tidak), tabel `PRODUK`.
**Output:** produk tersimpan di `PRODUK`, lalu katalog tampil berisi `namaProduk` dan `harga` setiap produk, dengan tanda "Habis" untuk produk yang `tersedia` = tidak. Kalau input salah, keluar pesan galat dan produk tidak disimpan.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca kodeProduk, namaProduk, harga, tersedia"]
    I --> D1{"kodeProduk atau namaProduk kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Kode dan nama produk wajib diisi"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> D2{"harga bilangan bulat lebih dari 0?"}
    D2 -- "Tidak" --> E2["Tampilkan galat: Harga harus bilangan bulat lebih dari 0"]
    E2 --> X
    D2 -- "Ya" --> D3{"kodeProduk sudah ada di PRODUK?"}
    D3 -- "Ya" --> E3["Tampilkan galat: Kode produk sudah dipakai"]
    E3 --> X
    D3 -- "Tidak" --> P["Simpan produk ke PRODUK"]
    P --> K["Tampilkan katalog, tandai Habis jika tersedia = tidak"]
    K --> X
```

**Pseudocode**

```text
TAMBAH_PRODUK(kodeProduk, namaProduk, harga, tersedia, PRODUK)
  JIKA kodeProduk kosong ATAU namaProduk kosong MAKA
    KEMBALIKAN galat "Kode dan nama produk wajib diisi"
  JIKA harga bukan bilangan bulat ATAU harga <= 0 MAKA
    KEMBALIKAN galat "Harga harus bilangan bulat lebih dari 0"
  JIKA kodeProduk sudah ada di PRODUK MAKA
    KEMBALIKAN galat "Kode produk sudah dipakai"
  simpan {kodeProduk, namaProduk, harga, tersedia} ke PRODUK
  TAMPILKAN_KATALOG(PRODUK)

TAMPILKAN_KATALOG(PRODUK)
  UNTUK SETIAP p DALAM PRODUK
    tampilkan p.namaProduk dan p.harga
    JIKA p.tersedia = tidak MAKA
      tampilkan tanda "Habis"
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `harga` = 0 | Galat "Harga harus bilangan bulat lebih dari 0"; produk tidak disimpan | Harga menjadi dasar `hargaSatuan` di FW2 dan komisi di FW3 |
| K2 | `kodeProduk` yang sama dimasukkan dua kali | Galat "Kode produk sudah dipakai"; data pertama tidak tertimpa | `kodeProduk` adalah PK di `03` |
| K3 | Produk disimpan dengan `tersedia` = tidak | Produk tetap tampil di katalog dengan tanda "Habis" | Pola P3: barang habis dialami 3 dari 3 narasumber |

### FW2 · Order per reseller

**Input:** `kodeReseller` (teks), `tglOrder` (tanggal, default hari ini), `daftarItem` (satu atau lebih item berisi `kodeProduk`, `jumlahPesan`, dan `jumlahTerjual` yang boleh dikosongkan), tabel `RESELLER`, `PRODUK`, dan `ORDER`.
**Output:** satu `ORDER` baru dengan `noOrder` otomatis, beserta `ITEM_ORDER` untuk setiap item. `hargaSatuan` diambil dari `harga` produk saat order dibuat. Kalau ada input yang salah, keluar pesan galat dan tidak ada yang disimpan.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca kodeReseller, tglOrder, daftarItem"]
    I --> D1{"kodeReseller ada di RESELLER?"}
    D1 -- "Tidak" --> E1["Tampilkan galat: Reseller tidak dikenal"]
    E1 --> X(["Selesai"])
    D1 -- "Ya" --> D2{"daftarItem kosong?"}
    D2 -- "Ya" --> E2["Tampilkan galat: Isi minimal satu produk"]
    E2 --> X
    D2 -- "Tidak" --> D3{"Masih ada item yang belum dicek?"}
    D3 -- "Ya" --> D4{"kodeProduk ada di PRODUK dan jumlahPesan bilangan bulat lebih dari 0?"}
    D4 -- "Tidak" --> E3["Tampilkan galat: Produk atau jumlah pesan tidak valid"]
    E3 --> X
    D4 -- "Ya" --> D5{"produk tersedia?"}
    D5 -- "Tidak" --> T0["jumlahTerjual ← 0"]
    D5 -- "Ya" --> D6{"jumlahTerjual kosong?"}
    D6 -- "Ya" --> T1["jumlahTerjual ← jumlahPesan"]
    D6 -- "Tidak" --> D7{"jumlahTerjual antara 0 dan jumlahPesan?"}
    D7 -- "Tidak" --> E4["Tampilkan galat: jumlahTerjual harus antara 0 dan jumlahPesan"]
    E4 --> X
    D7 -- "Ya" --> H["hargaSatuan ← harga produk; tambahkan item ke itemBaru"]
    T0 --> H
    T1 --> H
    H --> D3
    D3 -- "Tidak" --> N["Buat noOrder; simpan ORDER dan semua ITEM_ORDER"]
    N --> O["Tampilkan noOrder"]
    O --> X
```

**Pseudocode**

```text
BUAT_ORDER(kodeReseller, tglOrder, daftarItem, RESELLER, PRODUK, ORDER)
  JIKA kodeReseller tidak ada di RESELLER MAKA
    KEMBALIKAN galat "Reseller tidak dikenal"
  JIKA daftarItem kosong MAKA
    KEMBALIKAN galat "Isi minimal satu produk"
  itemBaru ← daftar kosong
  UNTUK SETIAP item DALAM daftarItem
    JIKA item.kodeProduk tidak ada di PRODUK ATAU item.jumlahPesan bukan bilangan bulat lebih dari 0 MAKA
      KEMBALIKAN galat "Produk atau jumlah pesan tidak valid"
    JIKA PRODUK[item.kodeProduk].tersedia = tidak MAKA
      jumlahTerjual ← 0
    SELAIN ITU
      JIKA item.jumlahTerjual kosong MAKA
        jumlahTerjual ← item.jumlahPesan
      SELAIN ITU
        JIKA item.jumlahTerjual < 0 ATAU item.jumlahTerjual > item.jumlahPesan MAKA
          KEMBALIKAN galat "jumlahTerjual harus antara 0 dan jumlahPesan"
        jumlahTerjual ← item.jumlahTerjual
    hargaSatuan ← PRODUK[item.kodeProduk].harga
    tambahkan {kodeProduk, jumlahPesan, jumlahTerjual, hargaSatuan} ke itemBaru
  terbesar ← 0
  UNTUK SETIAP o DALAM ORDER
    terbesar ← MAKS(terbesar, angka di belakang "O-" pada o.noOrder)
  noOrder ← "O-" + (terbesar + 1) ditulis 3 digit
  simpan {noOrder, kodeReseller, tglOrder} ke ORDER
  UNTUK SETIAP baris DALAM itemBaru
    idItem ← noOrder + "-" + nomor urut baris
    simpan {idItem, noOrder, baris.kodeProduk, baris.jumlahPesan, baris.jumlahTerjual, baris.hargaSatuan} ke ITEM_ORDER
  KEMBALIKAN noOrder
```

Aturan `noOrder` memakai nomor terbesar di data ditambah 1. Aplikasi ini tidak punya fitur hapus order, jadi nomor yang sudah dipakai tidak muncul lagi.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K4 | Item memesan produk yang `tersedia` = tidak, `jumlahPesan` = 10 | Order tersimpan, `jumlahTerjual` = 0, sehingga tidak menambah komisi | Pola P3: barang habis dialami 3 dari 3 narasumber |
| K5 | `jumlahPesan` = 10, `jumlahTerjual` = 8 (pesanan terpenuhi sebagian) | Order tersimpan dengan `jumlahTerjual` = 8 | Pola P3: pesanan terpenuhi sebagian saat barang habis (N1, N2) |
| K6 | `jumlahPesan` = 0 atau negatif | Galat "Produk atau jumlah pesan tidak valid"; tidak ada yang disimpan | Validasi input FW2 |
| K7 | `jumlahTerjual` = 12 padahal `jumlahPesan` = 10 | Galat "jumlahTerjual harus antara 0 dan jumlahPesan"; tidak ada yang disimpan | Komisi hanya dari produk yang benar-benar terjual (P3) |

### FW3 · Hitung komisi otomatis

**Input:** `bulan` (teks berformat `TTTT-BB`, misalnya `2026-12`), tabel `RESELLER` (`kodeReseller`, `persenKomisi`), `ORDER` (`noOrder`, `kodeReseller`, `tglOrder`), dan `ITEM_ORDER` (`noOrder`, `jumlahTerjual`, `hargaSatuan`).
**Output:** satu baris per reseller berisi `omzet` dan `komisi` untuk bulan itu, ditambah total komisi semua reseller. `komisi` = `omzet` × `persenKomisi` ÷ 100, dibulatkan ke rupiah terdekat. Kalau `bulan` salah format, keluar pesan galat.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca bulan"]
    I --> D1{"bulan berformat TTTT-BB?"}
    D1 -- "Tidak" --> E1["Tampilkan galat: Bulan harus berformat TTTT-BB"]
    E1 --> X(["Selesai"])
    D1 -- "Ya" --> H0["hasil ← daftar kosong"]
    H0 --> D2{"Masih ada reseller yang belum dihitung?"}
    D2 -- "Ya" --> O0["omzet ← 0"]
    O0 --> D3{"Masih ada ITEM_ORDER yang belum dicek?"}
    D3 -- "Ya" --> D4{"Item milik reseller ini dan tglOrder di bulan itu?"}
    D4 -- "Ya" --> O1["omzet ← omzet + jumlahTerjual × hargaSatuan"]
    O1 --> D3
    D4 -- "Tidak" --> D3
    D3 -- "Tidak" --> K["komisi ← BULATKAN(omzet × persenKomisi / 100); tambahkan baris ke hasil"]
    K --> D2
    D2 -- "Tidak" --> T["Tampilkan hasil dan total komisi"]
    T --> X
```

**Pseudocode**

```text
HITUNG_KOMISI(bulan, RESELLER, ORDER, ITEM_ORDER)
  JIKA bulan tidak berformat TTTT-BB MAKA
    KEMBALIKAN galat "Bulan harus berformat TTTT-BB"
  hasil ← daftar kosong
  UNTUK SETIAP r DALAM RESELLER
    omzet ← 0
    UNTUK SETIAP i DALAM ITEM_ORDER
      o ← ORDER yang noOrder-nya sama dengan i.noOrder
      JIKA o.kodeReseller = r.kodeReseller DAN bulan dari o.tglOrder = bulan MAKA
        omzet ← omzet + i.jumlahTerjual × i.hargaSatuan
    komisi ← BULATKAN(omzet × r.persenKomisi / 100)
    tambahkan {r.kodeReseller, omzet, komisi} ke hasil
  totalKomisi ← jumlah komisi semua baris DALAM hasil
  KEMBALIKAN hasil dan totalKomisi
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K8 | Reseller tanpa order di bulan itu | Baris tetap tampil dengan `omzet` = 0 dan `komisi` = 0, bukan galat | Setiap reseller di `RESELLER` dihitung, apa pun hasilnya |
| K9 | Semua item reseller `jumlahTerjual` = 0 karena barang habis | `omzet` = 0 dan `komisi` = 0 | Pola P3: komisi hanya dari produk yang terjual |
| K10 | Order bertanggal 30 November 2026 dan satu lagi 1 Desember 2026, `bulan` = `2026-12` | Hanya order 1 Desember yang dihitung | Komisi dihitung per bulan (P2) |

### Uji tangan: FW3

Input yang dicoba: `bulan` = `2026-12`. `RESELLER`: R-01 dengan `persenKomisi` 10, R-02 dengan `persenKomisi` 10. Item contoh (fiktif):

| `noOrder` | `kodeReseller` | `tglOrder` | `jumlahPesan` | `jumlahTerjual` | `hargaSatuan` |
|---|---|---|---|---|---|
| O-000 | R-01 | 2026-11-30 | 4 | 4 | 25000 |
| O-001 | R-01 | 2026-12-03 | 10 | 8 | 25000 |
| O-002 | R-01 | 2026-12-10 | 5 | 5 | 40000 |

| Langkah | `omzet` (R-01) | `komisi` (R-01) |
|---|---|---|
| Mulai reseller R-01 | 0 | |
| Item O-000: bulan 2026-11, bukan 2026-12, dilewati | 0 | |
| Item O-001: 8 × 25000 = 200000 | 200000 | |
| Item O-002: 5 × 40000 = 200000 | 400000 | |
| Semua item dicek: BULATKAN(400000 × 10 / 100) | 400000 | 40000 |
| Mulai reseller R-02: tidak ada item, `omzet` tetap 0 | 0 (R-02) | 0 (R-02) |

Output: R-01 `omzet` = 400000 dan `komisi` = 40000; R-02 `omzet` = 0 dan `komisi` = 0; `totalKomisi` = 40000.
