# Modul 11: Destructor dalam Python

Project ini berisi contoh dan latihan sederhana tentang **destructor** di Python. Destructor adalah method khusus bernama `__del__` yang dapat dijalankan ketika sebuah objek akan dihapus.

## Isi Project

| File | Materi |
|---|---|
| `KonsepDestruktor.py` | Membuat objek dan menghapusnya secara langsung |
| `DestruktorSkalaLingkup.py` | Melihat destructor saat objek lokal tidak lagi digunakan |
| `DestruktorSkalaLingkup2.py` | Mengembalikan objek dari fungsi agar tetap dapat digunakan |
| `LatihanDestruktor.py` | Simulasi membuka dan menutup koneksi database |
| `StudiKasus.py` | Menulis file dan menutupnya saat objek dihapus |
| `TugasDestruktor.py` | Latihan pengelolaan file dengan destructor |
| `contoh.txt` | File yang digunakan oleh `StudiKasus.py` |
| `output.txt` | File yang digunakan oleh `TugasDestruktor.py` |

## Yang Dibutuhkan

- Python 3
- Tidak perlu memasang library tambahan

Periksa apakah Python sudah terpasang dengan membuka Terminal atau Command Prompt dan menjalankan:

```bash
python --version
```

Jika perintah `python` tidak tersedia di Windows, coba:

```powershell
py --version
```

## Cara Menjalankan

1. Buka Terminal atau Command Prompt.
2. Pindah ke folder project ini.
3. Jalankan file yang ingin dipelajari, misalnya:

   ```bash
   python KonsepDestruktor.py
   ```

   Di Windows, Anda juga dapat menjalankan:

   ```powershell
   py KonsepDestruktor.py
   ```

Ganti `KonsepDestruktor.py` dengan nama file lain untuk mencoba contoh yang berbeda. Setiap file dapat dijalankan sendiri-sendiri.

## Catatan Penting

Waktu pemanggilan `__del__` tidak selalu dapat dipastikan, jadi jangan mengandalkannya untuk pekerjaan yang harus selesai tepat waktu. Untuk menutup file secara andal pada program nyata, lebih baik gunakan `with open(...)` seperti:

```python
with open("contoh.txt", "w", encoding="utf-8") as file:
    file.write("Halo!")
```

Menjalankan `StudiKasus.py` atau `TugasDestruktor.py` akan menulis ulang isi file teks yang digunakan oleh contoh tersebut.
