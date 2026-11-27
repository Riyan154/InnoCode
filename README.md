<div align="center">

# 💧 DripLoop

### Every drop deserves another job.

*Recovered water. Local possibilities.*

![InnoCode](https://img.shields.io/badge/InnoCode-2026-0891b2?style=for-the-badge)
[![Live Project Demo](https://img.shields.io/badge/Project_Demo-Vercel-black?style=for-the-badge&logo=vercel)](https://innocode26-rho.vercel.app/)

**Built for the InnoCode 2026 Vibe Coding Hackathon**

</div>

---

## Overview

DripLoop is a sustainability-focused web application designed to give air-conditioning condensate a second life. It connects buildings with surplus recovered water to collectors seeking water for suitable non-potable applications.

Inspired by the UAE's need for sustainable water management, DripLoop demonstrates how a circular water economy could reduce unnecessary waste and make better use of existing resources.

## Live demo

**[Explore DripLoop →](https://innocode26-rho.vercel.app/)**

The hackathon project demo is hosted on Vercel from a separate repository. This repository contains the project source code.

## Features

| Feature | Description |
| --- | --- |
| Collector view | Discover water sources and search by intended use. |
| Building view | Publish available water quantities, collection deadlines and quality notes. |
| Water matching | Identify potentially suitable sources based on the collector's needs. |
| Claims and collection | Reserve quantities and confirm collection within the prototype. |
| Impact dashboard | Track confirmed litres reused, with provision for environmental estimates. |
| Accessible design | High-contrast mode and clearly labelled controls. |
| Local storage | Retain demo records in the browser. |

## How it works

1. Buildings list their recovered AC condensate.
2. Collectors search for a potential water source.
3. Collectors review quality notes and claim a quantity.
4. Confirmed collections contribute to the water reuse counter.

## Technology stack

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

Built using HTML, CSS and vanilla JavaScript, with browser-local persistence and custom interface animations.

## Project structure

```text
InnoCode/
├── index.html       # Main interface
├── style.css        # Core styling
├── cinematic.css    # Visual enhancements
├── data.js          # Demo data and configuration
├── matching.js      # Water-use matching
├── app.js           # Application logic
├── ui.js            # Interface enhancements
├── motion.js        # Animations
└── README.md        # Documentation
```

## Run locally

```bash
git clone https://github.com/Riyan154/InnoCode.git
cd InnoCode
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser.

## Prototype scope

DripLoop is a hackathon prototype. Demo buildings are fictional and records are stored in the browser rather than shared across users. Environmental estimates require verified conversion factors. AC condensate is non-potable; actual reuse requires appropriate quality assessment and treatment. It must not be used for drinking, cooking or animal drinking water.

## Hackathon

Developed for **InnoCode 2026**, a vibe coding hackathon, combining sustainability, creativity and web development to address a practical environmental challenge.

---

<div align="center">

**Collected from cooling. Passed on with purpose.**

[Live project demo](https://innocode26-rho.vercel.app/) · [Source code](https://github.com/Riyan154/InnoCode)

</div>
