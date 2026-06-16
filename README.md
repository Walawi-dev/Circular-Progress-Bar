# Circular Progress Bar

A minimal, customizable circular progress bar built with HTML, CSS, and a tiny bit of JavaScript.

**Live demo:** Open `index.html` in your browser (double-click or serve with a local web server).

---

**Features**

- Pure HTML/CSS SVG circle with a gradient stroke.
- Lightweight JavaScript to animate the percent counter.
- Easy to customize size, colors, and target percentage.

---

**Files**

- `index.html` — markup and script that drives the progress counter and SVG.
- `style.css` — visual styling and SVG animation rules.
- `README.md` — this file.

---

**Quick Start**

1. Clone or download the project files to a folder.
2. Open `index.html` in your web browser.

Optional: to develop with live reload, install the VS Code Live Server extension and choose "Open with Live Server".

**Run from command line** (serves current folder on localhost:)

- Using Python 3:

```bash
python -m http.server 8000
```

Then open http://localhost:8000 in your browser and click `index.html`.

---

**How it works**

- The SVG contains a `<circle>` element whose stroke is styled by CSS.
- `stroke-dasharray` and `stroke-dashoffset` are used to visually reveal the stroke.
- The JavaScript increments a `counter` variable up to a target (65 by default) and updates the text inside the `#number` element. When the counter reaches the target, the interval is cleared.

**Customize**

- Target percent: edit the stopping condition in the script inside `index.html` (currently `if (counter >= 65)`).
- Colors: change the gradient stops in the `<linearGradient id="GradientColor">` block inside `index.html` or override `stroke` in `style.css`.
- Size: change the SVG `width`/`height` and the circle `r`/`cx`/`cy` values (make sure the math fits: circumference = 2πr).
- Animation length: adjust the CSS `animation: anim 2s` duration or the JavaScript interval delay.

---

**Accessibility & Improvements**

- Add `aria-label` or visually hidden text for screen readers to convey progress.
- Tie the SVG animation to the JavaScript counter so they stay in sync (e.g., set `stroke-dashoffset` dynamically).
- Make the target percent a data attribute on the `.skill` container and read it from script for easier reuse.

---

**Contributing**

Contributions, suggestions, and fixes are welcome. Open an issue or submit a pull request.

---

**License**

This project is provided under the MIT License. Feel free to use and adapt it.
