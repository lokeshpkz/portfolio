# Lokesh — Static Developer Portfolio (`portfolio`)

**Minimal Personal Portfolio Website**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-CSS3-E34F26.svg)](https://developer.mozilla.org/en-US/docs/Web/HTML)

A lightweight, static personal developer portfolio built with semantic HTML5, custom CSS, bundled web fonts (`EditorialNew`, `PPMori`, `Satoshi`, `Gropled`), custom cursor effects, and smooth scrolling.

---

## Features

- **Minimal Navigation & Layout**: Clean single-page structure (`index.html`) with About and Projects sections.
- **Custom Typography**: Local self-hosted `.woff` / `.woff2` / `.otf` fonts in `fonts/`.
- **Interactive Enhancements**: Custom pointer cursor (`js/cursor.js`) and smooth scrolling (`js/smooth-scroll.js`).
- **Zero Build Dependencies**: Pure HTML, CSS, and vanilla JavaScript — ready to host on GitHub Pages, Vercel, or Netlify.

---

## Project Structure

```text
portfolio/
├── css/style.css
├── fonts/
├── js/
│   ├── cursor.js
│   └── smooth-scroll.js
└── index.html
```

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/lokeshpkz/portfolio.git
   cd portfolio
   ```

2. **Preview locally**
   Open `index.html` with any local static server:
   ```bash
   npx serve .
   # or with Python:
   python3 -m http.server 8080
   ```

---

## Contributing & Security

- Contributions and feedback are welcome via [CONTRIBUTING.md](CONTRIBUTING.md).
- Security reports can be submitted as described in [SECURITY.md](SECURITY.md).

## License

Licensed under the [MIT License](LICENSE).
