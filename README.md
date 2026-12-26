# Kivo Vace

Asisten suara AI dengan **wajah animasi** bergaya mata neon. Kivo mendengarkan lewat mikrofon, berpikir memakai LLM cloud, lalu menjawab dengan suara, sementara ekspresi wajahnya ikut berubah sesuai keadaan.

![Desain UI Kivo Vace](docs/images/ui-design.jpeg)

*Desain UI Kivo Vace: empat status utama (Idle, Listening, Thinking, Speaking), enam ekspresi tambahan, dan contoh indikator status.*

> **Status repo:** repo ini berisi **dokumentasi dan desain UI** proyek Kivo Vace. Kode sumbernya belum disertakan di sini. Dokumen di folder [`docs/`](docs/) menjelaskan rancangan, konfigurasi, dan cara kerjanya.

## Tentang proyek

Kivo Vace adalah prototipe asisten suara yang dirancang sebagai "kotak asisten AI" dengan layar wajah. Tujuan jangka panjangnya adalah perangkat embedded yang punya suara sendiri dan bisa merangkum informasi penting dari berbagai sumber.

## Fitur

- **Wajah animasi** (HTML, SVG, CSS): 4 status utama dan 6 ekspresi tambahan, dengan efek glow, kedip otomatis, dan animasi mulut.
- **Wake word "Halo Kivo"**, dengan toleransi salah dengar (misalnya "Vivo" dijawab "Eh, apa kamu memanggilku?").
- **Speech-to-text** bahasa Indonesia.
- **LLM cloud** lewat API yang kompatibel dengan OpenAI (MindRouter).
- **Text-to-speech** dengan suara macOS (suara Indonesia "Damayanti").
- **Ekspresi yang dikendalikan LLM**: minta "tunjukkan wajah sedih" dan Kivo berekspresi sedih.
- **Percakapan lanjutan** tanpa wake word selama beberapa detik setelah Kivo menjawab.

## Contoh interaksi

| Ucapan | Hasil |
|---|---|
| "Halo Kivo" | Dijawab "Ya?", lalu menunggu pertanyaan |
| "Halo Kivo, jam berapa sekarang?" | Langsung dijawab |
| "Vivo" | "Eh, apa kamu memanggilku?" |
| "Kivo, tunjukkan wajah sedih" | Wajah berubah sedih sambil menjawab |
| "Pura-pura ngantuk dong" | Wajah mengantuk dengan huruf "Zz" |

## Cara kerja

```mermaid
flowchart LR
    MIC[Mikrofon] --> VAD[Deteksi suara]
    VAD --> STT[Speech-to-text]
    STT --> WAKE{Wake word<br/>atau sesi aktif?}
    WAKE -- tidak --> VAD
    WAKE -- ya --> LLM[LLM cloud]
    LLM --> PARSE[Pisahkan tag ekspresi]
    PARSE --> TTS[Text-to-speech]
    PARSE --> GUI[Wajah Kivo]
    TTS --> SPK[Speaker]
```

Penjelasan lengkap: [docs/architecture.md](docs/architecture.md).

## Teknologi

| Bagian | Teknologi |
|---|---|
| Wajah (GUI) | HTML, SVG, CSS, JavaScript |
| Jendela desktop | Python, `pywebview` |
| Deteksi suara | `sounddevice`, `numpy` |
| Speech-to-text | `SpeechRecognition` (Google STT) |
| LLM | `openai` SDK ke MindRouter (`deepseek-v4.1-flash`) |
| Text-to-speech | perintah `say` di macOS |

Dikembangkan di macOS (Apple Silicon) dengan Python 3.14.

## Dokumentasi

| Dokumen | Isi |
|---|---|
| [Setup](docs/setup.md) | Instalasi, API key, menjalankan |
| [Konfigurasi](docs/configuration.md) | Semua parameter yang bisa diubah |
| [Arsitektur](docs/architecture.md) | Alur data, state machine, wake word, ekspresi |
| [Ekspresi](docs/expressions.md) | Daftar ekspresi, API JavaScript, cara menambah ekspresi |
| [Troubleshooting](docs/troubleshooting.md) | Error umum dan solusinya |
| [Roadmap](docs/roadmap.md) | Rencana pengembangan |

## Isi repo

```
.
├── README.md
├── LICENSE
├── requirements.txt    # dependensi Python untuk kode sumber
├── .env.example        # contoh konfigurasi (salin menjadi .env)
├── .gitignore
└── docs/
    ├── setup.md
    ├── configuration.md
    ├── architecture.md
    ├── expressions.md
    ├── troubleshooting.md
    ├── roadmap.md
    └── images/
        └── ui-design.jpeg
```

## Roadmap singkat

- Suara Kivo sendiri (voice cloning, hanya dengan persetujuan pemilik suara)
- Ringkasan informasi baru dan penting dari banyak sumber, per kategori
- Implementasi ke perangkat embedded

Detail: [docs/roadmap.md](docs/roadmap.md).

## Privasi dan keamanan

- Audio yang terdeteksi suara dikirim ke layanan **Google Speech-to-Text**, termasuk saat standby menunggu wake word.
- Teks percakapan dikirim ke **MindRouter** dan penyedia model di belakangnya.
- **Jangan menulis API key di kode**, jangan di-commit ke Git, dan jangan dibagikan lewat screenshot. Simpan di file `.env` (sudah diabaikan oleh `.gitignore`) atau environment variable. Kalau key bocor, hapus dan buat yang baru di dashboard.

## Lisensi

MIT. Lihat [LICENSE](LICENSE).
