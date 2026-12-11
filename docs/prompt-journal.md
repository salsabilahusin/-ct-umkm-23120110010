# AI Prompt Journal

**Minggu:** sepanjang proyek, dari kickoff sampai PAS · **Dinilai di:** PTS, kriteria *AI Prompt Journal* (30 poin) dan PAS, kriteria *AI Prompt Journal lanjutan* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Evaluation**, ditambah pilar apa pun yang sedang kamu kerjakan saat bertanya ke AI. AI boleh dipakai sebebasnya. Nilaimu datang dari **menemukan dan membuktikan** kesalahannya, bukan dari seberapa sering kamu bertanya.

## 1. Yang harus ada

**Sampai PTS (rilis `v-pts`)**

- [ ] **Minimal 5 entri**, termasuk **minimal 3 kesalahan AI** yang ditemukan dan dikoreksi dengan bukti (aturannya di bawah).

**Sampai PAS (rilis `v-pas`)**

- [ ] **Minimal 3 entri baru** setelah rilis `v-pts`, termasuk **minimal 1 kesalahan AI baru** yang ditemukan dan dikoreksi dengan bukti.

**Setiap entri** memuat tujuh bagian ini, dengan urutan ini: **Tanggal · Tujuan · Prompt · Ringkasan jawaban AI · Penilaian saya · Koreksi & alasan · Pilar CT.**

**Satu entri dihitung sebagai "kesalahan AI dikoreksi"** kalau memenuhi ketiganya:

1. Penilaian saya: `salah` atau `kurang`.
2. Koreksi & alasan menulis **jawaban yang benar** dan **bukti pemeriksaan** yang bisa diulang orang lain: output kode yang kamu jalankan, kode baris data dari `01` (misalnya T05), uji tangan, atau jawaban narasumber.
3. Koreksi itu **dipakai**: sebut file atau commit tempat hasil koreksinya ada.

Penilaian `salah` atau `kurang` tanpa bukti tidak dihitung sebagai kesalahan AI. Dosen boleh menanyakan entri mana pun saat tanya jawab PAS, jadi tulis hanya yang benar-benar kamu alami dan pahami.

Anjuran (tidak dinilai sebagai minimum): sebarkan entri PTS ke minimal 3 pilar CT berbeda, supaya AI dipakai di setiap tahap blueprint, bukan hanya untuk kode.

## 2. Cara mengerjakan

1. **Tulis entri saat itu juga**, bukan di akhir minggu. Prompt dan jawabannya cepat terlupa.
2. **Salin prompt persis** seperti yang kamu kirim. Sebut nama tool AI-nya di awal. Prompt yang sangat panjang boleh dipotong dengan `[...]`, asal bagian pentingnya tetap ada.
3. **Ringkas jawaban AI** dengan kalimatmu sendiri, maksimal 5 kalimat. Kode boleh ditempel kalau pendek.
4. **Periksa sebelum menilai.** Jalankan kodenya, hitung ulang dari datamu, atau telusuri pseudocode-nya dengan satu contoh. Jangan menilai `benar` hanya karena jawabannya terdengar meyakinkan.
5. **Pilih satu pilar CT** yang paling dilatih di entri itu: Decomposition, Pattern Recognition, Abstraction, Algorithm Design, atau Evaluation.
6. Isi tabel rekap di bagian 5 setiap kali menambah entri.

Kesalahan AI yang sering ditemukan mahasiswa:

- Salah menghitung dari tabel yang ditempel ("7 dari 20", padahal 5).
- Mengarang jawaban narasumber atau data yang terdengar masuk akal.
- Flowchart dengan keputusan yang hanya punya satu cabang, atau cabang tanpa label.
- Memakai nama atribut yang tidak ada di model datamu.
- Kode yang lulus untuk contoh biasa tetapi gagal di kasus tepi: input kosong, data dihapus, hari libur.
- Menyebut sumber atau angka statistik yang tidak bisa dicek.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini adalah satu entri fase PTS. Kesalahan AI-nya halus: kodenya berjalan tanpa error dan lulus untuk contoh biasa.

### J03 · Nomor tiket otomatis untuk FW1

**Tanggal:** `<tanggal sesi kerja>`, minggu PTS−1

**Tujuan:** Mendapatkan cara membuat nomor tiket berikutnya untuk FW1, lalu menuliskannya di pseudocode FW1.

**Prompt:**

