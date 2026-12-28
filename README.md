# Physics Virtual Lab

> An interactive browser-based **Distance–Time Graph Simulation** powered by Chart.js to help visualize uniform linear motion.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)

---

## Overview

**Physics Virtual Lab** is a minimal client-side simulation that lets students enter a constant speed and immediately plot the corresponding **Distance vs. Time** graph over a 10-second interval (`t = 0 s` to `10 s`). It demonstrates the linear relationship `Distance = Speed × Time` interactively right in the browser.

---

## Features

- **Speed Input Control** — Numeric input configured with `min="1"`, `max="20"`, and default value `5` m/s.
- **Interactive Line Graph (`Chart.js`)** — Plots `Distance (m)` on the Y-axis against `Time (seconds)` on the X-axis using a filled green curve (`tension: 0.2`).
- **Live Re-Simulation** — Clicking **Simulate** invokes `drawGraph()`, cleanly destroying the previous Chart.js instance before rendering the updated plot.
- **Responsive Canvas Container** — Scales cleanly up to `max-width: 600px` with a dark green accent palette (`#0b3b2e` / `#145a45`).

---

## Project Structure

```text
physics-virtual-lab/
├── index.html   # Layout, speed input controls, Chart.js CDN import, and <canvas>
├── script.js    # Data generation loop (t = 0..10s) and Chart.js rendering logic
└── style.css    # Centered layout, control styling, and responsive chart container
```

> **Note:** Chart.js is loaded from `https://cdn.jsdelivr.net/npm/chart.js`, so an internet connection is required when opening the page. Also note that `index.html` currently uses spaces instead of hyphens in the viewport meta attributes (`width=device width, initial scale=1.0`).

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/omarfarooq-cpu/physics-virtual-lab.git
   cd physics-virtual-lab
   ```
2. Open `index.html` in a web browser.
3. Enter a speed between `1` and `20` m/s and click **Simulate** to generate the Distance–Time graph.

---

## Author

**Mohamed Omar Farooq**  
B.Tech Electronics and Communication Engineering  
B.S. Abdur Rahman Crescent Institute of Science and Technology, Chennai

[![Portfolio](https://img.shields.io/badge/Portfolio-farooqengineertech.netlify.app-0F172A?style=flat-square&logo=netlify&logoColor=white)](https://farooqengineertech.netlify.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohamed-omar-farooq-693630300/)
[![GitHub](https://img.shields.io/badge/GitHub-omarfarooq--cpu-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/omarfarooq-cpu)
