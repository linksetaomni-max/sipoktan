# SiPoktan - Aplikasi Manajemen Kelompok Tani & Distribusi Pupuk

## Akun Login Default
- **Username**: `kaisimuhammad`
- **Password**: `hokagepertama`
- **Role**: Admin Utama

Tersedia juga akun Agen Lapangan (`agen1` / `agen123`) untuk simulasi peran agen.

## Penyimpanan Data
- Data anggota dan alokasi pupuk disimpan di browser perangkat. Foto KTP disimpan terpisah menggunakan IndexedDB.
- Cloud Supabase hanya aktif jika tabel `sipoktan_groups`, `sipoktan_members`, dan `sipoktan_logs` sudah tersedia. Jika belum, aplikasi tetap berjalan dalam **Mode Lokal**.
- Saat mengimpor Excel/CSV, format kolom NIK sebagai **Teks** agar 16 digit tidak berubah menjadi notasi ilmiah.
- Akun default dan pembatasan peran saat ini masih bersifat simulasi di browser. Untuk data nyata atau penggunaan bersama, gunakan autentikasi Supabase/backend dan kebijakan RLS yang aman.

## Cara Deploy Online Gratis (Netlify / Vercel / GitHub Pages)
1. Ekstrak file ZIP ini sehingga terlihat file `index.html`.
2. Buka **https://app.netlify.com/drop** di browser.
3. Tarik dan lepaskan (*drag & drop*) folder hasil ekstrak (atau file `index.html`) ke halaman Netlify Drop.
4. Situs langsung online dengan URL HTTPS yang bisa dibuka di HP maupun laptop.

## Install di Android
1. Buka URL aplikasi di Google Chrome.
2. Tekan menu Chrome (⋮), lalu pilih **Install app** atau **Tambahkan ke layar utama**.
3. Konfirmasi instalasi. SiPoktan akan muncul di layar utama dan berjalan dalam jendela aplikasi mandiri.
4. Internet tetap diperlukan untuk pemindaian KTP Gemini dan sinkronisasi Supabase.
