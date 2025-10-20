Baik 👍 — berikut **penjelasan lengkap dan cara penggunaan skrip Python di atas** langkah demi langkah.

---

## 🎯 **FUNGSI UTAMA SKRIP**

Skrip ini berfungsi untuk:

> 🔹 Memotong **semua video dalam 1 folder** menjadi beberapa bagian otomatis (part 1, part 2, dst).
> 🔹 Setiap potongan bisa diberi **teks “Part 1”, “Part 2”, dll** langsung di dalam video.
> 🔹 Posisi teks, warna, ukuran, dan jarak dari tepi bisa diatur.
> 🔹 Proses cepat menggunakan **FFmpeg**, bukan pemrosesan berat lewat MoviePy.

---

## 🧩 **STRUKTUR FUNGSI**

```python
def potong_video_dengan_teks(folder_path, durasi, satuan="menit",
                             tampil_teks=True, posisi="top-right",
                             font_size=24, warna="white", outline="black",
                             margin_cm=1.0)
```

### Parameter dan artinya:

| Parameter     | Jenis                                                                      | Keterangan                                                  |
| ------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------- |
| `folder_path` | `str`                                                                      | Folder tempat semua video disimpan                          |
| `durasi`      | `int`                                                                      | Lama tiap potongan (dalam detik atau menit)                 |
| `satuan`      | `"menit"` atau `"detik"`                                                   | Menentukan satuan waktu                                     |
| `tampil_teks` | `bool`                                                                     | Jika `True`, video akan diberi teks “Part 1”, “Part 2”, dst |
| `posisi`      | `"top-left"`, `"top-right"`, `"bottom-left"`, `"bottom-right"`, `"center"` | Posisi teks di dalam video                                  |
| `font_size`   | `int`                                                                      | Ukuran huruf teks “Part”                                    |
| `warna`       | `str`                                                                      | Warna teks, contoh `"red"`, `"white"`, `"yellow"`           |
| `outline`     | `str`                                                                      | Warna garis luar teks agar lebih jelas                      |
| `margin_cm`   | `float`                                                                    | Jarak dari tepi video dalam cm (1 cm ≈ 38 piksel)           |

---

## ⚙️ **CARA KERJA SKRIP SECARA SINGKAT**

1. **Cek semua file video** dalam folder yang kamu tentukan (`folder_path`).
2. **Hitung total durasi** video dan bagi menjadi potongan-potongan sepanjang `durasi_potongan`.
3. **Gunakan FFmpeg** untuk memotong cepat video dari detik ke detik (`-ss` dan `-to`) tanpa rendering ulang penuh.
4. Jika `tampil_teks=True`, tambahkan filter `drawtext` untuk menulis teks “Part n” di posisi dan warna yang kamu tentukan.
5. Simpan hasil potongan ke folder baru bernama:

   ```
   nama_video_parts/
   ```

   misalnya:

   ```
   dracin_episode1_parts/
   dracin_episode2_parts/
   ```

---

## 💻 **CARA PENGGUNAAN**

### 1️⃣ Pastikan sudah install:

* **Python 3.8+**
* **FFmpeg** (harus bisa dijalankan lewat Command Prompt)
* **MoviePy**

Jalankan ini di terminal (Windows PowerShell / CMD):

```bash
pip install moviepy
```

Dan pastikan `ffmpeg` sudah dikenali:

```bash
ffmpeg -version
```

Jika tidak dikenali, tambahkan lokasi FFmpeg ke `PATH` atau taruh di folder yang sama dengan skrip.

---

### 2️⃣ Siapkan folder video

Misalnya kamu punya folder:

```
dracin4/
├── episode1.mp4
├── episode2.mp4
```

---

### 3️⃣ Jalankan skrip Python

Misalnya file kamu bernama `potong_video.py`, maka jalankan:

```bash
python potong_video.py
```

---

### 4️⃣ Hasil output

Setiap video akan dipotong otomatis dan hasilnya disimpan di folder baru, contoh:

```
dracin4/
├── episode1.mp4
├── episode1_parts/
│   ├── episode1_part_1.mp4
│   ├── episode1_part_2.mp4
│   └── episode1_part_3.mp4
├── episode2.mp4
├── episode2_parts/
│   ├── episode2_part_1.mp4
│   ├── episode2_part_2.mp4
│   └── episode2_part_3.mp4
```

Setiap potongan akan tampil seperti ini (misal posisi kiri atas):

```
Part 1
```

---

## 🧠 **CONTOH UBAH PENGATURAN**

| Tujuan                              | Contoh Pengaturan             |
| ----------------------------------- | ----------------------------- |
| Potong per **5 menit**              | `durasi=5`, `satuan="menit"`  |
| Potong per **30 detik**             | `durasi=30`, `satuan="detik"` |
| Teks di bawah kanan                 | `posisi="bottom-right"`       |
| Teks besar merah                    | `font_size=80`, `warna="red"` |
| Tanpa teks                          | `tampil_teks=False`           |
| Margin lebih besar (2 cm dari tepi) | `margin_cm=2.0`               |

---

## 🧾 **KELEBIHAN SKRIP INI**

✅ Proses **super cepat** karena pakai FFmpeg (tanpa render ulang).
✅ Otomatis menambah teks per potongan.
✅ Bisa potong **banyak video sekaligus**.
✅ Pengaturan posisi teks fleksibel dan akurat (pakai margin cm → piksel).
✅ Aman — hasil potongan tidak mengubah video asli.

---

Kalau kamu mau, saya bisa bantu buatkan **versi GUI-nya (dengan tombol & progress bar)** biar bisa dipakai tanpa terminal, tinggal pilih folder dan klik “Mulai Potong”.
Apakah kamu mau saya buatkan versi GUI-nya juga?
