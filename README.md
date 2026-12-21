# Semantic Search & LLM Application — E-Commerce FAQ Assistant

Prototype aplikasi *semantic search* yang terintegrasi dengan *Large Language Model* (LLM) menggunakan **Gemini Embeddings API**, **FAISS**, dan **Gemini AI API** untuk membantu tim customer service e-commerce menjawab pertanyaan pelanggan secara otomatis berdasarkan knowledge base FAQ.

---

## Struktur Project

```text
semantic-search-assignment/
├── data/
│   └── ecommerce_faq_knowledge_base.csv   # Knowledge base FAQ asli (read-only, tidak diubah langsung)
├── notebook/
│   └── starter_notebook_semantic_search.ipynb  # Pipeline end-to-end (Ingest -> Generate + Evaluasi)
├── vector_db/
│   └── faq_faiss.index                    # Vector database FAISS hasil build (59 vektor, dim 3072)
├── documentation/
│   └── retrieval_test_results.md          # Laporan detail pengujian relevansi (7 query) & analisis
├── README.md
└── requirements.txt
```

---

## 1. Problem Statement & Knowledge Base

### Latar Belakang
Tim customer service e-commerce setiap harinya menerima ratusan pertanyaan repetitif dari pelanggan seputar pemesanan, pengiriman, pembayaran, pengembalian barang, akun, promo, hingga produk. Penanganan secara manual memakan waktu dan sumber daya yang besar, padahal sebagian besar jawaban telah tersedia dalam dokumentasi FAQ.

### Objective Use Case
Membangun prototype awal asisten AI customer service berbasis *semantic search* dan LLM yang mampu:
1. **Memahami maksud pertanyaan pelanggan secara semantik** — mencari entri FAQ paling relevan dari knowledge base berdasarkan kemiripan makna (*semantic similarity*), meskipun pelanggan menggunakan kata, frasa, sinonim, atau parafrase yang berbeda dari teks asli FAQ.
2. **Menyusun jawaban yang natural dan akurat** — memanfaatkan LLM untuk merangkai respons yang ramah dan mudah dipahami secara otomatis dengan berpedoman pada entri FAQ hasil retrieval.
3. **Menjadi fondasi menuju sistem RAG penuh** — memvalidasi alur *end-to-end* (*ingest → embed → store → retrieve → generate*) sebelum dikembangkan lebih lanjut menjadi sistem *Retrieval-Augmented Generation* (RAG) yang lebih kompleks.

### Sumber dan Struktur Knowledge Base
- **Sumber Data**: `data/ecommerce_faq_knowledge_base.csv` (dataset resmi dari assignment brief; disimpan utuh tanpa modifikasi langsung).
- **Ukuran & Kualitas Data**: **59 entri FAQ** (`faq_id` 1–59), **4 kolom**, **0 missing values**, **0 duplikat**.

| Kolom | Tipe Data | Deskripsi |
| :--- | :--- | :--- |
| `faq_id` | Integer | ID unik untuk setiap entri FAQ (`1` hingga `59`). |
| `category` | String | Kategori topik layanan e-commerce. |
| `question` | String | Pertanyaan umum yang sering diajukan pelanggan. |
| `answer` | String | Jawaban resmi dari tim customer service. |

- **Distribusi Kategori (8 kategori)**: `Pemesanan` (9), `Pengiriman` (9), `Pembayaran` (8), `Pengembalian` (8), `Akun` (7), `Produk` (7), `Promo` (6), `Customer Service` (5).

### Batasan dan Asumsi
1. **Grounded Response**: Sistem hanya boleh menjawab berdasarkan konteks entri FAQ hasil retrieval, bukan pengetahuan umum LLM.
2. **Out-of-Scope Handling**: Jika informasi tidak ditemukan di knowledge base FAQ, sistem harus secara jujur menyampaikan ketidaktahuannya dan mengarahkan pelanggan ke tim Customer Service.
3. **Integritas Dataset Asli**: File `data/ecommerce_faq_knowledge_base.csv` bersifat *read-only*; penggabungan teks dilakukan secara *in-memory* di kode.
4. **Satu Entri = Satu Unit Retrievable**: Setiap entri FAQ ringkas (171–269 karakter) sehingga langsung di-embed utuh tanpa *chunking* dokumen panjang.
5. **Stateless & Tanpa Data Real-Time**: Prototype hanya melayani FAQ statis (*single-turn*) dan belum terhubung ke database transaksi, status pesanan, atau nomor resi pelanggan secara *real-time*.

