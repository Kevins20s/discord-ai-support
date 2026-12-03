# Asisten AI Discord

Asisten umum Discord dengan Python, Gemini sebagai AI default, DeepSeek sebagai AI utama opsional, dan MongoDB Atlas untuk konteks. Panggil bot dengan kata `sir` di channel yang dikonfigurasi, misalnya `Sir, jelasin cara kerja hujan.`. Kata itu boleh ditulis di mana saja dan huruf besar atau kecil sama saja. Ulangi `sir` untuk setiap pertanyaan lanjutan. Tidak perlu command, mention, atau variabel tambahan. Pesan tanpa kata `sir`, DM, dan pesan bot lain dilewati.

## Deploy di Railway

1. Di [Discord Developer Portal](https://discord.com/developers/applications), aktifkan **Bot → Message Content Intent**. Undang bot dengan scope `bot` dan beri izin **View Channel**, **Send Messages**, dan **Read Message History** di channel yang dipilih.
2. Di service Railway, pilih repo ini sebagai **GitHub Repo** dan branch **main**. Kalau belum muncul, beri aplikasi Railway akses ke repo ini di GitHub.
3. Masukkan `DISCORD_TOKEN`, `DISCORD_CHANNEL_IDS` (ID channel dipisah koma), `GEMINI_API_KEY`, dan `MONGODB_URI` di **Variables**. Biarkan `DEEPSEEK_API_KEY` kosong untuk memakai Gemini saja. Isi variabel itu jika ingin mencoba DeepSeek dulu dengan Gemini sebagai cadangan. Daftar lengkap ada di `.env.example`. Pastikan akun database Atlas memiliki izin baca/tulis dan koneksi Railway diizinkan di Atlas.
4. Deploy dan lihat log sampai muncul `Discord connected`. Gunakan satu replica. Bot berjalan sebagai worker dari Dockerfile dan tidak membutuhkan domain atau port publik.
5. Tes di channel khusus dengan `sir`, `Sir, kasih ide nama channel.`, dan satu pesan tanpa kata `sir`.

Riwayat yang berhasil dijawab disimpan sampai sekitar 7 hari dan dibatasi ke pengguna serta channel yang sama. AI menerima teks pesan terbaru dan maksimal 6 giliran sebelumnya. Jika DeepSeek gagal atau hasilnya tidak bisa dibaca, bot mencoba Gemini. Jika semua provider gagal, bot mencatat kegagalan dan membalas dengan pesan untuk mencoba lagi.

Untuk menjalankan lokal, siapkan variabel yang sama di shell, lalu jalankan `python -m pip install -r requirements.txt` dan `python bot.py`. File `.env.example` adalah daftar variabel dan tidak dibaca otomatis.

## Gaya jawaban dari Discord

Tambahkan `DISCORD_OWNER_ID` di Railway Variables. Isi dengan Discord User ID kamu, yang bisa disalin lewat **User Settings → Advanced → Developer Mode**, lalu klik kanan profilmu → **Copy User ID**. Untuk menetapkan nama pembuat dan owner yang disebut bot, tambahkan juga `DISCORD_OWNER_NAME` dengan nama publikmu. Deploy perubahan variabel sekali.

- `sir ajarin: Pakai bahasa santai, jangan terlalu formal, jawab pendek.` menyimpan arahan baru untuk server tersebut. Arahan baru mengganti arahan sebelumnya.
- `sir reset ajaran` mengembalikan gaya default.

Perintah ini hanya bisa dijalankan oleh akun owner di channel yang dikonfigurasi. Gaya tersimpan di MongoDB dan tetap tersedia setelah restart.

## Menambahkan pengetahuan dari Discord

Owner bisa menggunakan `sir catat jadwal latihan: Latihan dimulai Sabtu pukul 16.00 WIB.`. Gunakan topik yang deskriptif, maksimal 60 karakter, dan isi maksimal 800 karakter. Catat ulang topik yang sama untuk memperbaruinya, atau pakai `sir hapus catatan jadwal latihan` untuk menghapusnya.

Bot menyimpan catatan di MongoDB untuk server tersebut. Saat menjawab, bot mencari maksimal empat catatan yang cocok dari 100 catatan terakhir dan menggunakannya sebagai sumber fakta. Informasi dalam catatan dapat muncul di balasan yang relevan di channel bot. Ini tidak melatih ulang model Gemini. Perintah `sir ajarin:` mengatur gaya bicara saja.
