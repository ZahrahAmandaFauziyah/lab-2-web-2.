<img width="1903" height="465" alt="Cuplikan layar 2026-04-06 133310" src="https://github.com/user-attachments/assets/479b6d9c-11ea-4a40-999e-762eb81f2d46" />

<img width="1905" height="674" alt="Cuplikan layar 2026-04-06 133643" src="https://github.com/user-attachments/assets/87989ebd-fa96-4a00-b756-3bd3979b41d9" />

<img width="1895" height="467" alt="Cuplikan layar 2026-04-06 134018" src="https://github.com/user-attachments/assets/df97de93-edbf-4e09-8fc1-77e18471af25" />

.env (Konfigurasi): Berfungsi untuk menghubungkan aplikasi dengan database MySQL (seperti nama database, username, dan password) agar data bisa ditarik dan disimpan.
ArtikelModel.php (Model): Bertugas mengatur interaksi dengan tabel artikel di database, termasuk menentukan kolom mana saja yang boleh diisi.
Artikel.php (Controller): Menjadi otak yang mengatur alur aplikasi, seperti mengambil data dari Model dan menampilkannya ke halaman yang sesuai (User atau Admin).
index.php (View User): Digunakan untuk menampilkan daftar artikel kepada pengunjung. Jika data kosong, akan muncul tulisan "Belum ada data".
admin_index.php (View Admin): Menampilkan tabel daftar artikel khusus untuk admin yang dilengkapi dengan tombol Ubah dan Hapus untuk mengelola data.
form_add.php & form_edit.php (View Form): Menyediakan formulir input bagi admin untuk menambah artikel baru atau memperbaiki isi artikel yang sudah ada.