> (tool AI: `<nama tool>`) Saya membuat aplikasi tiket servis jam untuk kios kecil. Data tiket disimpan di localStorage sebagai array objek dengan atribut noTiket, panggilan, ciriJam. Buatkan fungsi JavaScript buatNoTiket(daftarTiket) yang menghasilkan nomor tiket berikutnya dengan format D-001, D-002, dan seterusnya. Nomor tiket tidak boleh dipakai ulang.

**Ringkasan jawaban AI:** AI memberi fungsi yang mengambil panjang daftar tiket, menambah 1, lalu menambahkan nol di depan. Menurut AI, nomornya "selalu bertambah sehingga tidak akan dipakai ulang".

```js
function buatNoTiket(daftarTiket) {
  const urut = daftarTiket.length + 1;
  return "D-" + String(urut).padStart(3, "0");
}
```

**Penilaian saya:** salah

**Koreksi & alasan:**

Nomor hanya bertambah selama tidak ada tiket yang dihapus. Saya menyalin fungsi dari AI ke file `uji-tiket.js`, menambahkan tiga baris di bawah ini (satu tiket dihapus), lalu menjalankan `node uji-tiket.js`:

```js
let daftar = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];
daftar = daftar.filter((t) => t.noTiket !== "D-002"); // D-002 dihapus (salah input)
console.log(buatNoTiket(daftar)); // nomor baru
```

Output: `D-003`. Nomor itu sudah dipakai jam lain. Di kios, label kertas D-003 masih terikat di jam lama, jadi dua jam berlabel sama: persis masalah jam tertukar di pola P3.

Ada dua cara memperbaiki, dan masing-masing sendirian masih bolong:

- "Nomor terbesar di data + 1": kalau tiket terakhir (D-003) yang dihapus, nomor D-003 keluar lagi.
- Penghitung `nomorTerakhir` yang hanya naik: kalau cadangan JSON diimpor di HP lain, penghitung di HP itu masih 0, jadi nomor D-001 keluar lagi padahal sudah ada di data.

Koreksinya memakai keduanya: nomor baru = yang terbesar di antara `nomorTerakhir` dan nomor di data, ditambah 1. `nomorTerakhir` disimpan di koleksi data yang sama (misalnya koleksi `pengaturan`), supaya ikut terekspor. Saya menjalankan `node koreksi-tiket.js`:

```js
const assert = require("node:assert");

// Versi koreksi: lanjut dari yang terbesar di antara penghitung dan nomor yang ada di data
function nomorDari(noTiket) {
  return Number(noTiket.slice(2)); // "D-017" menjadi 17
}

function buatNoTiket(daftarTiket, nomorTerakhir) {
  let terbesar = nomorTerakhir;
  for (const t of daftarTiket) {
    terbesar = Math.max(terbesar, nomorDari(t.noTiket));
  }
  const urut = terbesar + 1;
  return { noTiket: "D-" + String(urut).padStart(3, "0"), nomorTerakhir: urut };
}

const tiga = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];

// 1. D-002 dihapus
let daftar = tiga.filter((t) => t.noTiket !== "D-002");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 2. Tiket terakhir (D-003) dihapus: nomor D-003 tidak boleh keluar lagi
daftar = tiga.filter((t) => t.noTiket !== "D-003");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 3. Cadangan diimpor di HP lain: penghitung di HP itu masih 0
assert.strictEqual(buatNoTiket(tiga, 0).noTiket, "D-004");

// 4. Lewat 999
assert.strictEqual(buatNoTiket([{ noTiket: "D-999" }], 999).noTiket, "D-1000");
assert.strictEqual(buatNoTiket([{ noTiket: "D-1000" }], 0).noTiket, "D-1001");

console.log("semua uji lulus");
```

Output: `semua uji lulus`. Keempat uji mewakili hapus di tengah, hapus tiket terakhir, impor di HP lain, dan nomor di atas 999. Koreksi ini dipakai di pseudocode FW1 (`04-algorithm.md`) dan menjadi kasus uji U01 di `05-testing.md`.

**Pilar CT:** Evaluation

## 4. Cek sebelum commit

- [ ] Setiap entri punya ketujuh bagian, dengan prompt yang disalin persis.
- [ ] Setiap penilaian `salah` atau `kurang` punya bukti pemeriksaan yang bisa diulang dan menyebut file atau commit tempat koreksinya dipakai.
- [ ] Tabel rekap sesuai dengan isi entri.
- [ ] Menjelang PTS: minimal 5 entri, termasuk 3 kesalahan AI dikoreksi. Menjelang PAS: minimal 3 entri baru, termasuk 1 kesalahan AI baru.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### Rekap

