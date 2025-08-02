# 🎮 Tetris Game in Python (Pygame)

Tetris klasik yang dibuat dengan Python menggunakan library `pygame`. Proyek ini mencakup semua fitur dasar game Tetris, termasuk sistem skor, rotasi blok (termasuk blok panjang 4), deteksi tabrakan, dan sistem level.

![Tetris Preview](preview.png) <!-- opsional jika kamu punya screenshot -->

---

## 🧩 Fitur Utama

- ✅ Semua 7 bentuk blok Tetris (I, J, L, O, S, T, Z)
- 🔄 Rotasi blok dengan tombol panah atas
- ⬇️ Pergerakan blok ke bawah otomatis
- 💥 Penghapusan baris penuh
- 🧠 Deteksi tabrakan dan game over
- 🧱 Sistem grid berbasis warna
- 🎮 Kontrol game intuitif via keyboard

---

## 🕹️ Kontrol

| Tombol        | Aksi                  |
|---------------|-----------------------|
| ⬅️ Kiri       | Geser blok ke kiri     |
| ➡️ Kanan      | Geser blok ke kanan    |
| ⬇️ Bawah      | Percepat jatuh         |
| 🔼 Atas       | Rotasi blok            |
| `ESC`         | Keluar dari permainan  |

---

## 🚀 Cara Menjalankan

### 1. Clone Repository
```bash
git clone https://github.com/NAMA_KAMU/tetris-python.git
cd tetris-python
```

### 2. Install Dependensi
Pastikan `pygame` sudah terpasang:
```bash
pip install pygame
```

### 3. Jalankan Game
```bash
python Tetris.py
```

---

## 🧪 Struktur Proyek

```
tetris-python/
├── Tetris.py          # Main game file
├── README.md          # Dokumentasi
└── preview.png        # (Opsional) Screenshot game
```

---

## 🧠 Catatan Teknis

- Game menggunakan sistem grid 10x20.
- Blok dirender berdasarkan koordinat 4x4 dan dihitung offset `x, y`.
- Blok panjang (I) memiliki 2 rotasi: vertikal dan horizontal.
- Fungsi `rotate()` memiliki validasi terhadap dinding/tabrakan.

---

## 👨‍💻 Dibuat oleh

**Muhammad Yusuf Aditiya**  
🎓 Pelajar & Developer  
💼 [LinkedIn](https://linkedin.com/in/USERNAME) | 🌐 [Portfolio](https://yourwebsite.com)  
✉️ Email: your@email.com

---

## 📄 Lisensi

Proyek ini menggunakan lisensi MIT. Silakan gunakan, modifikasi, dan distribusikan!