# Eksperimen Prompting & Parameter Decoding (`deepseek/deepseek-v4.1-flash` via OpenRouter)

Proyek ini berisi Jupyter Notebook untuk menguji model **`deepseek/deepseek-v4.1-flash`** melalui API OpenRouter pada 4 teknik prompting (*Zero-Shot*, *Few-Shot*, *Role Playing & Structured Output*, serta *Chain-of-Thought & Defensive Prompting*) dengan beberapa kombinasi parameter decoding (`temperature`, `top_p`, `top_k`, `max_tokens`), lalu menyimpan seluruh hasil respons beserta konfigurasinya ke dalam file log JSON.

---

## Struktur Direktori

```text
.
├── .env.example                          # Template variabel lingkungan (API key OpenRouter)
├── .gitignore                            # Mengabaikan .venv, .env, cache, dan checkpoints
├── .python-version                       # Versi Python proyek (3.12)
├── pyproject.toml                        # Definisi proyek & dependensi (dikelola uv)
├── uv.lock                               # Lockfile dependensi uv
├── README.md                             # Dokumentasi instalasi dan cara menjalankan proyek
├── experiment_openrouter_deepseek.ipynb  # Notebook utama eksperimen
└── logs/                                 # Direktori output file log hasil eksperimen (.json)
```

---

## Prasyarat

- **[uv](https://docs.astral.sh/uv/)** sudah terpasang di sistem.
- **API Key OpenRouter** yang aktif (dapat dibuat di [openrouter.ai/keys](https://openrouter.ai/keys)).

---

## Instalasi & Setup Environment (`uv`)

1. **Sinkronisasi environment dan instalasi seluruh library** (akan membuat `.venv` otomatis dengan Python 3.12):
   ```powershell
   uv sync
   ```

2. **Konfigurasi API Key OpenRouter**:
   Salin `.env.example` menjadi `.env`:
   ```powershell
   Copy-Item .env.example .env
   ```
   Lalu buka file `.env` dan isi `OPENROUTER_API_KEY` dengan API key Anda:
   ```env
   OPENROUTER_API_KEY=sk-or-v1-xxxxxxxxxxxxxxxxxxxxxxxx
   OPENROUTER_SITE_URL=http://localhost
   OPENROUTER_APP_NAME=TK01-AI-Prompt-Experiment
   ```

---

## Cara Menjalankan Notebook

### Opsi 1: Melalui VS Code (Direkomendasikan)
1. Buka `experiment_openrouter_deepseek.ipynb` di VS Code.
2. Klik **Select Kernel** di pojok kanan atas, lalu pilih interpreter `.venv` (`Python 3.12`).
3. Klik **Run All** untuk mengeksekusi seluruh sel dari awal hingga akhir.

### Opsi 2: Melalui JupyterLab
Jalankan perintah berikut dari root direktori proyek:
```powershell
uv run jupyter lab
```
Kemudian buka `experiment_openrouter_deepseek.ipynb` di browser dan jalankan seluruh sel.

### Opsi 3: Eksekusi Langsung via CLI
```powershell
uv run jupyter nbconvert --to notebook --execute --inplace experiment_openrouter_deepseek.ipynb
```

---

## Format Output Log JSON

Setelah notebook selesai dijalankan, dua file log akan dibuat di folder `logs/`:
- `logs/experiment_results_<YYYYMMDD_HHMMSS>.json` — arsip berstempel waktu.
- `logs/experiment_results_latest.json` — salinan hasil eksperimen terbaru.

Setiap file JSON memiliki struktur:
- `metadata`: informasi model (`deepseek/deepseek-v4.1-flash`), provider (`OpenRouter`), waktu eksekusi UTC, jumlah run sukses/gagal, dan daftar konfigurasi parameter.
- `results`: array berisi 16 objek hasil eksekusi (`4 prompt × 4 konfigurasi parameter`), masing-masing mencatat `run_id`, `prompt_id`, `prompt_name`, `system_prompt`, `user_prompt`, `parameters`, `status`, `response_text`, `finish_reason`, `usage` (`prompt_tokens`, `completion_tokens`, `total_tokens`), `latency_seconds`, `checks` (validasi JSON untuk Prompt 3 & deteksi injeksi untuk Prompt 4), serta `error` jika terjadi kegagalan.
