# Toolsy.one — Free Online Calculators & Everyday Utilities

[![HTML5](https://img.shields.io/badge/HTML5-Single_Page_App-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-Light_%26_Dark_Theme-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6_Hash_Router-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![jsPDF](https://img.shields.io/badge/jsPDF-2.5.1-0F766E?style=for-the-badge)](https://github.com/parallax/jsPDF)
[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-Live-222222?style=for-the-badge&logo=githubpages&logoColor=white)](https://sarangmane4999.github.io/toolsy/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> A fast, zero-signup, privacy-first suite of everyday calculators and browser utilities built as a lightweight Single Page Application.

---

## Project Description

**Toolsy.one** is my first web application — a clean, distraction-free utility hub providing seven everyday calculators and converters in one place without accounts, ads, or server uploads. Every calculation and file conversion runs 100% locally inside the user's browser, making it instant, private, and effortless to host as a static site on GitHub Pages.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend Core** | HTML5, CSS3 (Custom Properties & Responsive Grid), Vanilla JavaScript (ES6) |
| **Routing & State** | Custom client-side hash router (`#/route`), `localStorage` theme persistence |
| **PDF Generation** | `jsPDF` (`2.5.1`) + browser `FileReader` API for client-side Image-to-PDF conversion |
| **Typography & Icons** | Google Fonts (`Inter`), `@phosphor-icons/web` |
| **Hosting** | GitHub Pages (`main` branch) |

---

## Key Features

- **Percentage Calculator (`#/percentage-calculator`)**: Switch between *Basic %*, *Percentage Increase*, and *Percentage Decrease* modes with instant reset.
- **Unit Converter (`#/unit-converter`)**: Real-time conversion across **Length** (Meters, Kilometers, Centimeters, Millimeters, Miles, Yards, Feet, Inches), **Weight** (Kilograms, Grams, Milligrams, Pounds, Ounces), and **Temperature** (Celsius, Fahrenheit, Kelvin).
- **EMI Calculator (`#/emi-calculator`)**: Computes monthly loan EMI and total interest payable from loan amount, annual interest rate, and tenure in years.
- **BMI Calculator (`#/bmi-calculator`)**: Calculates Body Mass Index from weight (kg) and height (cm) with color-coded health categories (*Underweight*, *Normal Weight*, *Overweight*, *Obese*).
- **Age Calculator (`#/age-calculator`)**: Breaks down age into years, months, and days from a selected date of birth.
- **Word & Character Counter (`#/word-counter`)**: Live counts for words, total characters, characters without spaces, and estimated reading time (200 WPM).
- **Image to PDF Converter (`#/pdf-tools`)**: Drag-and-drop or select multiple JPG/PNG images, preview thumbnails, and export a combined `toolsy-document.pdf` locally without uploading files to any server.
- **Light & Dark Mode**: Persistent theme toggle stored in `localStorage` with Teal-accented accessible contrast.
- **Built-in Legal & Contact Modals**: Clean modal dialogs for Terms & Conditions, Privacy Policy, and toggleable contact information.

---

## Screenshots & Demo

### Home Dashboard
![Toolsy.one Home](screenshots/home.png)

### Percentage Calculator
![Percentage Calculator](screenshots/percentage-calculator.png)

### Image to PDF Converter
![Image to PDF Converter](screenshots/image-to-pdf.png)

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Esc` | Closes any open modal dialog (Terms & Conditions or Privacy Policy) |
| `Tab` / `Shift + Tab` | Navigates across header links, form inputs, theme toggle, and tool cards |

---

## Development Process

1. **Design System & Theme Tokens**: Created a CSS custom-property palette (`--primary`, `--bg-body`, `--bg-card`, `--text-main`, `--border-color`) supporting seamless Light and Dark modes via `[data-theme="dark"]`.
2. **Client-Side Hash Router**: Built a lightweight `routes` table mapped to view-builder functions (`renderHome`, `renderPercentageCalc`, `renderUnitConverter`, `renderEMICalc`, `renderBMICalc`, `renderAgeCalc`, `renderWordCounter`, `renderPdfTools`) that also update `document.title` and `<meta name="description">` per route.
3. **Local-Only Utilities**: Implemented every calculator and the `FileReader` + `jsPDF` image-to-PDF workflow directly in the browser so no user inputs ever leave the device.
4. **Cleanup & Verification**: Removed empty `.ad-slot` advertisement placeholder blocks from the homepage and tool views for a clean user experience, validated JavaScript syntax, and verified rendering in a headless browser before publishing.

---

## What I Learned

- Structuring a multi-view Single Page Application in pure Vanilla JavaScript using `hashchange` routing without a build step or framework.
- Implementing responsive CSS Grid layouts and persistent Dark/Light themes with CSS variables and `localStorage`.
- Working with browser `FileReader` APIs, drag-and-drop events, and client-side PDF generation via `jsPDF`.
- Documenting, organizing, and deploying a static web app cleanly via GitHub Pages.

---

## Future Improvements

- Add a mobile hamburger drawer menu so all tools remain accessible on screens under `768px`.
- Upgrade **Image to PDF** to support per-image removal/reordering, automatic PNG/JPEG format handling, vertical fit-to-page scaling for tall screenshots, and manual clearing.
- Fix edge cases in **Age Calculator** (month-end rollover & UTC date parsing) and **EMI Calculator** (`0%` interest handling, currency selector, and principal-vs-interest visual bar).
- Add `Enter`-key submission, one-click **Copy Result** buttons, and a **Swap (`⇄`)** button in **Unit Converter**.
- Expand the catalog with additional local utilities such as a QR Code Generator, Password Generator, and Image Compressor.

---

## Installation & Setup

### Run Locally

```bash
git clone https://github.com/sarangmane4999/toolsy.git
cd toolsy
python -m http.server 8000
```

Open **http://localhost:8000** in your browser (or open [`index.html`](index.html) directly).

---

## Live Demo

Try it live on GitHub Pages: **[https://sarangmane4999.github.io/toolsy/](https://sarangmane4999.github.io/toolsy/)**

---

## License

Licensed under the [MIT License](LICENSE).
