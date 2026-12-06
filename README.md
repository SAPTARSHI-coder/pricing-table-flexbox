<div align="center">

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS_Flexbox-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout)
[![Google Fonts](https://img.shields.io/badge/Google_Fonts-Sono-4285F4?style=for-the-badge&logo=googlefonts&logoColor=white)](https://fonts.google.com/specimen/Sono)

# 💳 SaaS Pricing Table — Flexbox Layout

**A responsive three-tier SaaS pricing comparison UI crafted with pure CSS Flexbox and responsive breakpoints.**

</div>

---

## 📖 Overview

Three subscription tiers — **Basic** ($11.99/mo), **Standard** ($19.99/mo), and **Premium** ($49.99/mo) — are rendered in a centered Flexbox container. Each card displays plan pricing, storage/user allowances, support availability, and a call-to-action button. Below `1250px`, the layout adapts cleanly from a horizontal row into a vertical column stack.

---

## ✨ Key Concepts

- **Flexbox Distribution:** `display: flex`, `justify-content: center`, `align-items: center`, and `gap`
- **Equal-Width Constrained Cards:** `flex: 1` combined with `max-width: 400px`
- **Responsive Breakpoint:** `@media (max-width: 1250px)` switches `flex-direction` to `column` for smaller viewports
- **Typography:** Loaded with the **Sono** typeface from Google Fonts

---

## 🛠️ Tech Stack

| Technology | Role |
|---|---|
| **HTML5** | Semantic card and list markup |
| **CSS3 (Flexbox)** | Responsive horizontal-to-vertical layout |
| **Google Fonts (Sono)** | Monospace-inspired UI typography |

---

## 📂 Project Structure

```text
pricing-table-flexbox/
├── index.html             # Self-contained HTML + CSS implementation
└── project_overview.md    # Flexbox architecture & design notes
```

---

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/SAPTARSHI-coder/pricing-table-flexbox.git
   cd pricing-table-flexbox
   ```
2. Open `index.html` in any modern web browser.

---

<div align="center">
  <p><em>Designed and developed with ❤️ by <a href="https://github.com/SAPTARSHI-coder">Saptarshi Sadhu</a></em></p>
</div>
