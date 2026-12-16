# Nandur Invoice (PWA)

Aplikasi invoice PWA sederhana untuk iPhone dan browser modern.

## Fitur
- Buat, edit, dan simpan invoice di perangkat (localStorage).
- Hitung subtotal, diskon, DP, dan sisa otomatis.
- Cetak / simpan invoice sebagai PDF melalui menu Print browser.
- Bagikan ringkasan invoice ke WhatsApp.
- Ekspor dan impor cadangan data JSON.
- Service worker untuk cache offline setelah kunjungan pertama.

## Cara memasang di iPhone
1. Upload seluruh isi folder ini ke hosting statis yang menyediakan HTTPS (misalnya Netlify, Vercel, atau GitHub Pages).
2. Buka URL situs tersebut menggunakan Safari di iPhone.
3. Tekan tombol Share di Safari.
4. Pilih **Add to Home Screen / Tambahkan ke Layar Utama**.
5. Tekan Add. Aplikasi akan muncul di layar utama.

## PDF
Buka invoice lalu tekan **Simpan PDF**. Pada dialog cetak iOS, gunakan menu berbagi atau opsi simpan ke Files (langkah dapat berbeda antarversi iOS).

## Catatan penyimpanan
Data disimpan di browser/perangkat yang digunakan, bukan tersinkronisasi ke cloud. Gunakan Pengaturan > Ekspor cadangan data secara berkala. Menghapus data situs dapat menghapus invoice.

## WhatsApp
Jika nomor klien diisi, tombol WhatsApp membuka percakapan dengan ringkasan invoice yang sudah disiapkan. Pengguna tetap menekan kirim sendiri.
