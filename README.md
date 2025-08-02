# 🎮 Tetris Game in Python (Pygame)

Classic Tetris built in Python using the `pygame` library. This project includes all the basic features of a Tetris game, including a scoring system, block rotation (including blocks of length 4), collision detection, and a level system.

![Tetris Preview](Preview.png) <!-- optional if you have a screenshot -->

---

## 🧩 Key Features

- ✅ All 7 Tetris block shapes (I, J, L, O, S, T, Z)
- 🔄 Block rotation with the up arrow key
- ⬇️ Automatic block down movement
- 💥 Full row deletion
- 🧠 Collision detection and game over
- 🧱 Color-based grid system
- 🎮 Intuitive game controls via keyboard

---

## 🕹️ Controls

| Buttons | Action |
|---------------|------------------------|
| ⬅️ Left | Slide block to the left |
| ➡️ Right | Slide block to the right |
| ⬇️ Down | Accelerate fall |
| 🔼 Up | Rotate block |
| `ESC` | Exit game |

---

## 🚀 How to Run

### 1. Clone Repository
```bash
git clone https://github.com/YOUR_NAME/tetris-python.git
cd tetris-python
```

### 2. Install Dependencies
Make sure `pygame` is installed:
```bash
pip install pygame
```

### 3. Run the Game
```bash
python Tetris.py
```

---

## 🧪 Project Structure

```
tetris-python/
├── Tetris.py # Main game file
├── README.md # Documentation
└── preview.png # (Optional) Screenshots Game
```

---

## 🧠 Technical Notes

- The game uses a 10x20 grid system.
- Blocks are rendered based on 4x4 coordinates and calculated using `x, y` offsets.
- Long blocks (I) have two rotations: vertical and horizontal.
- The `rotate()` function has wall/collision validation.

---

## 👨‍💻 Created by

**Muhammad Yusuf Aditiya**
🎓 Student & Developer
💼 [LinkedIn](https://linkedin.com/in/Myfza) | 🌐 [Portfolio](https://vizart.netlify.app)
✉️ Email: vizart.id@email.com
