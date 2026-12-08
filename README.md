# Telegram Bot — MYnyak Engsel Sunset

Bot Telegram untuk cli-autobuy. Membungkus semua fungsi CLI ke dalam chat Telegram.

## Setup

1. Dapatkan token bot dari [@BotFather](https://t.me/BotFather)
2. Salin `.env.template` ke `.env` dan isi:

```
BOT_TOKEN=1234567890:YourBotToken
ALLOWED_IDS=123456789
```

> `ALLOWED_IDS` = Telegram user ID yang boleh akses bot (koma pemisah). Kosongkan untuk allow semua (tidak direkomendasikan).

3. Install dependencies:

```bash
bash setup_bot.sh
```

4. Jalankan:

```bash
python bot.py
```

## Perintah

| Command   | Fungsi                          |
|-----------|---------------------------------|
| /start    | Menu utama + status             |
| /login    | Login via OTP                   |
| /otp KODE | Kirim kode OTP                  |
| /status   | Info pulsa, kuota, poin         |
| /autobuy  | Menu Auto Buy                   |
| /buynow   | Beli manual paket terdaftar     |
| /log      | 30 log terakhir                 |
| /help     | Daftar perintah                 |

## Fitur

- **Login OTP**: Request + submit OTP langsung dari chat
- **Auto Buy**: Monitor kuota otomatis, beli saat <= threshold
- **Auto Refresh Token**: Refresh token setiap 55 menit
- **Beli Manual**: Pilih paket dari yang terdaftar, beli seketika
- **Kelola Paket**: Tambah/hapus paket via family code
- **Edit Konfigurasi**: Threshold, interval, jeda, max buy, metode bayar
- **Log**: Lihat 30 baris log terakhir

## Catatan

- Modul asli (`app/`) tetap dipakai apa adanya — logic pembelian tidak diubah
- Bot memakai `python-telegram-bot==20.7` (async, long-polling)
- Untuk produksi, gunakan webhook mode (edit `bot.py` baris `app.run_polling()`)

## Terms of Service

By using this tool, the user agrees to comply with all applicable laws and regulations and to release the developer from any and all claims arising from its use, Thank you to Alyxchat in Telegram as the main owner of Cli and @LightYagamiShop as a developer of the cli auto buy tools.
