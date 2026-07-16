<div align="center">

# 💱 Currency Converter

### A sleek, real-time currency converter with a modern glassmorphism UI

[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](#)

</div>

---

## 📸 Screenshots

<div align="center">

### 🖥️ Desktop View
![Desktop](https://github.com/user-attachments/assets/screenshot-desktop)

### 📱 Mobile View
![Mobile](https://github.com/user-attachments/assets/screenshot-mobile)

</div>

---

## ✨ Features

- 🔄 **Real-time exchange rates** — Fetches live data from [ExchangeRate API](https://www.exchangerate-api.com/)
- 🏳️ **Auto-updating flags** — Country flags change automatically when you select a currency
- 🎨 **Glassmorphism UI** — Frosted glass card with animated gradient background
- 📱 **Fully responsive** — Works seamlessly on desktop, tablet, and mobile
- ⚡ **Lightning fast** — Vanilla HTML, CSS & JS — no frameworks, no bloat
- 🎯 **150+ currencies** — Supports all major world currencies

---

## 🛠️ Tech Stack

| Technology | Purpose |
|:-----------|:--------|
| **HTML5** | Structure & semantics |
| **CSS3** | Styling, animations & responsive design |
| **JavaScript** | API calls, DOM manipulation & interactivity |
| **ExchangeRate API** | Live currency exchange rates |
| **FlagsAPI** | Country flag images |
| **Font Awesome** | Icons |

---

## 📂 Project Structure

```
Currency-Converter/
├── index.html      # Main HTML file
├── style.css       # All styles & responsive design
├── script.js       # App logic — API calls, dropdowns, flags
├── code.js         # Country code ↔ currency code mapping
├── favicon.svg     # Custom gradient favicon
└── README.md       # This file
```

---

## 🚀 How It Works

### 1. Enter Amount
Type the amount you want to convert in the input field.

### 2. Select Currencies
Choose your **source** and **target** currencies from the dropdowns. Flags update automatically!

### 3. Get Exchange Rate
Click **Get Exchange Rate** — the app fetches live rates and displays the converted amount.

---

## ⚙️ Workflow

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│  User enters │────▶│  Selects     │────▶│  Clicks button   │
│  amount      │     │  currencies  │     │                  │
└──────────────┘     └──────────────┘     └────────┬─────────┘
                                                   │
                                          ┌────────▼─────────┐
                                          │  Fetches live    │
                                          │  rates from API  │
                                          └────────┬─────────┘
                                                   │
                                          ┌────────▼─────────┐
                                          │  Calculates &    │
                                          │  displays result │
                                          └──────────────────┘
```

---

## 🔧 Setup & Usage

1. **Clone** the repository
   ```bash
   git clone https://github.com/siddharth805/Currency-Converter.git
   ```

2. **Open** `index.html` in your browser — that's it! No server needed.

---

## 👨‍💻 Author

**Siddharth Patel**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/siddharth805)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">

**Made with ❤️ and vanilla JavaScript**

</div>