| Fase | Jumlah entri | Kesalahan AI dikoreksi (kode entri) | Pilar CT yang tercakup |
|---|---|---|---|
| PTS | 5 | J02, J03 | Decomposition, Pattern Recognition, Algorithm Design, Evaluation |
| PAS | 0 | belum ada | belum ada |

### Fase PTS

Salin blok di bawah ini untuk setiap entri. Nomori berurutan (J01, J02, dan seterusnya) dan lanjutkan nomornya di fase PAS.

#### J01 · Pemetaan Fitur Wajib kasus 34

**Tanggal:** 11 Desember 2026, minggu kickoff

**Tujuan:** Memastikan butir Fitur Wajib dan Tantangan Bonus kasus 34 (Reseller frozen food) disalin sama persis dari bank kasus ke README bagian 5, lalu memecahnya menjadi FW.

**Prompt:**

> (tool AI: Claude) lanjut fitur wajib FW1 sampai FW4 dan bonus di README

**Ringkasan jawaban AI:** AI membuka bank kasus dan mengambil baris No. 34. Fitur Wajib di bank kasus: "Katalog, order per reseller, hitung komisi otomatis" (3 butir dipisah koma), dan bonusnya level reseller (bronze/silver/gold) berdasarkan omzet. AI memberi tahu bahwa FW hanya sampai FW3, bukan FW4, lalu menulis bagian 5 README dengan FW1 Katalog, FW2 Order per reseller, FW3 Hitung komisi otomatis, dan Bonus level reseller.

**Penilaian saya:** benar

**Koreksi & alasan:** Tidak ada kesalahan AI di entri ini, jadi tidak dihitung sebagai kesalahan AI dikoreksi. Permintaan FW1 sampai FW4 di prompt adalah keliru dari saya sendiri, karena bank kasus 34 hanya punya 3 butir. Saya memakai FW1 sampai FW3 sesuai bank kasus. Pemeriksaan: [KONFIRMASI: ganti kalimat ini dengan pemeriksaanmu sendiri, misalnya "saya membuka spreadsheet bank kasus, mencocokkan baris No. 34, dan menghitung butir yang dipisah koma"; hanya tulis kalau kamu benar-benar melakukannya]. Hasilnya ada di `README.md` bagian 5.

**Pilar CT:** Decomposition

#### J02 · Pohon masalah kasus 34

**Tanggal:** 11 Desember 2026, minggu kickoff

**Tujuan:** Menyusun pohon masalah Mermaid untuk `docs/02-decomposition.md` dari data lapangan di `docs/01`.

**Prompt:**

> (tool AI: Claude) karena isi docs/01 data lapangan sudah di revisi, lanjut isi doc/02 decomplisition  ini template nya

**Ringkasan jawaban AI:** AI membuat pohon dengan satu akar, tiga cabang tingkat 1 (pencatatan order, rekap penjualan, perhitungan komisi), dan anak sampai tingkat 3. FW1, FW2, dan FW3 masing-masing muncul di satu node. AI juga membuat tabel bukti dari N1, N2, dan N3 untuk setiap cabang.

**Penilaian saya:** kurang

**Koreksi & alasan:** Aturan `02` meminta kalimat akar sama dengan baris "Masalah utama (kalimatku)" di README bagian 2. Saya membandingkan keduanya. Akar dari AI berbunyi "Pemilik usaha reseller frozen food kehilangan sekitar satu jam dan berisiko salah hitung setiap akhir bulan, karena komisi tiap reseller dihitung manual dari nota bon dan rekap Excel". README berbunyi "Pemilik usaha reseller frozen food kehilangan waktu dan berisiko salah hitung setiap akhir bulan, karena komisi tiap reseller harus dihitung manual dari nota dan rekap Excel." Keduanya berbeda. Saya memilih kalimat akar karena lebih spesifik dan didukung jawaban N1 dan N2 tentang perhitungan sekitar 1 jam. Koreksinya: kalimat di README bagian 2 diganti menjadi sama persis dengan akar, dan hasilnya ada di commit "Samakan kalimat masalah di README dengan akar pohon masalah".

**Pilar CT:** Decomposition

#### J03 · Pola dan model data kasus 34

**Tanggal:** 11 Desember 2026, minggu kickoff

**Tujuan:** Menghitung pola dari data `01` dan menyusun model data untuk `docs/03-pattern-abstraction.md`.

**Prompt:**

> (tool AI: Claude) lanjut untuk comit isi docs/03 pattern abstraction ini templatenya

**Ringkasan jawaban AI:** AI menulis tiga pola dengan hitungan "x dari y": order masuk lewat WhatsApp dan dicatat dua kali, perhitungan akhir bulan manual sekitar 1 jam, serta barang habis dan retur nol. AI juga membuat empat entitas (PRODUK, RESELLER, ORDER, ITEM_ORDER) dengan diagram ER dan tiga hal yang diabaikan.

