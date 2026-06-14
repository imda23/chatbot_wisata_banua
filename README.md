# 🌴 Wisata Banua — Chatbot Panduan Wisata Kalsel

Wisata Banua adalah aplikasi chatbot berbasis AI yang dirancang untuk menjadi pemandu wisata virtual personal (_local buddy_) bernama **Kak Banua**. Aplikasi ini membantu wisatawan mengeksplorasi keindahan alam, budaya, religi, dan kuliner khas di Kalimantan Selatan.

## 🚀 Fitur Utama

- **Interaksi Natural & Lokalisasi:** AI memiliki persona ramah dengan selipan dialek bahasa Banjar ringan (_pian, ulun, amun_).
- **Multi-Chat & Riwayat Otomatis:** Mendukung pembuatan sesi diskusi baru dan penamaan judul riwayat chat otomatis berdasarkan pesan pertama pengguna.
- **Rekomendasi Berbasis Preferensi:** Menyesuaikan respons berdasarkan minat wisata yang dipilih pengguna di sidebar.
- **Itinerary Generator:** Menyusun rencana perjalanan harian (pagi, siang, malam) secara otomatis sesuai jumlah hari yang diinginkan.
- **Analisis Gambar (Multimodal):** Pengguna dapat mengunggah foto tempat wisata atau makanan khas Kalsel untuk diidentifikasi dan dijelaskan oleh Kak Banua.

## 🛠️ Teknologi yang Digunakan

- **Python 3.12+**
- **Streamlit** (Framework User Interface)
- **Google GenAI SDK** (Model: `gemini-2.5-flash-lite`)
- **Pillow (PIL)** (Pemrosesan Gambar)

## 💻 Cara Menjalankan Aplikasi

### 1. Kloning Repositori

```bash
git clone <https://github.com/imda23/chatbot_wisata_banua>
cd <chatbot_wisata_banua>
```
