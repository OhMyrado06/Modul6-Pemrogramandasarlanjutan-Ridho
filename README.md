# Modul 6 - Pemrograman Dasar Lanjutan

Kumpulan program latihan Python untuk mempelajari fungsi, pemrograman prosedural, dan pemrograman berorientasi objek (OOP). Contohnya menggunakan perhitungan luas segitiga dan pengelolaan gaji karyawan.

## Isi Project

| File | Materi |
|---|---|
| `Prosedural.py` | Fungsi yang meminta alas dan tinggi, menghitung luas segitiga, lalu mencetak hasilnya. Fungsi dipanggil dua kali. |
| `Fungsional.py` | Memisahkan fungsi untuk menerima input dari fungsi untuk menghitung luas. Hasil fungsi dikembalikan dengan `return`. |
| `OOP.py` | Kelas `Segitiga`, objek, atribut, constructor `__init__`, dan method untuk menghitung luas. |
| `ProgramManajemenKaryawan.py` | Kelas `Karyawan`, atribut kelas dan instance, input, kondisi, f-string, serta perhitungan bonus berdasarkan performa. |

## Konsep yang Dipelajari

- **Fungsi**: blok kode bernama yang dapat dipanggil untuk menjalankan pekerjaan tertentu.
- **Parameter dan argumen**: parameter menerima data pada definisi fungsi; argumen adalah nilai yang diberikan saat fungsi dipanggil.
- **`return` dan `print`**: `return` mengirimkan nilai kembali agar dapat digunakan program, sedangkan `print` menampilkan teks atau nilai ke layar.
- **Input dan konversi tipe**: `input()` membaca teks. `float()` dan `int()` mengubah teks menjadi angka agar dapat dihitung.
- **Kondisi**: `if` dan `else` memilih tindakan berdasarkan nilai benar atau salah.
- **OOP**: kelas menjadi cetak biru untuk membuat objek. Objek menyimpan data melalui atribut dan menyediakan perilaku melalui method.
- **Atribut kelas dan instance**: atribut kelas digunakan bersama dari kelas; atribut instance menyimpan data masing-masing objek.
- **F-string dan `.lower()`**: f-string menyisipkan nilai ke teks, sedangkan `.lower()` mengubah teks menjadi huruf kecil.

## Persiapan

Pastikan Python 3 sudah terpasang. Program-program ini hanya menggunakan fitur bawaan Python dan tidak memerlukan instalasi paket tambahan.

Periksa instalasi Python melalui terminal:

```powershell
python --version
```

## Cara Menjalankan

Buka terminal di folder project, lalu jalankan **satu file** sesuai materi yang ingin dipelajari:

```powershell
python .\Prosedural.py
python .\Fungsional.py
python .\OOP.py
python .\ProgramManajemenKaryawan.py
```

Program `Prosedural.py`, `Fungsional.py`, dan `ProgramManajemenKaryawan.py` meminta input saat dijalankan. Masukkan nilai numerik untuk alas, tinggi, dan gaji. Pada pertanyaan performa karyawan, masukkan `yes` agar bonus diberikan; jawaban lainnya dianggap tidak memenuhi syarat bonus.

`OOP.py` tidak meminta input. Program langsung membuat dua objek segitiga dan menampilkan luas masing-masing.

## Urutan Belajar

1. Jalankan `Prosedural.py` dan amati hubungan input, perhitungan, serta hasil yang dicetak.
2. Baca `Fungsional.py`; perhatikan bagaimana hasil `return` ditampung dan diberikan ke fungsi lain.
3. Pelajari `OOP.py` untuk melihat bagaimana kelas `Segitiga` digunakan untuk membuat objek dengan data berbeda.
4. Pelajari `ProgramManajemenKaryawan.py` untuk melihat atribut, method, kondisi bonus, dan input dari pengguna.

> Catatan: masukan alas dan tinggi harus dapat dikonversi menjadi angka desimal, sedangkan gaji harus dapat dikonversi menjadi bilangan bulat. Masukan yang bukan angka akan menyebabkan program menampilkan error.
