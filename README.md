# Sistem Pakar Diagnosis Laptop Mati (Versi Terminal)

Program ini adalah sistem pakar versi **terminal (konsol)** pada **Buku Ajar Sistem Pakar** karya Emil Hardiansyah, S.Kom., M.Kom., Bab VII (Listing 7.1–7.7).

Program menanyakan lima gejala laptop yang tidak mau menyala. Pengguna menjawab dengan angka 0–5 sesuai tingkat keyakinannya. Program lalu menampilkan:

- **hasil diagnosis**: kemungkinan kerusakan, diurutkan dari *certainty factor* (CF) terbesar;
- **penjelasan (HOW)**: aturan mana saja yang dijalankan dan bagaimana nilai CF-nya terbentuk.

Program hanya memakai pustaka bawaan Python, jadi tidak perlu memasang paket apa pun.

> Hasil diagnosis adalah perkiraan untuk pembelajaran, bukan pengganti pemeriksaan teknisi.

## Isi folder

| File | Isi | Di buku |
|---|---|---|
| `knowledge_base.py` | *Knowledge base*: aturan R1–R5 beserta CF, dan label gejala/kerusakan | Listing 7.1 |
| `engine.py` | *Inference engine*: `combine()`, `premise_cf()`, `forward_chaining()`, `backward_chaining()` | Listing 7.2–7.5 |
| `main.py` | Antarmuka terminal: bertanya, lalu menampilkan hasil dan penjelasan | Listing 7.6 |
| `test_engine.py` | Pengujian unit | Listing 7.7 |

Keempat file harus berada di **folder yang sama**.

## Persiapan

1. Pasang **Python 3.8 atau lebih baru** dari <https://www.python.org/downloads/>.
   - **Windows:** saat instalasi, centang **Add Python to PATH**.
   - **macOS/Linux:** Python 3 biasanya sudah tersedia.
2. Periksa instalasi dengan membuka terminal dan mengetik:
   ```
   python --version
   ```
   Di macOS/Linux, gunakan `python3 --version`. Jika muncul `Python 3.x.x`, Python siap dipakai.

## Membuka terminal di folder ini

- **Windows:** buka folder program ini di File Explorer, klik kolom alamat, ketik `cmd`, lalu tekan Enter.
- **macOS:** klik kanan folder program ini di Finder, lalu pilih **Services › New Terminal at Folder**. Cara lain: buka Terminal, lalu ketik `cd ` (dengan spasi) dan seret folder ke jendela Terminal.
- **Linux:** klik kanan di dalam folder, lalu pilih **Open in Terminal**.

## Menjalankan program

```
python main.py
```

Di macOS/Linux, gunakan `python3 main.py`.

Jawab setiap pertanyaan dengan satu angka, lalu tekan Enter:

| Angka | Arti | Nilai CF |
|:---:|---|:---:|
| 0 | Tidak tahu | 0,0 |
| 1 | Sedikit yakin | 0,2 |
| 2 | Mungkin | 0,4 |
| 3 | Cukup yakin | 0,6 |
| 4 | Yakin | 0,8 |
| 5 | Sangat yakin | 1,0 |

### Contoh (studi kasus Bab IV)

Jawaban: `3`, `5`, `4`, `1`, `2`. Keluarannya:

```
Hasil diagnosis:
  kerusakan motherboard  CF = 0.56
  adaptor rusak          CF = 0.40
  baterai rusak          CF = 0.32

Penjelasan (HOW):
  R1: premis 0.60 -> H1 +0.48 (total +0.48)
  R2: premis 0.80 -> H3 +0.56 (total +0.56)
  R3: premis 0.40 -> H2 +0.32 (total +0.32)
  R4: premis 1.00 -> H1 +0.40 (total +0.69)
  R5: premis 0.80 -> H1 -0.48 (total +0.40)
```

Hasil ini sama dengan perhitungan manual pada Tabel 4.7 di buku.

## Menjalankan pengujian

```
python -m unittest -v test_engine
```

Jika semua benar, keluarannya diakhiri dengan:

```
Ran 4 tests in 0.00Xs

OK
```

## Menjalankan tanpa terminal

- **IDLE** (bawaan Python): buka `main.py`, lalu tekan **F5**.
- **Visual Studio Code**: buka folder program ini, buka `main.py`, lalu klik tombol **Run** (▶) di pojok kanan atas.

## Masalah yang sering muncul

| Pesan | Penyebab | Solusi |
|---|---|---|
| `'python' is not recognized ...` | Python belum masuk PATH (Windows) | Ketik `py main.py`, atau pasang ulang Python dengan mencentang **Add Python to PATH** |
| `command not found: python` | Di macOS/Linux, perintahnya `python3` | Gunakan `python3 main.py` |
| `ModuleNotFoundError: No module named 'engine'` | Terminal tidak dibuka di folder ini, atau file tidak satu folder | Pastikan keempat file satu folder dan terminal dibuka di folder itu |
| `KeyError: '7'` (atau huruf) | Jawaban bukan angka 0–5 | Jalankan ulang dan ketik angka 0–5 saja |
| `can't open file 'main.py'` | Terminal berada di folder lain | Pindah ke folder ini dengan `cd`, lalu ulangi |

## Mengubah knowledge base

Aturan ada di daftar `RULES` dalam `knowledge_base.py`. Contoh menambah aturan R6 (Latihan 2 Bab VII):

```python
    {"id": "R6", "if": ["E5"], "op": "AND",
     "then": "H2", "cf": 0.5},
```

- `if`: daftar kode gejala (premis);
- `op`: `"AND"` (semua premis, memakai nilai minimum) atau `"OR"` (salah satu premis, memakai nilai maksimum);
- `then`: kode kerusakan (H1, H2, atau H3);
- `cf`: *certainty factor* aturan dari pakar, antara -1 dan 1. Python memakai **titik**, bukan koma: tulis `0.5`, bukan `0,5`.

File `engine.py` tidak perlu diubah. Setelah mengubah aturan, jalankan ulang pengujian. Untuk gejala atau kerusakan baru, tambahkan juga labelnya di `LABEL`. Untuk gejala baru, tambahkan juga kodenya ke daftar `gejala` di bagian bawah `main.py`.