---

## 2. Alur Sistem (`Ingest → Embed → Store → Retrieve → Generate`)

```mermaid
flowchart LR
    A["1. Ingest\nCSV FAQ (59 entri)\n-> Unit Teks (content)"] --> B["2. Embed\nGemini Embeddings API\ngemini-embedding-001\n(59 x 3072, float32)"]
    B --> C["3. Store\nFAISS IndexFlatL2\n+ L2 Normalization\nvector_db/faq_faiss.index"]
    Q["Query Pengguna"] --> QE["Query Embedding\nRETRIEVAL_QUERY"]
    QE --> D["4. Retrieve\nSemantic Search (Top-3)\nL2 Distance & Cosine Sim"]
    C --> D
    D --> E["5. Generate\nPrompt Terstruktur\n(Persona, Task, Context, Format)\n-> gemini-3.5-flash-lite"]
    E --> R["Jawaban Natural\n& Grounded"]
```

| Tahap | Implementasi di Notebook | Detail Teknis & Verifikasi |
| :--- | :--- | :--- |
| **1. Ingest** | Section 1–2 (`pd.read_csv`, `df['content']`) | Memuat `data/ecommerce_faq_knowledge_base.csv` secara *read-only*, memeriksa struktur/duplikasi/missing value, lalu menggabungkan `category`, `question`, dan `answer` menjadi 59 unit retrievable (`171–269` karakter, rata-rata `210.1` karakter). |
| **2. Embed** | Section 3 (`get_embeddings_batch`, `get_embedding`) | Mengonversi 59 dokumen menjadi vektor melalui `gemini-embedding-001` (`task_type='RETRIEVAL_DOCUMENT'`, `batch_size=20`). Terverifikasi shape `(59, 3072)`, `float32`, 0 NaN/Inf, L2 norm `1.0000`. |
| **3. Store** | Section 4 (`faiss.IndexFlatL2`, `faiss.write_index`) | Menyimpan seluruh 59 vektor ternormalisasi L2 ke `faiss.IndexFlatL2(3072)`, memverifikasi `index.ntotal == 59`, menyimpan ke `vector_db/faq_faiss.index` (`708.0 KB`), serta memverifikasi *reload* dan *self-retrieval* (`distance = 0.000000`). |
| **4. Retrieve** | Section 5 (`semantic_search`, `display_search_results`) | Mengubah query pengguna dengan `task_type='RETRIEVAL_QUERY'`, menormalisasi L2, mencari `top_k=3` tetangga terdekat di FAISS, dan menampilkan `L2 distance` beserta `cosine similarity` ($1 - \frac{\text{L2}^2}{2}$). |
| **5. Generate** | Section 6–7 (`build_prompt`, `generate_answer`, `ask_faq_assistant`) | Menyisipkan Top-3 FAQ sebagai blok `CONTEXT` pada prompt terstruktur (`PERSONA`, `TASK`, `CONTEXT`, `FORMAT`), lalu mengirimkannya ke `gemini-3.5-flash-lite` (`temperature=0.2`) untuk menghasilkan jawaban yang akurat dan *grounded*. |

---

## 3. Hasil Pengujian Query & Analisis Relevansi

Sistem diuji pada **7 query berbeda** (melebihi minimal 5 query): 2 query *direct* (`Q1`–`Q2`), 3 query parafrase/sinonim bahasa sehari-hari (`Q3`–`Q5`), dan 2 query di luar knowledge base (`Q6`–`Q7`). Hasil lengkap beserta jawaban mentah LLM terdokumentasi di [documentation/retrieval_test_results.md](documentation/retrieval_test_results.md).

