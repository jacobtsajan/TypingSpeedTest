<div align="center">

# ⌨️ Typing Speed Test

**A desktop typing speed test application built with Java Swing**

![Java](https://img.shields.io/badge/Java-22-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/Swing-GUI-007396?style=for-the-badge&logo=java&logoColor=white)
![NetBeans](https://img.shields.io/badge/NetBeans-IDE-1B6AC6?style=for-the-badge&logo=apachenetbeans&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

Test and improve your typing speed with real-time WPM tracking, accuracy measurement, and instant feedback.

---

</div>

## 📋 Table of Contents

- [About](#about)
- [Features](#features)
- [Demo](#demo)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Application](#running-the-application)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Built With](#built-with)
- [Contributing](#contributing)
- [License](#license)

---

## 📖 About

**Typing Speed Test** is a lightweight, cross-platform desktop application that measures your typing speed and accuracy. It presents a random sample text, tracks your input in real time, and calculates your Words Per Minute (WPM) along with an accuracy percentage once you finish. It uses **Java Swing** for the GUI with a clean **Nimbus Look and Feel**.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎲 **Random Text Prompts** | Each test randomly selects from a pool of sample sentences, keeping practice fresh |
| ⏱️ **Live Timer** | A real-time timer updates every second so you can track elapsed time as you type |
| 📊 **WPM Calculation** | Calculates your Words Per Minute based on the total words typed and time taken |
| 🎯 **Accuracy Tracking** | Character-by-character comparison gives you a precise accuracy percentage |
| ❌ **Error Count** | Displays the exact number of mistyped characters at the end of each test |
| 🔒 **Input Guard** | Prevents you from typing beyond the sample text length to ensure fair measurement |
| 🎨 **Nimbus L&F** | Uses the modern Nimbus Look and Feel for a polished, native appearance |

---

## 🎬 Demo

1. **Launch** the application — a window with a text area, timer, and start button appears.
2. **Click "Start Test"** — a random sentence loads into the text area and the timer begins.
3. **Type the text** as fast and accurately as you can in the input field.
4. **View results** — once your input matches the sample, a dialog displays your WPM, accuracy, time, and error count.

```
┌──────────────────────────────────────────────┐
│  Time: 12 seconds                            │   |
│                                              │   |
│  ┌──────────────────────────────────────────┐│
│  │ the quick brown fox jumps over the lazy      ││
│  │ dog                                      │    │
│  └──────────────────────────────────────────┘│
│                                                  │  
│              [ Start Test ]                      │
│                                                  │
│  ┌──────────────────────────────────────────┐│
│  │ the quick brown fox jumps over th...         |│
│  └──────────────────────────────────────────┘│
└──────────────────────────────────────────────┘
```

---

## 🚀 Getting Started

### Prerequisites

- **Java Development Kit (JDK) 22** or later — [Download here](https://jdk.java.net/)
- **Apache NetBeans** (recommended) — [Download here](https://netbeans.apache.org/)
  - Alternatively, any IDE that supports Ant-based Java projects or the command line.

### Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/jacobtsajan/TypingSpeedTest.git
   cd TypingSpeedTest
   ```

2. **Open in NetBeans:**

   - Go to **File → Open Project**
   - Navigate to the cloned `TypingSpeedTest` directory and open it

### Running the Application

**Option 1 — Using NetBeans:**

- Right-click the project → **Run**
- Or press <kbd>F6</kbd>

**Option 2 — Using the command line:**

```bash
# Compile
javac -d build/classes src/TypingTestGUI.java src/timerLabel.java src/typingspeedtest/TypingSpeedTest.java

# Run
java -cp build/classes TypingTestGUI
```

**Option 3 — Using Apache Ant:**

```bash
ant run
```

---

## ⚙️ How It Works

```mermaid
flowchart TD
    A[Launch Application] --> B[Click 'Start Test']
    B --> C[Random sample text loads]
    B --> D[Timer starts counting]
    C --> E[User types in input field]
    D --> E
    E --> F{Input matches sample?}
    F -- No --> E
    F -- Yes --> G[Timer stops]
    G --> H[Calculate WPM, Accuracy & Errors]
    H --> I[Display results dialog]
```

**Key calculations:**

- **Words Per Minute (WPM):** `total_words / (elapsed_seconds / 60)`
- **Accuracy:** `100 - ((errors × 100) / sample_length)`
- **Errors:** Character-by-character mismatch count + length difference

---

## 📂 Project Structure

```
TypingSpeedTest/
├── build/                          # Compiled class files (auto-generated)
├── nbproject/                      # NetBeans project configuration
│   ├── build-impl.xml
│   ├── project.properties
│   └── project.xml
├── src/
│   ├── TypingTestGUI.java          # Main GUI — Swing JFrame with all logic
│   ├── TypingTestGUI.form          # NetBeans GUI form designer file
│   ├── timerLabel.java             # Timer label utility class
│   └── typingspeedtest/
│       └── TypingSpeedTest.java    # Application entry point
├── build.xml                       # Ant build script
├── manifest.mf                     # JAR manifest
└── README.md
```

### Core Components

| File | Responsibility |
|---|---|
| `TypingTestGUI.java` | Main application window — handles UI layout, timer, input validation, WPM & accuracy calculation, and result display |
| `timerLabel.java` | Utility class for the timer label component |
| `TypingSpeedTest.java` | Package entry point with `main()` method |

---

## 🛠️ Built With

- **[Java 22](https://jdk.java.net/22/)** — Language & runtime
- **[Java Swing](https://docs.oracle.com/javase/tutorial/uiswing/)** — GUI framework
- **[Nimbus L&F](https://docs.oracle.com/javase/tutorial/uiswing/lookandfeel/nimbus.html)** — Modern look and feel
- **[Apache Ant](https://ant.apache.org/)** — Build automation
- **[Apache NetBeans](https://netbeans.apache.org/)** — IDE & form designer

---

## 🤝 Contributing

Contributions are welcome! Here are some ideas for improvement:

- [ ] Add difficulty levels (short / medium / long texts)
- [ ] Highlight correct & incorrect characters in real time
- [ ] Store a history of past scores
- [ ] Add a leaderboard or personal best tracker
- [ ] Support custom/user-provided text passages
- [ ] Add keyboard heatmap visualization

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">

**⭐ Star this repo if you found it useful!**

Made with ☕ and Java

</div>
