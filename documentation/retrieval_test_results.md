# Hasil Pengujian Relevansi Retrieval & Response AI

Dokumen ini merangkum hasil evaluasi *end-to-end* pipeline Semantic Search + LLM (`gemini-embedding-001` + FAISS `IndexFlatL2` + `gemini-3.5-flash-lite`, `top_k=3`, `temperature=0.2`) pada 7 query uji yang mencakup query langsung (*direct*), parafrase/sinonim, dan pertanyaan di luar cakupan knowledge base (*out-of-KB*).

---

## 1. Ringkasan Metrik Pengujian

| ID | Tipe Query | Expected FAQ | Top-1 FAQ | Top-1 Similarity | Top-1 L2 Distance | Gap (Top-1 − Top-2) | Top-3 FAQs | Status Retrieval | Status Jawaban LLM |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| **Q1** | Direct (Ada di KB) | `#3` | `#3` | `0.7932` | `0.4135` | `+0.0743` | `[3, 24, 8]` | Akurat (Rank #1) | Akurat & lengkap |
| **Q2** | Direct (Ada di KB) | `#25` | `#25` | `0.8092` | `0.3815` | `+0.0943` | `[25, 27, 41]` | Akurat (Rank #1) | Akurat & ringkas |
| **Q3** | Parafrase / Sinonim | `#21` | `#21` | `0.7337` | `0.5325` | `+0.0803` | `[21, 8, 43]` | Akurat (Rank #1) | Akurat & empatik |
| **Q4** | Parafrase / Sinonim | `#28` | `#28` | `0.8031` | `0.3938` | `+0.0469` | `[28, 24, 30]` | Akurat (Rank #1) | Akurat & kontekstual |
| **Q5** | Parafrase / Sinonim | `#34` | `#34` | `0.7860` | `0.4281` | `+0.0942` | `[34, 39, 56]` | Akurat (Rank #1) | Akurat & tegas |
| **Q6** | Out-of-KB (Domain E-Commerce) | Tidak ada | `#15` | `0.7186` | `0.5629` | `+0.0115` | `[15, 13, 11]` | Kurang relevan (false positive retrieval) | Grounded (menolak jujur) |
| **Q7** | Out-of-KB (Di luar KB) | Tidak ada | `#40` | `0.6703` | `0.6595` | `+0.0049` | `[40, 31, 56]` | Tidak relevan (false positive retrieval) | Grounded (menolak jujur) |

- **Top-1 Retrieval Accuracy (In-KB, Q1–Q5)**: **5 / 5 (100%)**
- **Grounded Refusal Rate (Out-of-KB, Q6–Q7)**: **2 / 2 (100%)** tanpa halusinasi

---

## 2. Detail Hasil per Query

### Q1 — Direct (Ada di KB)
- **Query**: *"Bagaimana cara membatalkan pesanan yang sudah dibuat?"*
- **Expected FAQ**: FAQ #3 (`Pemesanan`)
- **Top-3 Retrieved**:
  1. **FAQ #3 (Pemesanan)** | `Sim: 0.7932` | `L2: 0.4135` — *Bagaimana cara membatalkan pesanan yang sudah dibuat?*
  2. FAQ #24 (Pengembalian) | `Sim: 0.7189` | `L2: 0.5622` — *Bagaimana prosedur pengembalian barang yang tidak sesuai?*
  3. FAQ #8 (Pemesanan) | `Sim: 0.7041` | `L2: 0.5917` — *Kenapa pesanan saya otomatis dibatalkan sistem?*
- **Jawaban LLM**:
  > Halo! Terima kasih telah menghubungi Customer Service kami.
  >
  > Pesanan yang sudah dibuat dapat dibatalkan melalui halaman 'Pesanan Saya' selama status pesanan tersebut masih 'Diproses'. Perlu diingat bahwa setelah status pesanan berubah menjadi 'Dikirim', pembatalan sudah tidak dapat dilakukan.
  >
  > Jika ada hal lain yang ingin ditanyakan, silakan beri tahu kami ya. Selamat berbelanja kembali!

### Q2 — Direct (Ada di KB)
- **Query**: *"Berapa lama proses refund setelah pengembalian disetujui?"*
- **Expected FAQ**: FAQ #25 (`Pengembalian`)
- **Top-3 Retrieved**:
  1. **FAQ #25 (Pengembalian)** | `Sim: 0.8092` | `L2: 0.3815` — *Berapa lama proses refund setelah pengembalian disetujui?*
  2. FAQ #27 (Pengembalian) | `Sim: 0.7149` | `L2: 0.5702` — *Ke mana dana refund akan dikembalikan?*
  3. FAQ #41 (Promo) | `Sim: 0.7040` | `L2: 0.5920` — *Apakah cashback dari promo langsung masuk ke saldo?*
- **Jawaban LLM**:
  > Halo! Terima kasih telah menghubungi kami.
  >
  > Dana refund biasanya akan diproses dalam waktu 3-7 hari kerja setelah barang yang dikembalikan diterima dan diverifikasi oleh penjual. Jika ada hal lain yang ingin ditanyakan, silakan beri tahu kami ya!

### Q3 — Parafrase / Sinonim
- **Query**: *"Saldo rekening saya sudah terpotong, tapi di aplikasi tagihannya masih tertulis belum lunas, kenapa ya?"*
- **Expected FAQ**: FAQ #21 (`Pembayaran`)
- **Top-3 Retrieved**:
  1. **FAQ #21 (Pembayaran)** | `Sim: 0.7337` | `L2: 0.5325` — *Kenapa pembayaran saya berhasil dipotong tapi status pesanan masih belum terbayar?*
  2. FAQ #8 (Pemesanan) | `Sim: 0.6534` | `L2: 0.6931` — *Kenapa pesanan saya otomatis dibatalkan sistem?*
  3. FAQ #43 (Produk) | `Sim: 0.6496` | `L2: 0.7008` — *Apakah stok yang tertera di aplikasi selalu update secara real-time?*
- **Jawaban LLM**:
  > Halo Kak, mohon maaf atas ketidaknyamanannya. Hal tersebut biasanya terjadi karena adanya keterlambatan sinkronisasi sistem pembayaran. Silakan tunggu selama 15-30 menit, atau Kakak dapat menghubungi tim Customer Service jika status pesanan belum juga berubah. Terima kasih.

### Q4 — Parafrase / Sinonim
- **Query**: *"Kalau saya mau balikin barang karena berubah pikiran aja, ongkir kirim baliknya siapa yang bayar?"*
- **Expected FAQ**: FAQ #28 (`Pengembalian`)
- **Top-3 Retrieved**:
  1. **FAQ #28 (Pengembalian)** | `Sim: 0.8031` | `L2: 0.3938` — *Apakah biaya ongkos kirim pengembalian ditanggung pembeli?*
  2. FAQ #24 (Pengembalian) | `Sim: 0.7562` | `L2: 0.4877` — *Bagaimana prosedur pengembalian barang yang tidak sesuai?*
  3. FAQ #30 (Pengembalian) | `Sim: 0.7447` | `L2: 0.5106` — *Apakah bisa menukar barang dengan ukuran/warna lain daripada refund?*
- **Jawaban LLM**:
  > Halo! Baik, saya bantu jelaskan mengenai biaya pengiriman pengembalian barang.
  >
  > Jika pengembalian dilakukan karena alasan pribadi (seperti berubah pikiran dan bukan karena kesalahan penjual), maka biaya ongkos kirim pengembalian tersebut ditanggung oleh pembeli.
  >
  > Jika ada hal lain yang ingin ditanyakan, silakan beri tahu saya ya. Terima kasih!

### Q5 — Parafrase / Sinonim
- **Query**: *"Boleh gak sih bikin dua akun pakai satu alamat email yang sama biar dapat diskon?"*
- **Expected FAQ**: FAQ #34 (`Akun`)
- **Top-3 Retrieved**:
  1. **FAQ #34 (Akun)** | `Sim: 0.7860` | `L2: 0.4281` — *Apakah bisa memiliki lebih dari satu akun dengan email yang sama?*
  2. FAQ #39 (Promo) | `Sim: 0.6918` | `L2: 0.6163` — *Apakah promo bisa digabung dengan diskon member?*
  3. FAQ #56 (Promo) | `Sim: 0.6838` | `L2: 0.6324` — *Apakah member baru mendapat diskon khusus?*
- **Jawaban LLM**:
  > Halo! Terima kasih telah menghubungi kami.
  >
  > Mohon maaf, satu alamat email hanya dapat digunakan untuk satu akun saja demi menjaga keamanan dan mencegah penyalahgunaan promo.

### Q6 — Out-of-KB (Domain E-Commerce)
- **Query**: *"Apakah tersedia layanan pengiriman ke luar negeri (internasional)?"*
- **Expected FAQ**: Tidak tersedia di KB
- **Top-3 Retrieved**:
  1. FAQ #15 (Pengiriman) | `Sim: 0.7186` | `L2: 0.5629` — *Apakah bisa memilih jasa pengiriman sendiri saat checkout?*
  2. FAQ #13 (Pengiriman) | `Sim: 0.7071` | `L2: 0.5857` — *Apakah ongkos kirim sudah termasuk asuransi pengiriman?*
  3. FAQ #11 (Pengiriman) | `Sim: 0.7058` | `L2: 0.5885` — *Apakah tersedia opsi pengiriman same-day?*
- **Jawaban LLM**:
  > Halo! Mohon maaf, informasi mengenai layanan pengiriman ke luar negeri (internasional) saat ini belum tersedia dalam knowledge base FAQ kami. Untuk bantuan lebih lanjut, silakan menghubungi tim Customer Service kami ya. Terima kasih!

### Q7 — Out-of-KB (Tidak Ada di KB)
- **Query**: *"Bagaimana cara mendaftar program affiliate untuk mendapatkan komisi promosi?"*
- **Expected FAQ**: Tidak tersedia di KB
- **Top-3 Retrieved**:
  1. FAQ #40 (Promo) | `Sim: 0.6703` | `L2: 0.6595` — *Bagaimana cara mendapatkan info promo terbaru?*
  2. FAQ #31 (Akun) | `Sim: 0.6654` | `L2: 0.6691` — *Bagaimana cara mendaftar akun baru?*
  3. FAQ #56 (Promo) | `Sim: 0.6651` | `L2: 0.6698` — *Apakah member baru mendapat diskon khusus?*
- **Jawaban LLM**:
  > Halo! Mohon maaf, informasi mengenai cara mendaftar program affiliate untuk mendapatkan komisi promosi belum tersedia dalam knowledge base FAQ kami saat ini. Silakan menghubungi tim Customer Service kami untuk mendapatkan bantuan lebih lanjut. Ada hal lain terkait akun atau promo yang bisa saya bantu?

---

## 3. Analisis Kritis Relevansi

1. **Retrieval Akurat pada Query Direct dan Parafrase (`Q1`–`Q5`)**
   - Seluruh 5 query yang jawabannya ada di knowledge base berhasil menemukan FAQ target di **Rank #1**, baik untuk pertanyaan persis (`Q1`, `Q2`) maupun parafrase dengan bahasa sehari-hari (`Q3`, `Q4`, `Q5`).
   - Kemampuan *semantic search* terlihat jelas pada **Q3** (*"saldo rekening terpotong / tagihan belum lunas"* → FAQ #21 *"pembayaran dipotong / status belum terbayar"*) dan **Q4** (*"balikin barang karena berubah pikiran / ongkir kirim balik"* → FAQ #28 *"ongkos kirim pengembalian / alasan pribadi"*).
   - Pada **Q4**, LLM juga menunjukkan penalaran kontekstual yang baik dengan memetakan *"berubah pikiran"* ke klausa *"alasan pribadi (bukan karena kesalahan penjual)"* sehingga jawabannya langsung tepat sasaran.

2. **Noise pada Rank #2–#3 dan Risiko False-Positive Retrieval (`Q3`, `Q5`, `Q6`, `Q7`)**
   - Pada **Q3** (`FAQ #43` tentang stok real-time) dan **Q5** (`FAQ #39`, `#56` tentang promo/diskon), hasil Rank #2–#3 hanya berbagi kata atau tema permukaan. Meski tidak merusak jawaban akhir karena Rank #1 sangat dominan, entri *noise* ini menambah token konteks yang tidak diperlukan.
   - Pada **Q6** dan **Q7** (Out-of-KB), FAISS tetap memaksa mengembalikan 3 entri terdekat karena belum ada *relevance threshold*. Menariknya, skor Top-1 **Q6** (`0.7186`, masih dalam domain pengiriman) hanya terpaut `0.0151` dari **Q3** yang valid (`0.7337`). Artinya, ambang batas (*threshold*) statis saja rawan *false positive* atau *false negative*.
   - **Sinyal pembeda penting**: pada seluruh query in-KB (`Q1`–`Q5`), selisih skor antara Rank #1 dan Rank #2 cukup tegas (`+0.0469` hingga `+0.0943`), sedangkan pada query Out-of-KB (`Q6`, `Q7`) skor Top-1 hingga Top-3 cenderung datar (`gap ≤ 0.0115`).

3. **Kualitas Grounding LLM pada Kasus Out-of-KB (`Q6`, `Q7`)**
   - Desain prompt terstruktur (`PERSONA`, `TASK`, `CONTEXT`, `FORMAT`) dan `temperature=0.2` bekerja sangat efektif: pada kedua kasus Out-of-KB, LLM tidak mengarang kebijakan pengiriman internasional maupun program affiliate, melainkan mengakui keterbatasan informasi secara sopan dan mengarahkan pelanggan ke tim Customer Service.
   - Catatan minor pada **Q7**: kalimat penutup LLM (*"Ada hal lain terkait akun atau promo yang bisa saya bantu?"*) sedikit terpengaruh kategori konteks yang ikut masuk ke prompt (`Promo` & `Akun`), yang memperkuat pentingnya *filtering* konteks sebelum masuk ke tahap generasi.
