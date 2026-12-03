# Discord AI Support

Bot support Discord dengan Python, Gemini sebagai AI default, DeepSeek sebagai AI utama opsional, dan MongoDB Atlas untuk konteks. Panggil bot dengan kata `sir` di channel yang dikonfigurasi, misalnya `Sir, gimana cara order?`. Kata itu boleh ditulis di mana saja dan huruf besar atau kecil sama saja. Ulangi `sir` untuk setiap pertanyaan lanjutan. Tidak perlu command, mention, atau variabel tambahan. Pesan tanpa kata `sir`, DM, dan pesan bot lain dilewati.

## Deploy di Railway

1. Di [Discord Developer Portal](https://discord.com/developers/applications), aktifkan **Bot → Message Content Intent**. Undang bot dengan scope `bot` dan beri izin **View Channel**, **Send Messages**, dan **Read Message History** di channel support.
2. Di service Railway, pilih repo ini sebagai **GitHub Repo** dan branch **main**. Kalau belum muncul, beri aplikasi Railway akses ke repo ini di GitHub.
3. Masukkan `DISCORD_TOKEN`, `DISCORD_CHANNEL_IDS` (ID channel dipisah koma), `GEMINI_API_KEY`, dan `MONGODB_URI` di **Variables**. Biarkan `DEEPSEEK_API_KEY` kosong untuk memakai Gemini saja. Isi variabel itu jika ingin mencoba DeepSeek dulu dengan Gemini sebagai cadangan. Daftar lengkap ada di `.env.example`. Tambahkan informasi toko yang boleh dipakai menjawab di `SUPPORT_KNOWLEDGE`, misalnya jam admin dan ketentuan layanan. Pastikan akun database Atlas memiliki izin baca/tulis dan koneksi Railway diizinkan di Atlas.
4. Deploy dan lihat log sampai muncul `Discord connected`. Gunakan satu replica. Bot berjalan sebagai worker dari Dockerfile dan tidak membutuhkan domain atau port publik.
5. Tes di channel khusus dengan `sir`, `Sir, cara order gimana?`, dan satu pesan tanpa kata `sir`.

Riwayat yang berhasil dijawab disimpan sampai sekitar 7 hari dan dibatasi ke pengguna serta channel yang sama. AI menerima teks pesan terbaru dan maksimal 6 giliran sebelumnya. Jika DeepSeek gagal atau hasilnya tidak bisa dibaca, bot mencoba Gemini. Jika semua provider gagal, bot mencatat kegagalan dan membalas dengan pesan untuk mencoba lagi.

Untuk menjalankan lokal, siapkan variabel yang sama di shell, lalu jalankan `python -m pip install -r requirements.txt` dan `python bot.py`. File `.env.example` adalah daftar variabel dan tidak dibaca otomatis.
