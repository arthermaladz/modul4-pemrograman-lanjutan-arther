# Modul 4 - Modul dan Pustaka Python

Project ini berisi contoh dan latihan Python untuk mengenal tipe data, modul, paket, serta cara memakai pustaka bawaan dan paket tambahan.

Materi ditujukan untuk pemula. Cobalah menjalankan satu file pada satu waktu, lalu ubah nilainya untuk melihat perbedaan hasil.

## Persiapan

1. Pastikan Python sudah terpasang. Di Windows, buka PowerShell lalu jalankan:

   ```powershell
   py --version
   ```

   Jika perintah `py` tidak tersedia, coba `python --version`.

2. Buka PowerShell pada folder project ini.
3. Jalankan file yang ingin dipelajari, misalnya:

   ```powershell
   py ImportModul_math.py
   ```

Sebagian file meminta input dari keyboard. Ikuti petunjuk yang tampil di terminal.

## Daftar Materi

### Tipe data

- `ContohTipeData.py` — contoh nilai integer, float, string, dan boolean.

### Modul buatan sendiri

- `matematika.py` — fungsi untuk penjumlahan, pengurangan, perkalian, dan pembagian.
- `main.py` — kalkulator sederhana yang menggunakan fungsi dari `matematika.py`.
- `AliasingModul.py` — contoh memberi nama pendek pada modul dengan `as`.

### Modul dan paket Python

- `ImportModul_BuiltIn.py` — contoh menggunakan modul matematika Python.
- `ImportModul_math.py` — contoh akar kuadrat, pangkat, trigonometri, dan logaritma dari modul `math`.
- `PaketModulBawaan.py` — contoh menggunakan `math` dan `datetime`.
- `LatihanImportMath.py` — latihan akar kuadrat, sinus, dan faktorial.
- `LatihanImportDateTime.py` — latihan membaca tanggal dan menghitung selisih hari.
- `my_package/` — paket buatan sendiri.
  - `modul1.py` berisi fungsi `halo()`.
  - `__init__.py` menandai folder sebagai paket Python.
- `main_package.py` — contoh mengimpor dan menggunakan `my_package`.

### Paket tambahan dan request web

- `InstalPaketPIP.py` — contoh mengirim request HTTP menggunakan paket `requests`.
- `TestRequest.py` — contoh mengambil data dari sebuah website menggunakan `requests`.

Untuk menjalankan kedua contoh tersebut, pasang `requests` terlebih dahulu:

```powershell
py -m pip install requests
```

Kedua contoh memerlukan koneksi internet. `TestRequest.py` menampilkan isi halaman yang diambil, sehingga keluarannya bisa cukup panjang.

### Algoritma akar kuadrat

- `expl.py` — contoh menghitung akar kuadrat dengan metode Newton-Raphson, tanpa memakai modul `math`.

Contoh ini ditujukan untuk angka positif. Penanganan angka nol dan angka negatif belum ditambahkan.

## Urutan Belajar yang Disarankan

1. Jalankan `ContohTipeData.py` dan pahami jenis nilai yang disimpan dalam variabel.
2. Jalankan `ImportModul_math.py` untuk melihat cara memakai modul standar.
3. Baca `matematika.py`, lalu jalankan `main.py` untuk melihat modul buatan sendiri digunakan dalam program.
4. Jalankan `main_package.py` untuk mencoba mengimpor modul dari sebuah paket.
5. Pelajari latihan `datetime` dan `math`.
6. Setelah memahami dasar `import`, pasang `requests` dan coba contoh request web.

## Istilah Penting

- **Modul** adalah file Python yang berisi kode dan dapat diimpor, misalnya `matematika.py`.
- **Paket** adalah folder yang mengelompokkan modul Python, misalnya `my_package/`.
- **Pustaka standar** adalah modul yang disertakan bersama Python, seperti `math` dan `datetime`.
- **Paket pihak ketiga** adalah paket tambahan yang dipasang, biasanya menggunakan `pip`, seperti `requests`.
- `import` digunakan agar kode dari modul atau paket dapat dipakai di file Python lain.

## Catatan

- Beberapa file hanya membuat variabel atau fungsi dan tidak menampilkan apa pun jika dijalankan langsung.
- Untuk mempelajari contoh interaktif, jalankan melalui terminal agar dapat memasukkan jawaban.
- `math.sin()` menggunakan sudut dalam radian. Gunakan `math.radians()` jika nilai sudut yang dimiliki masih dalam derajat.
