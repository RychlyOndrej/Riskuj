# 🎲 Riskuj

A dynamic, interactive quiz game inspired by the popular **Máme rádi Česko** show. Designed for teams of 2–6 players, the application provides a fully offline, browser-based experience—no installation or server required.

## 🎮 Game Overview

Players compete in a vibrant, colored grid representing up to 6 different categories. The game features a user-friendly interface optimized for projection, making it perfect for group events and interactive sessions.

## ✨ Key Features

- **Multi-Category Grid**: Support for up to 6 distinct categories, each with its own color and point value.
- **Team Management**: Supports 2–6 teams with custom names.
- **Interactive Scoring**: Easy manual score management using dedicated `+` and `-` buttons.
- **Rich Content**: Support for high-quality images alongside quiz questions.
- **Offline Performance**: Runs entirely in your browser for reliable performance anywhere.
- **Optimized for Projection**: A sleek dark theme designed to look great on large screens.

## 📂 Question Format (CSV/Excel)

The game is data-driven, allowing for easy content updates via Excel (.xlsx) or CSV files:

| Column | Description | Example |
| :--- | :--- | :--- |
| **Category** | Name of the category (max 6) | `Geography` |
| **Question** | The text of the question | `What is the capital of Czechia?` |
| **Answer** | The correct answer | `Prague` |
| **Points** | Point value for the answer | `100` |
| **Image** | URL or local path (optional) | `https://...` |

*The package includes a sample file `vzor_otazky.csv` with 30 questions across 6 categories.*

## 🚀 Quick Start

1. **Download**: Get the project folder.
2. **Run**: Open `index.html` in any modern web browser.
3. **Customize**: Replace the sample file with your own question data.

## 🛠 Tech Stack

- **Core**: JavaScript (Vanilla)
- **Styling**: CSS3
- **Data Support**: Excel (.xlsx), CSV
- **Deployment**: Static HTML (No backend required)

---

## 📂 Project Structure

```text
Riskuj/
├── index.html          # Main application entry
├── style.css           # Game design and layout
├── script.js           # Game logic
├── NAVOD.md            # Official game rules
└── vzor_otazky.csv     # Sample question file
```
