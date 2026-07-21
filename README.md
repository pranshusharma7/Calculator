# 🧮 Calculator

A clean, minimal web-based calculator built with **HTML**, **CSS**, and **vanilla JavaScript**. Features a glassmorphism-inspired UI with a gradient background and circular buttons.

**By Pranshu Sharma**

## Demo Preview

A dark gradient background with a translucent calculator card, right-aligned input display, and rounded (pill-shaped) buttons — the `=` button is highlighted in orange for quick visibility.

## Features

- ➕ Basic arithmetic operations: addition, subtraction, multiplication, division
- 🔢 Percentage (`%`) calculations
- ⌫ `DEL` button to remove the last entered character
- 🔄 `AC` button to clear the entire input
- ⚠️ Graceful error handling for invalid expressions (shows `Error` instead of crashing)
- 🎨 Responsive, modern UI with custom fonts (Questrial, Raleway, Roboto via Google Fonts)

## Project Structure

```
├── index.html      # Markup for the calculator layout
├── index.js        # Core logic — button clicks, expression evaluation
├── style.css        # Styling — layout, gradients, buttons, fonts
└── README.md         # Project documentation
```

## How It Works

1. Every button on the calculator has a click listener attached to it dynamically (using `Array.from()` + `forEach`).
2. As buttons are clicked, their label (`innerHTML`) is appended to a running `string`, which is reflected live in the input box.
3. Special buttons are handled separately:
   - **`AC`** → clears the input and internal string
   - **`DEL`** → removes the last character
   - **`=`** → evaluates the expression using `eval()`, converting `%` to `/100` first for percentage support
4. If the expression is invalid, a `try...catch` block catches the error and displays `Error` in the input box instead of breaking the app.

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Structure/layout |
| CSS3 | Styling, gradients, glass effect |
| JavaScript (ES6) | Calculator logic and DOM interaction |
| Google Fonts | Custom typography |

## Getting Started

No build steps or dependencies required — it's a static site.

1. Clone or download this repository
2. Open `index.html` in any modern web browser
3. Start calculating! 🎉

```bash
git clone <your-repo-url>
cd calculator
open index.html   # or double-click the file
```

## ⚠️ Known Limitation

This calculator uses JavaScript's built-in `eval()` function to evaluate expressions. While convenient for a small project like this, `eval()` can execute arbitrary code and is generally **not recommended for production applications** due to security risks. For real-world use, consider replacing it with a safer expression parser (e.g., [math.js](https://mathjs.org/)) or writing a custom parser.

## Author

**Pranshu Sharma**
- GitHub: [@pranshusharma7](https://github.com/pranshusharma7)
- LinkedIn: [Pranshu Kumar](https://linkedin.com/in/pranshu-kumar-6742a4323)

## License

This project is open source and available for personal and educational use.