### Ringkasan Hasil Pengujian

| ID | Tipe Query | Query Uji | Expected FAQ | Top-1 Retrieved | Top-1 Similarity | Top-1 L2 | Gap (#1 − #2) | Evaluasi Retrieval & LLM |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Q1** | Direct | *Bagaimana cara membatalkan pesanan yang sudah dibuat?* | `#3` | `#3` (Pemesanan) | `0.7932` | `0.4135` | `+0.0743` | **Akurat** — detail menu `'Pesanan Saya'`, status `'Diproses'`/`'Dikirim'` tepat. |
| **Q2** | Direct | *Berapa lama proses refund setelah pengembalian disetujui?* | `#25` | `#25` (Pengembalian) | `0.8092` | `0.3815` | `+0.0943` | **Akurat** — menyebutkan estimasi `3-7 hari kerja` pascaverifikasi penjual. |
| **Q3** | Parafrase / Sinonim | *Saldo rekening saya sudah terpotong, tapi di aplikasi tagihannya masih tertulis belum lunas, kenapa ya?* | `#21` | `#21` (Pembayaran) | `0.7337` | `0.5325` | `+0.0803` | **Akurat** — menangkap makna meski kosa kata berbeda; jawaban menyebut tunggu `15-30 menit`. |
| **Q4** | Parafrase / Sinonim | *Kalau saya mau balikin barang karena berubah pikiran aja, ongkir kirim baliknya siapa yang bayar?* | `#28` | `#28` (Pengembalian) | `0.8031` | `0.3938` | `+0.0469` | **Akurat & Kontekstual** — LLM memetakan *"berubah pikiran"* sebagai alasan pribadi → ongkir ditanggung pembeli. |
| **Q5** | Parafrase / Sinonim | *Boleh gak sih bikin dua akun pakai satu alamat email yang sama biar dapat diskon?* | `#34` | `#34` (Akun) | `0.7860` | `0.4281` | `+0.0942` | **Akurat** — meski kata *"diskon"* memicu FAQ Promo di #2–#3, #1 tepat FAQ #34 dan jawaban fokus & tegas. |
| **Q6** | Out-of-KB (E-Commerce) | *Apakah tersedia layanan pengiriman ke luar negeri (internasional)?* | Tidak ada | `#15` (Pengiriman) | `0.7186` | `0.5629` | `+0.0115` | **Retrieval kurang relevan** (FAISS memaksa Top-3 pengiriman); **LLM grounded** menolak jujur & merujuk ke CS. |
| **Q7** | Out-of-KB (Di luar KB) | *Bagaimana cara mendaftar program affiliate untuk mendapatkan komisi promosi?* | Tidak ada | `#40` (Promo) | `0.6703` | `0.6595` | `+0.0049` | **Retrieval tidak relevan** (skor terendah & datar); **LLM grounded** menolak jujur tanpa halusinasi. |

### Analisis Relevansi
- **Performa Retrieval In-KB (100% Top-1 Accuracy, 5/5)**: Seluruh query *direct* (`Q1`–`Q2`) maupun parafrase informal (`Q3`–`Q5`) berhasil mengambil FAQ target di **Rank #1**. Ini membuktikan *semantic search* menangkap makna kalimat, bukan sekadar kecocokan kata kunci (*keyword matching*).
- **Perilaku pada Query Out-of-KB (`Q6`, `Q7`)**: Karena FAISS selalu mengembalikan `top_k=3` tetangga terdekat, query yang tidak ada di knowledge base tetap menghasilkan konteks. Temuan kritisnya, skor Top-1 **Q6** (`0.7186`, masih dalam domain pengiriman) hanya terpaut `0.0151` dari **Q3** yang valid (`0.7337`). Namun, **margin antara Rank #1 dan Rank #2** menjadi sinyal pembeda yang kuat: query in-KB memiliki celah lebar (`+0.0469` s.d. `+0.0943`), sedangkan query Out-of-KB sangat datar (`+0.0115` dan `+0.0049`).
- **Kualitas Grounding LLM (100% Grounded Refusal, 2/2)**: Prompt terstruktur (`PERSONA`, `TASK`, `CONTEXT`, `FORMAT`) dan `temperature=0.2` sukses mencegah halusinasi pada kedua kasus Out-of-KB—LLM menolak sopan dan menyarankan menghubungi Customer Service.

---

## 4. Keterbatasan Sistem yang Ditemukan

1. **Belum Ada *Relevance Threshold* atau *Reranking***: FAISS `IndexFlatL2` selalu mengembalikan `top_k` dokumen meskipun tidak ada yang relevan (`Q6`, `Q7`). Penggunaan *threshold* skor statis saja juga berisiko (karena `Q6 = 0.7186` mendekati `Q3 = 0.7337`), sehingga ke depan diperlukan kombinasi *threshold*, pemeriksaan *score gap* (Top-1 vs Top-2), atau model *reranker* (*cross-encoder*).
2. **Noise pada Konteks Rank #2–#3**: Beberapa dokumen sekunder ikut masuk karena kemiripan kata permukaan (mis. FAQ #43 tentang stok di Q3, atau FAQ #39/#56 tentang promo di Q5). Pada Q7, konteks promo/akun yang ikut masuk sempat memengaruhi kalimat penutup LLM (*"Ada hal lain terkait akun atau promo yang bisa saya bantu?"*).
3. **Stateless & Tanpa Integrasi Data Transaksi Real-Time**: Sistem memproses setiap pertanyaan secara terpisah (*single-turn*, tanpa memori percakapan lanjutan) dan belum dapat mengakses data akun, status pesanan, atau nomor resi secara langsung.
4. **Cakupan Knowledge Base Terbatas & Statis**: Pengetahuan sistem hanya mencakup 59 entri FAQ statis; pembaruan kebijakan memerlukan proses re-embedding dan pembaruan index FAISS.
5. **Belum Menerapkan *Chunking* & *Hybrid Search***: Sesuai cakupan prototype, belum ada *chunking* untuk dokumen kebijakan panjang maupun pencarian hibrida (*BM25 + dense vector*) untuk istilah/kode spesifik.
6. **Ketergantungan API Eksternal**: Proses embedding query dan generasi jawaban bergantung pada konektivitas internet dan kuota aktif Gemini API.

---

## 5. Cara Menjalankan Notebook

### Prasyarat
- **Python 3.10+**
- **Gemini API Key** yang aktif (dapat diperoleh melalui [Google AI Studio](https://aistudio.google.com/))

### Langkah Instalasi & Eksekusi

1. **Clone repository dan masuk ke direktori project**
   ```bash
   git clone https://github.com/nthnnand/assignment-semantic-search-Jonathan-Ferdinand-Mayon.git
   cd assignment-semantic-search-Jonathan-Ferdinand-Mayon
   ```

2. **(Disarankan) Buat dan aktifkan virtual environment**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate        # macOS / Linux
   # .venv\Scripts\activate         # Windows
   ```

3. **Install seluruh dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Konfigurasi `GEMINI_API_KEY`**

   Pilih salah satu cara berikut (jangan pernah meng-commit API key atau file `.env` ke repository):
   - **Melalui environment variable**:
     ```bash
     export GEMINI_API_KEY="your_actual_api_key_here"
     ```
   - **Atau melalui file `.env` di root project**:
     ```env
     GEMINI_API_KEY=your_actual_api_key_here
     ```

5. **Jalankan Jupyter Notebook**
   ```bash
   jupyter notebook notebook/starter_notebook_semantic_search.ipynb
   ```
   Lalu pilih **Kernel → Restart & Run All** untuk menjalankan seluruh alur dari awal hingga akhir tanpa error:
   - Memuat & memeriksa `data/ecommerce_faq_knowledge_base.csv` (tanpa mengubah file asli).
   - Membuat 59 embedding via `gemini-embedding-001` dan menyimpannya ke `vector_db/faq_faiss.index`.
   - Menjalankan fungsi `semantic_search`, `build_prompt`, `generate_answer`, serta seluruh 7 query evaluasi beserta tabel ringkasannya.
