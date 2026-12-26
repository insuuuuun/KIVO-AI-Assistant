# KIVO-AI-Assistant
Development of KIVO, a compact personal AI desktop robot featuring an expressive digital face, voice interaction, and modular software architecture.

# Kivo Vace

Asisten suara AI dengan **wajah animasi** bergaya mata neon. Kivo mendengarkan lewat mikrofon, berpikir memakai LLM cloud, lalu menjawab dengan suara, sementara ekspresi wajahnya ikut berubah sesuai keadaan.

![Desain UI Kivo Vace](docs/images/ui-design.jpeg)


> Gambar di atas adalah desain UI Kivo Vace: empat status utama (Idle, Listening, Thinking, Speaking), enam ekspresi tambahan, dan contoh indikator status.

## Fitur

- **Wajah animasi** (HTML + SVG + CSS, tanpa library): 4 status utama dan 6 ekspresi tambahan, lengkap dengan efek glow, kedip otomatis, dan animasi mulut.
- **Wake word "Halo Kivo"**, dengan toleransi salah dengar (misalnya "Vivo" dijawab "Eh, apa kamu memanggilku?").
- **Speech-to-text** bahasa Indonesia (Google STT lewat `SpeechRecognition`).
- **LLM cloud** lewat MindRouter (API kompatibel OpenAI), saat ini memakai `mindrouter/deepseek-v4.1-flash`.
- **Text-to-speech** dengan suara macOS (`say`, suara Indonesia "Damayanti").
- **Ekspresi yang dikendalikan LLM**: minta "tunjukkan wajah sedih" dan Kivo benar-benar berekspresi sedih.
- **Percakapan lanjutan** tanpa wake word selama beberapa detik setelah Kivo menjawab.

## Cara kerja singkat

```
Mikrofon -> deteksi suara -> STT -> wake word -> LLM -> TTS -> Speaker
                                                  |
                                                  +--> tag ekspresi -> wajah Kivo (GUI)
```

Detail lengkap ada di [docs/architecture.md](docs/architecture.md).

## Mulai cepat

Prasyarat: macOS, Python 3, [Homebrew](https://brew.sh), akun MindRouter dengan saldo dan API key.

```bash
git clone <url-repo-ini>
cd kivo-face

python3 -m venv .venv
source .venv/bin/activate

brew install flac
pip install -r requirements.txt

cp .env.example .env        # lalu isi MINDROUTER_API_KEY di file .env

python main_full.py
```

Saat pertama kali jalan, izinkan akses **Microphone** untuk Terminal atau VS Code. Tunggu sekitar satu detik selagi Kivo mengukur noise ruangan, lalu ucapkan **"Halo Kivo"**.

Panduan lengkap: [docs/setup.md](docs/setup.md).

## Contoh penggunaan

| Ucapan | Hasil |
|---|---|
| "Halo Kivo" | Dijawab "Ya?", lalu menunggu pertanyaanmu |
| "Halo Kivo, jam berapa sekarang?" | Langsung dijawab |
| "Vivo" | "Eh, apa kamu memanggilku?" |
| "Kivo, tunjukkan wajah sedih" | Wajah berubah sedih sambil menjawab |
| "Pura-pura ngantuk dong" | Wajah mengantuk dengan huruf "Zz" |

## Struktur proyek

```
kivo-face/
├── main_full.py        # aplikasi utama: wake word + STT + LLM + GUI + TTS
├── kivo_vace_ui.html   # wajah Kivo (bisa dibuka sendiri di browser)
├── main.py             # demo: GUI saja, berganti ekspresi otomatis
├── main_llm.py         # versi awal: input ketik + LLM + TTS (opsional, butuh `pip install anthropic`)
├── requirements.txt    # dependensi Python
├── .env.example        # contoh konfigurasi (salin menjadi .env)
├── .gitignore
├── LICENSE
└── docs/               # dokumentasi
    ├── setup.md
    ├── configuration.md
    ├── architecture.md
    ├── expressions.md
    ├── troubleshooting.md
    ├── roadmap.md
    └── images/
```

## Dokumentasi

| Dokumen | Isi |
|---|---|
| [Setup](docs/setup.md) | Instalasi, API key, menjalankan |
| [Konfigurasi](docs/configuration.md) | Semua parameter yang bisa diubah |
| [Arsitektur](docs/architecture.md) | Alur data, state machine, wake word, ekspresi |
| [Ekspresi](docs/expressions.md) | Daftar ekspresi, API JavaScript, cara menambah ekspresi |
| [Troubleshooting](docs/troubleshooting.md) | Error umum dan solusinya |
| [Roadmap](docs/roadmap.md) | Rencana pengembangan |


## Status

Prototipe yang aktif dikembangkan. Dikembangkan dan dijalankan di macOS (Apple Silicon) dengan Python 3.14.
