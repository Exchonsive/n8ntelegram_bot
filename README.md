# n8n Telegram Bot with Gemini AI

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![n8n](https://img.shields.io/badge/n8n-Workflow-blue)](https://n8n.io/)
[![Telegram](https://img.shields.io/badge/Telegram-Bot-0088cc)](https://telegram.org/)

Bot Telegram yang menggunakan n8n sebagai workflow automation dan Google Gemini sebagai AI assistant

## 🚀 Fitur

- **Integrasi Telegram**: Menerima pesan dari pengguna Telegram
- **AI Assistant**: Menggunakan Google Gemini untuk memberikan jawaban cerdas
- **Bahasa Indonesia**: Respons dalam bahasa Indonesia secara default
- **Mudah Dikonfigurasi**: Workflow n8n yang siap pakai

## 📋 Prasyarat

Sebelum menggunakan bot ini, pastikan Anda memiliki:

- Akun n8n (self-hosted atau cloud)
- Bot Telegram (dapatkan dari [@BotFather](https://t.me/botfather))
- API Key Google Gemini (dari [Google AI Studio](https://makersuite.google.com/app/apikey))

## 🛠️ Instalasi

1. **Clone repositori ini:**
   ```bash
   git clone https://github.com/Exchonsive/n8ntelegram_bot.git
   cd n8ntelegram_bot
   ```

2. **Impor workflow ke n8n:**
   - Buka n8n dashboard
   - Klik "Import" atau "Import from File"
   - Pilih file `Telegram Bot with Gemini.json`

3. **Konfigurasi credentials:**
   - **Telegram Bot**: Masukkan token bot Telegram Anda
   - **Gemini API**: Masukkan API key Google Gemini Anda

## ⚙️ Konfigurasi

### Telegram Bot Setup
1. Buka [@BotFather](https://t.me/botfather) di Telegram
2. Kirim `/newbot` dan ikuti instruksi
3. Salin token yang diberikan

### Gemini API Setup
1. Kunjungi [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Buat API key baru
3. Salin API key tersebut

### n8n Credentials
Di n8n, buat credentials baru untuk:
- **Telegram API**: Masukkan bot token
- **Google Palm API**: Masukkan Gemini API key

## 📖 Penggunaan

1. Setelah workflow aktif di n8n, bot akan merespons pesan yang dikirim ke bot Telegram
2. Kirim pesan apa saja ke bot, dan AI akan memberikan jawaban yang membantu
3. Bot menggunakan bahasa Indonesia secara default

## 🔧 Kustomisasi

Anda dapat memodifikasi workflow untuk:
- Mengubah prompt AI di node "AI Agent"
- Menambahkan fitur tambahan seperti gambar atau file
- Mengintegrasikan dengan layanan lain di n8n

## 🤝 Kontribusi

Kontribusi sangat diterima! Silakan:
1. Fork repositori
2. Buat branch fitur baru (`git checkout -b feature/AmazingFeature`)
3. Commit perubahan (`git commit -m 'Add some AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buat Pull Request

## 📄 Lisensi

Proyek ini menggunakan lisensi MIT. Lihat file `LICENSE` untuk detail lebih lanjut.
