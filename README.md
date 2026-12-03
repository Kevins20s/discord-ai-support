# Discord AI Support

Bot support Discord dengan Python, Gemini sebagai AI default, DeepSeek sebagai AI utama opsional, dan MongoDB Atlas untuk konteks. Bot hanya memantau channel yang dikonfigurasi dan bisa membalas pertanyaan tanpa command atau mention. Bot mengabaikan pesan bot lain, DM, dan obrolan yang menurut AI tidak perlu ditanggapi.

## Deploy di Railway

1. Di [Discord Developer Portal](https://discord.com/developers/applications), aktifkan **Bot → Message Content Intent**. Undang bot dengan scope `bot` dan beri izin **View Channel**, **Send Messages**, dan **Read Message History** di channel support.
2. Di service Railway, pilih repo ini sebagai **GitHub Repo** dan branch **main**. Kalau belum muncul, beri aplikasi Railway akses ke repo ini di GitHub.
3. Masukkan `DISCORD_TOKEN`, `DISCORD_CHANNEL_IDS` (ID channel dipisah koma), `DEEPSEEK_API_KEY`, `GEMINI_API_KEY`, dan `MONGODB_URI` di **Variables**. Biarkan `DEEPSEEK_API_KEY` kosong untuk memakai Gemini saja. Isi variabel itu jika ingin mencoba DeepSeek dulu dengan Gemini sebagai cadangan. Daftar lengkap ada di `.env.example`. Tambahkan informasi toko yang boleh dipakai menjawab di `SUPPORT_KNOWLEDGE`, misalnya jam admin dan ketentuan layanan. Pastikan akun database Atlas memiliki izin baca/tulis dan koneksi Railway diizinkan di Atlas.
4. Deploy dan lihat log sampai muncul `Discord connected`. Gunakan satu replica. Bot berjalan sebagai worker dari Dockerfile dan tidak membutuhkan domain atau port publik.
5. Tes di channel khusus dengan satu pertanyaan support, obrolan biasa, dan pertanyaan lanjutan.

Riwayat yang berhasil dijawab disimpan sampai sekitar 7 hari dan dibatasi ke pengguna serta channel yang sama. AI menerima teks pesan terbaru dan maksimal 6 giliran sebelumnya. Jika DeepSeek gagal atau hasilnya tidak bisa dibaca, bot mencoba Gemini. Jika semua provider yang dikonfigurasi gagal, bot mencatat kegagalan di log.

Untuk menjalankan lokal, siapkan variabel yang sama di shell, lalu jalankan `python -m pip install -r requirements.txt` dan `python bot.py`. File `.env.example` adalah daftar variabel dan tidak dibaca otomatis.
