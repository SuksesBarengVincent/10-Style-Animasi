# Satu prompt, sepuluh gaya Indonesia

Satu prompt untuk Claude yang menghasilkan animasi loop 6 detik (1080×1920) dalam satu file HTML. Cukup ganti satu kata, yaitu gayanya, dan tampilannya berubah total.

![10 gaya dari satu prompt](media/preview.gif)

Semua animasi di atas dibuat dari prompt yang sama. Tidak ada yang digambar manual, dan tidak ada yang diedit.

## Promptnya

Ganti `[GAYA]` dengan salah satu gaya di bawah, atau gaya apa pun yang kamu mau.

```text
Buat satu file HTML mandiri dengan kanvas 1080x1920 (diskalakan pas ke jendela, hitam di sekelilingnya) yang memutar animasi loop mulus 6 detik. Pakai kanvas 2D saja: tanpa gambar, tanpa library, tanpa file dari luar.

Karakter: seekor kancil kecil yang bulat, matanya besar dan gelap, telinganya runcing, kakinya kurus. Di lehernya terikat benang, dan di ujung benang itu ada layangan yang terbang tinggi.

Adegan: senja. Kancil berjalan di pematang sawah terasering, sementara sawah bergeser di belakangnya. Ada gunung di kejauhan. Layangan bergoyang tertiup angin dan ekornya melambai. Beberapa burung terbang di langit.

Gaya: [GAYA]. Totalitas: bentuk, warna, garis, tekstur, cahaya, sampai cara benda bergerak harus terasa seperti gaya ini.

Kode: taruh semua gambar di satu fungsi draw(t), t = waktu dalam detik, dan hitung semuanya dari t supaya loop 6 detik mulus. Ekspos sebagai window.draw dan jalankan dengan requestAnimationFrame. Tanpa teks di layar. Balas hanya dengan HTML.
```

## 10 gaya di contoh

Setiap file di folder [`styles/`](styles) adalah hasil asli dari prompt di atas. Download, lalu buka di browser.

| # | Gaya | File |
|---|---|---|
| 01 | Batik | [`01_batik.html`](styles/01_batik.html) |
| 02 | Wayang Kulit | [`02_wayang.html`](styles/02_wayang.html) |
| 03 | Lukisan Kaca | [`03_kaca.html`](styles/03_kaca.html) |
| 04 | Ukiran Kayu | [`04_ukiran.html`](styles/04_ukiran.html) |
| 05 | Relief Candi | [`05_relief.html`](styles/05_relief.html) |
| 06 | Kamasan Bali | [`06_kamasan.html`](styles/06_kamasan.html) |
| 07 | Tenun Ikat | [`07_ikat.html`](styles/07_ikat.html) |
| 08 | Lukisan Becak | [`08_becak.html`](styles/08_becak.html) |
| 09 | Neon Jakarta | [`09_neon.html`](styles/09_neon.html) |
| 10 | Mooi Indie | [`10_mooi.html`](styles/10_mooi.html) |

Video gabungan kesepuluh gaya: [`media/1_prompt_10_gaya.mp4`](media/1_prompt_10_gaya.mp4)

## Cara pakai

1. Buka [claude.ai](https://claude.ai), lalu mulai chat baru. Akun gratis bisa dipakai.
2. Salin prompt di atas, ganti `[GAYA]`, lalu kirim.
3. Hasilnya muncul sebagai artifact yang bisa langsung diputar. Kalau tidak muncul, simpan kodenya sebagai `kancil.html` lalu buka di browser.
4. Mau jadi video? Rekam layar sekitar 6 detik. Bagian mana pun bisa, karena animasinya loop.
5. Layar hitam? Balas "perbaiki error-nya" di chat yang sama.

## Tips

- Ganti baris **Karakter** dan **Adegan** sesukamu, misalnya kucing jualan bakso atau komodo naik ojek. Baris pertama dan terakhir jangan diubah, karena dua baris itu yang bikin loop-nya mulus.
- Hasil tiap generate bisa beda. Kalau gayanya kurang terasa, balas: *"Gayanya kurang terasa, tebalkan ciri khas [GAYA] di garis dan teksturnya."*
- Promptnya teks biasa, jadi bisa dicoba di AI lain yang bisa menulis kode. Contoh di sini semuanya dibuat dengan Claude.

## Halaman interaktif

Folder [`docs/`](docs) berisi halaman galeri: pilih gaya, lalu salin prompt dengan satu klik. Untuk menayangkannya, buka **Settings → Pages**, pilih branch `main` dan folder `/docs`.

---

Dibuat oleh **Sukses Bareng Vincent**. Prompt dan contoh boleh dipakai bebas, termasuk di videomu sendiri. Menyebut sumbernya sangat dihargai, tapi tidak wajib.
