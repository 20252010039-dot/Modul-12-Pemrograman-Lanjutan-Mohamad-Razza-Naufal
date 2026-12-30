# Modul 12 — Pewarisan pada Python

Folder ini berisi contoh dan latihan tentang **pewarisan (inheritance)** dalam pemrograman berorientasi objek Python. Pewarisan memungkinkan sebuah kelas menggunakan metode dari kelas lain, sehingga kemampuan yang sudah dibuat dapat digunakan kembali.

## Materi yang dipelajari

- **Pewarisan bertingkat (multilevel inheritance):** kelas mewarisi kelas lain secara berantai, misalnya `A` → `B` → `C`.
- **Pewarisan ganda (multiple inheritance):** satu kelas mewarisi lebih dari satu kelas.
- **Method Resolution Order (MRO):** urutan yang digunakan Python untuk mencari metode, terutama jika beberapa kelas induk mempunyai metode dengan nama yang sama.
- **Contoh penerapan:** menggabungkan kemampuan beberapa kelas, seperti pencatatan pesan dan autentikasi atau kemampuan perangkat.

## Isi folder

| File | Isi |
| --- | --- |
| `KonsepMultipleInheritance.py` | Contoh kelas yang mewarisi dua kelas sekaligus. |
| `Latihan.py` | Contoh pewarisan gabungan pada kelas `Animal`, `Bird`, `Fish`, dan `Penguin`. |
| `MethodResolutionOrder.py` | Contoh urutan pencarian metode dengan MRO. |
| `MultiLevelInheritancePadaPython.py` | Contoh pewarisan bertingkat dari kelas `A` sampai `C`. |
| `StudiKasus.py` | Contoh kelas aplikasi yang menggabungkan pencatatan pesan dan autentikasi. |
| `Tugas.py` | Contoh pewarisan pada kelas perangkat, telepon, komputer, dan smartphone. |

## Persiapan

1. Pasang Python 3 jika belum terpasang.
2. Buka terminal atau PowerShell di folder project ini.
3. Pastikan Python dapat dijalankan dengan perintah:

   ```powershell
   python --version
   ```

Project ini hanya menggunakan fitur bawaan Python, jadi tidak memerlukan instalasi paket tambahan.

## Menjalankan contoh

Jalankan salah satu file dari PowerShell. Contohnya:

```powershell
python .\KonsepMultipleInheritance.py
```

Untuk mencoba file lain, ganti nama file pada perintah tersebut, misalnya:

```powershell
python .\MethodResolutionOrder.py
```

Lihat teks yang muncul di terminal untuk mengamati metode mana yang dijalankan. Pada contoh MRO, hasil `D.mro()` menunjukkan urutan kelas yang diperiksa Python.

## Istilah penting

- **Kelas (class):** cetak biru untuk membuat objek.
- **Objek (object):** hasil yang dibuat dari sebuah kelas.
- **Kelas induk (parent):** kelas yang memberikan metode atau kemampuan.
- **Kelas anak (child):** kelas yang menerima warisan dari kelas induk.
- **Metode (method):** fungsi yang ditulis di dalam kelas.
- **`pass`:** penanda bahwa isi kelas sengaja dikosongkan.
- **`self`:** rujukan ke objek yang sedang menjalankan metode.

> Catatan: kredensial pada contoh autentikasi hanya untuk demonstrasi materi. Jangan gunakan kata sandi contoh tersebut untuk akun sungguhan.
