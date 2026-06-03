# Simple-Calculator-C-Language
# 🧮 Simple Calculator — C Language  A feature-rich **Calculator** built in C with basic operations, scientific functions, unit converter, and calculation history saved to file.

---

## 📌 Features

### ➕ Basic Calculator
- Addition, Subtraction, Multiplication, Division, Modulo
- Input as natural expression: `10 + 5`

### 🔬 Scientific Calculator
- Square Root, Power (x^y), Square, Cube
- Log Base 10, Natural Log (ln)
- Sine, Cosine, Tangent (in degrees)
- Absolute Value, Factorial (0–20)

### 🔄 Unit Converter
- km ↔ miles
- kg ↔ pounds
- Celsius ↔ Fahrenheit
- meters ↔ feet

### 📜 Calculation History
- Every result is saved automatically
- View full history with expressions and results
- Clear history anytime
- History persists between sessions (file I/O)

---

## 🛠️ Technical Highlights

| Concept | Usage |
|---|---|
| File Handling | Binary `.dat` file saves history between runs |
| Math Library | `math.h` for sqrt, pow, log, trig functions |
| Structs | `History` struct for storing past calculations |
| Arrays | Fixed-size history array (up to 100 entries) |

---

## 🚀 How to Run

### Compile
```bash
gcc calculator.c -o calculator -lm
```

> **Note:** `-lm` flag is required to link the math library.

### Run
```bash
# Linux / macOS
./calculator

# Windows
calculator.exe
```

---

## 📁 File Structure

```
simple-calculator/
│
├── calculator.c        # Main source code
├── calc_history.dat    # Auto-generated history file
└── README.md
```

---

## 🖥️ Menu Preview

```
====================================================
   SIMPLE CALCULATOR  |  MAIN MENU
   Author: Maryem Waseem
====================================================
  [1] Basic Calculator  (+  -  *  /  %)
  [2] Scientific Calculator
  [3] Unit Converter
  [4] View History
  [5] Clear History
  [0] Exit
```

---

## 📚 Concepts Practiced

- Basic arithmetic operations
- Math library functions (`sqrt`, `pow`, `log`, `sin`, `cos`, `tan`)
- File I/O with binary files (`fread`, `fwrite`)
- Struct arrays for history tracking
- Menu-driven console application

---

## 👩‍💻 Author

**Maryem Waseem**

---

## 📄 License

MIT License — free to use and modify.