**Penilaian saya:** salah

**Koreksi & alasan:** Saya mencocokkan setiap hitungan dengan jawaban narasumber di `docs/01`. Dua angka tidak ada di data. Pertama, di P3 AI menulis "N3 pernah 1 pesanan yang kosong", padahal jawaban N3 nomor 3 hanya menyebut pernah ada produk yang dipesan kosong, tanpa jumlah kejadian. Kedua, di P1 AI menulis selisih Excel dan nota "terjadi 1 kali dalam sekitar 3 bulan terakhir", padahal jawaban N1 nomor 4 dan N2 nomor 3 hanya menyebut kejadian sekitar 3 bulan lalu, tanpa jumlah kejadian. Angka yang tidak ada di data tidak boleh dipakai sebagai hitungan. Koreksinya: P3 diubah menjadi "N3 pernah mengalami produk yang dipesan kosong, jumlah kejadiannya tidak disebut", dan P1 diubah menjadi "pernah terjadi sekitar 3 bulan lalu ... (jumlah kejadiannya tidak disebut)". Hasilnya ada di `docs/03-pattern-abstraction.md` bagian 5.1, commit "Perbaiki hitungan P1 dan P3 di docs/03 sesuai jawaban narasumber".

**Pilar CT:** Pattern Recognition

#### J04 · Flowchart dan pseudocode FW1 sampai FW3

**Tanggal:** 11 Desember 2026, minggu kickoff

**Tujuan:** Membuat input, output, flowchart, pseudocode, dan kasus tepi untuk setiap Fitur Wajib di `docs/04-algorithm.md`.

**Prompt:**

> (tool AI: Claude) lanjut untuk commit isi docs/04 algorithm ini templatenya

**Ringkasan jawaban AI:** AI membuat tiga bagian: FW1 Katalog (validasi produk dan harga), FW2 Order per reseller (validasi, produk habis menghasilkan `jumlahTerjual` 0, nomor order otomatis), dan FW3 Hitung komisi otomatis (omzet per reseller per bulan dikali `persenKomisi`). Setiap FW punya flowchart, pseudocode, dan kasus tepi. Uji tangan dibuat untuk FW3.

**Penilaian saya:** benar

**Koreksi & alasan:** Tidak ada kesalahan AI yang saya temukan di entri ini, jadi tidak dihitung sebagai kesalahan AI dikoreksi. Saya menelusuri uji tangan FW3 dengan kalkulator: 8 × 25000 = 200000, 5 × 40000 = 200000, omzet 400000, dan 400000 × 10 / 100 = 40000, sama dengan tabel. Saya juga memeriksa bahwa setiap keputusan di flowchart punya dua cabang berlabel dan nama atributnya sama dengan `docs/03`. Tiga aturan di FW2 dan FW3 adalah asumsi desain, bukan dari data: pembulatan komisi ke rupiah terdekat, `persenKomisi` per reseller, dan `noOrder` dari nomor terbesar ditambah 1. Aturan komisi yang sebenarnya belum saya konfirmasi ke N1.

**Pilar CT:** Algorithm Design

#### J05 · README bagian 1 sampai 3

**Tanggal:** 11 Desember 2026, minggu kickoff

**Tujuan:** Mengisi identitas, kasus, dan rencana data lapangan di README untuk kasus nomor 34.

**Prompt:**

> (tool AI: Claude) bantu gue mengerjakan dari awal di muali dari isi identitas kasus dan rencana data lapangan di readme [...] dengan nomer kasus 34

**Ringkasan jawaban AI:** AI membuka spreadsheet bank kasus dan menemukan kasus 34, Reseller frozen food. AI menulis jenis UMKM, kelompok kasus, masalah utama, dan tantangan bonus, serta rencana data lapangan Jalur A dengan tiga narasumber. NIM diisi dari baris kasus 34 di spreadsheet.

**Penilaian saya:** benar

**Koreksi & alasan:** Tidak ada kesalahan AI yang saya temukan di entri ini, jadi tidak dihitung sebagai kesalahan AI dikoreksi. Saya mencocokkan nomor kasus, jenis UMKM, masalah utama, dan bonus di README dengan baris No. 34 di spreadsheet, dan NIM di README dengan NIM saya sendiri. Hasilnya ada di `README.md` bagian 1 sampai 3.

**Pilar CT:** Evaluation

### Fase PAS

Entri setelah rilis `v-pts` ditulis di sini, dengan format yang sama.
