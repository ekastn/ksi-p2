# Kriptografi Sederhana

Ini adalah aplikasi yang dibuat untuk memenuhi Tugas Individu dari Modul 2 - Praktikum Kriptografi.

Aplikasi ini mengimplementasikan cipher substitusi sederhana untuk melakukan enkripsi (plaintext -> ciphertext) dan dekripsi (ciphertext -> plaintext) secara langsung di browser.

## Fitur

- **Enkripsi Teks:** Mengubah plaintext (teks asli) menjadi ciphertext (teks sandi).
- **Dekripsi Teks:** Mengembalikan ciphertext menjadi plaintext aslinya.
- **Kamus Substitusi Diperluas:** Sesuai tugas, kamus `kunci` telah diperluas untuk mencakup:
    - Huruf kecil (a-z)
    - Huruf besar (A-Z)
    - Angka (0-9)
    - Spasi, baris baru (`\n`), dan simbol umum.
- **Validasi Input:** Memberikan pesan error non-intrusif jika pengguna menekan tombol tanpa input.
