MY PIXEL WORLD — SUPABASE EDITION

1. Buka index.html melalui GitHub Pages atau web server (lebih baik HTTPS).
2. Klik OWNER LOGIN, masukkan email dan password akun Supabase yang kamu buat.
3. Login pertama kali akan mengunggah file lokal yang ada di browser ini dan menyimpan state ke Supabase.
4. Pengunjung dapat melihat data dan foto publik tanpa login. Hanya akun pemilik yang diizinkan mengubah data oleh RLS yang sudah disiapkan.
5. Untuk mengedit dari perangkat lain, login dengan akun pemilik yang sama.

Konfigurasi Supabase memakai project URL, publishable key, dan bucket File foto yang sudah kamu berikan. Jangan pernah memasukkan service_role key ke file frontend.

Catatan: audio browser mungkin memerlukan klik PLAY setelah halaman dibuka. Untuk memindahkan data lokal dari browser lama, login di browser lama terlebih dahulu agar file diunggah.
