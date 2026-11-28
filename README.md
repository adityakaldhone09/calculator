# 🧮 CalcPulse

<p align="center">
  <img src="./public/favicon.svg" alt="CalcPulse Logo" width="80" height="80" />
</p>

<h3 align="center">Next-Generation Responsive Calculator & Scientific Engineering Workstation</h3>

<p align="center">
  An ultra-modern, glassmorphic computing suite engineered with <b>React 19</b>, <b>Vite 8</b>, <b>Express 5</b>, and <b>Vanilla CSS</b>. Designed for mathematicians, engineers, programmers, students, and financial analysts.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-8.3-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/Express-5.2-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express 5" />
  <img src="https://img.shields.io/badge/Node.js-%3E%3D20.0.0-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Render-Deployable-46E3B7?style=for-the-badge&logo=render&logoColor=white" alt="Render" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License" />
</p>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Workspace Modules & Feature Tour](#-workspace-modules--feature-tour)
  - [1. Core & Scientific Keypad](#1-core--scientific-keypad)
  - [2. Multi-Theme Design System](#2-multi-theme-design-system)
  - [3. Programmer Mode & 32-Bit Bitboard](#3-programmer-mode--32-bit-bitboard)
  - [4. Multi-Category Unit & Currency Converter](#4-multi-category-unit--currency-converter)
  - [5. Financial & Investment Calculator](#5-financial--investment-calculator)
  - [6. 2D Interactive Function Grapher](#6-2d-interactive-function-grapher)
  - [7. Matrix Studio & Linear Systems](#7-matrix-studio--linear-systems)
  - [8. Calculus & Numerical Quadrature Lab](#8-calculus--numerical-quadrature-lab)
  - [9. Complex Numbers & Classical Physics Lab](#9-complex-numbers--classical-physics-lab)
  - [10. Tape History & Quick Statistics](#10-tape-history--quick-statistics)
- [Keyboard Shortcuts](#-keyboard-shortcuts)
- [System Architecture](#-system-architecture)
- [REST API Reference](#-rest-api-reference)
- [Security & Mathematical Hardening](#-security--mathematical-hardening)
- [Repository Structure](#-repository-structure)
- [Prerequisites & Getting Started](#-prerequisites--getting-started)
- [Automated Testing & Verification](#-automated-testing--verification)
- [Production Deployment on Render](#-production-deployment-on-render)
- [Troubleshooting & FAQ](#-troubleshooting--faq)
- [License](#-license)

---

## 🌟 Overview

**CalcPulse** is an all-in-one scientific computing workstation that eliminates the gap between handheld desktop calculators and mathematical software suites. Built entirely with pure CSS glassmorphism, native Web Audio feedback, zero heavyweight UI frameworks, and robust Express backend integration, it serves as a lightweight, lightning-fast workstation for everyday calculations and advanced scientific modeling.

### Core Highlights:
- **Zero-Barrier Direct Launch**: Instant access to all 7 workspaces without mandatory login gates.
- **Unified Single-Service Runtime**: Single Render Node.js instance serves the optimized client bundle and API simultaneously.
- **Physical Keyboard Acceleration**: Full binding to hardware numeric keypads and hotkeys.
- **Native Synthesized Audio**: Tactile click feedback generated via the **Web Audio API** with zero external audio assets.
- **Dual Persistence**: Calculation tape synchronized across local browser `localStorage` and Express backend API.

---

## 🚀 Workspace Modules & Feature Tour

### 1. Core & Scientific Keypad
- **Standard & Scientific Modes**: Instant toggle to unlock radicals ($\sqrt{x}, \sqrt[3]{x}$), powers ($x^2, x^3, x^y$), reciprocals ($1/x$), factorials ($n!$), and mathematical constants ($\pi, e$).
- **Trigonometric Precision**: Switch between **Degrees (DEG)** and **Radians (RAD)** with trigonometric ($\sin, \cos, \tan$) and logarithmic ($\ln, \log_{10}$) evaluations.
- **Hardware Memory Engine**: Hardware-style `MC` (Clear), `MR` (Recall), `M+` (Add), `M-` (Subtract), and `MS` (Store) with active `M` badge indicator.
- **Auto-Scaling Typography**: Input display dynamically adjusts font sizes to prevent number clipping on overflow.

### 2. Multi-Theme Design System
Four ultra-modern, luminous glassmorphic aesthetics switchable in one click:
- **Aurora Dark** *(Default)*: Ambient indigo, magenta, and cosmic blue glow over obsidian glass.
- **Cyber Neon**: High-contrast electric cyan and fluorescent pink terminal vibes.
- **Slate Dark**: Minimalist dark gunmetal palette tuned for focus and low eye fatigue.
- **Frost White**: Luminous frosted glass with pastel glows and crisp typography.

### 3. Programmer Mode & 32-Bit Bitboard
- **Synchronized 4-Base Displays**: Live simultaneous conversions in **HEX** (Hexadecimal), **DEC** (Decimal), **OCT** (Octal), and **BIN** (Binary formatted in 4-bit nibbles).
- **Interactive 32-Bit Bitboard**: Click any individual bit cell ($31 \dots 0$) to toggle binary states with real-time decimal and hex re-evaluations.
- **Word Width Engine**: Native integer bit-masking across **QWORD (64-bit)**, **DWORD (32-bit)**, **WORD (16-bit)**, and **BYTE (8-bit)**.
- **Bitwise Operations**: Dedicated operations for `AND (&)`, `OR (|)`, `XOR (^)`, `NOT (~)`, `Lsh (<<)`, `Rsh (>>)`, and `MOD (%)`.

### 4. Multi-Category Unit & Currency Converter
- **6 Essential Categories**:
  - 💱 **Currency**: Live baseline rates for USD, EUR, GBP, JPY, INR, CAD, AUD, CHF, and CNY.
  - 📏 **Length**: km, m, cm, mm, miles, yards, feet, inches.
  - ⚖️ **Mass & Weight**: Metric tons, kg, g, mg, pounds, ounces.
  - 🌡️ **Temperature**: Celsius (°C), Fahrenheit (°F), Kelvin (K).
  - 💾 **Digital Storage**: Bytes, KB, MB, GB, TB, PB.
  - ⏱️ **Time**: Milliseconds, seconds, minutes, hours, days, weeks.
- **1-Click Swap & Transfer**: Bidirectional unit swap button (⇄) and "Send to Calculator" integration.

### 5. Financial & Investment Calculator
- **Loan & EMI Calculator**: Computes Monthly EMI, Total Interest, and Total Payable with interactive Principal vs Interest visual progress meters. Safely handles zero-interest loans.
- **Compound Interest & Wealth SIP**: Computes future values for lump-sum deposits and recurring monthly investments over arbitrary tenures and compounding frequencies.
- **Tip & Bill Splitter**: Calculates custom tip percentages, per-person contributions, and bill breakdowns.

### 6. 2D Interactive Function Grapher
- **High-DPI Cartesian Canvas**: Real-time rendering with adaptive grid lines, axis numbering, and neon curve illumination.
- **Hardened Math Evaluator**: Token-whitelisted mathematical parser preventing script injection while supporting trigonometric, polynomial, radical, exponential, and rational curves.
- **Crosshair Inspection & View Controls**: Interactive hover crosshair with $(x, f(x))$ coordinate pill, pan/drag navigation, zoom in/out, and origin reset.

### 7. Matrix Studio & Linear Systems
- **Dynamic Matrix Grids**: Dimension matrices up to $4 \times 4$ with bracket styling.
- **Linear Algebra Suite**: Matrix addition, subtraction, multiplication, scalar scaling, transpose ($A^T$), trace ($\operatorname{tr}(A)$), determinant ($\det(A)$), and Gauss-Jordan inversion ($A^{-1}$).
- **Equation Solvers**:
  - Quadratic equations ($ax^2 + bx + c = 0$) with real and complex conjugate roots ($u \pm vi$) and vertex coordinates.
  - Cubic equations ($ax^3 + bx^2 + cx + d = 0$) via Cardano's analytical method.
  - $2 \times 2$ and $3 \times 3$ linear systems using Cramer's rule and Gaussian elimination.

### 8. Calculus & Numerical Quadrature Lab
- **Numerical Definite Integration**: Simpson's 1/3 rule, Trapezoidal rule, and Midpoint rule with dynamic SVG Riemann area visualization.
- **Differential & Curvature Engine**: Central finite difference 5-point stencil for $f'(x_0)$ and $f''(x_0)$, concavity detection, tangent/normal line equations, and osculating circle radius.
- **Root Finding Engine**: Newton-Raphson and Bisection methods with step-by-step convergence tables.

### 9. Complex Numbers & Classical Physics Lab
- **Complex Plane & Argand Vectors**: Rectangular ($a + bi$) and polar ($r \angle \theta^\circ$) representations, complex arithmetic, powers, and roots with SVG vector plot.
- **2D/3D Geometry**: Surface area and volume calculators for planar polygons, circles, ellipses, spheres, cylinders, cones, toruses, and pyramids.
- **Physics Modeling**: Ballistic projectile motion (with Earth, Moon, Mars, Jupiter gravity presets), kinetic/potential energy, relativistic Lorentz factor ($\gamma$), Ohm's law, and LC resonant frequency.

### 10. Tape History & Quick Statistics
- **Live Search & Tape Filter**: Instant filtering across stored mathematical expressions and results.
- **Descriptive Statistics**: Automatic computation of Count ($N$), Sum ($\Sigma$), Mean ($\mu$), Minimum, and Maximum for calculation sessions.
- **Export Capabilities**: 1-click CSV spreadsheet export or formatted plain-text copy to clipboard.

---

## ⌨️ Keyboard Shortcuts

| Shortcut Key | Action | Context |
| :--- | :--- | :--- |
| `0` – `9` | Input Digits | Keypad |
| `.` | Input Decimal Point | Keypad |
| `+`, `-`, `*`, `/` | Arithmetic Operators (`+`, `-`, `×`, `÷`) | Standard / Scientific |
| `Enter` or `=` | Calculate Result | All modes |
| `Backspace` | Delete previous character | Display editing |
| `Escape` | All Clear (AC) | Keypad |
| `%` | Calculate Percentage | Standard / Scientific |
| `A` – `F` | Hexadecimal Digit Input | Programmer (HEX mode) |
| `&`, `\|`, `^`, `~` | Bitwise AND, OR, XOR, NOT | Programmer |

---

## 🏛️ System Architecture

CalcPulse utilizes a **unified single-service cloud architecture**. A single Node.js process hosts the Express 5 backend API and serves the production-compiled React 19 static bundle from `dist/`:

```
                           +---------------------------+
                           |    Client Web Browser     |
                           +-------------+-------------+
                                         |
                       Same-Origin HTTPS / HTTP Requests
                                         |
                                         v
                     +---------------------------------------+
                     |  Render Node.js Web Service (Express) |
                     |         Host: 0.0.0.0, Port: $PORT    |
                     +-------------------+-------------------+
                                         |
                +------------------------+------------------------+
                |                                                 |
                v                                                 v
      /api/* REST Endpoints                              Static Assets & SPA
  - GET  /api/health                                    - Static: /assets/*
  - GET  /api/history                                   - Static: /favicon.svg, /icons.svg
  - POST /api/history                                   - Assets 404: Unmatched /assets/*
  - DELETE /api/history/:id                             - SPA Fallback: dist/index.html
  - DELETE /api/history
  - GET  /api/converter/rates
  - POST /api/financial/emi
  - POST /api/financial/compound
  - POST /api/matrix/analyze
  - POST /api/equations/quadratic
  - Unmatched /api/* ──► JSON 404
```

### Key Architectural Safeguards:
1. **API Precedence**: All `/api/*` endpoints are registered before static file handlers.
2. **Explicit JSON 404s**: Unmatched `/api/*` calls return JSON 404 responses instead of leaking HTML fallbacks.
3. **Asset Isolation**: Unmatched `/assets/*` requests return 404 JSON, preventing missing JS/CSS bundles from serving `index.html`.
4. **Dynamic Port Binding**: The server binds to `0.0.0.0` and reads `process.env.PORT` dynamically, allowing cloud providers like Render to route ingress traffic without port conflicts.

---

## 📡 REST API Reference

### 1. Health Check
* **Endpoint**: `GET /api/health`
* **Response**:
```json
{
  "status": "ok",
  "service": "calcpulse",
  "uptime": 248,
  "timestamp": "2026-11-28T17:40:00.000Z",
  "environment": "production"
}
```

### 2. Calculation Tape History
* **GET `/api/history`**: Returns array of recent calculation records.
* **POST `/api/history`**: Appends an expression and result to the calculation tape.
  * **Payload**: `{"expression": "125 * 8", "result": "1000", "timestamp": "10:30:00 AM"}`
  * **Response**: `201 Created` with saved `{ success: true, entry: { id, expression, result, timestamp } }`
* **DELETE `/api/history/:id`**: Removes a single calculation record by ID.
* **DELETE `/api/history`**: Clears the entire calculation tape.

### 3. Currency Conversion Rates
* **Endpoint**: `GET /api/converter/rates`
* **Response**: Baseline conversion rates pegged against `USD`.

### 4. Financial Calculations
* **POST `/api/financial/emi`**:
  * **Payload**: `{"principal": 250000, "annualRate": 6.5, "tenureMonths": 240}`
  * **Response**: `{"success": true, "monthlyEmi": 1863.93, "totalInterest": 197343.20, "totalPayable": 447343.20, "principalRatio": 55.9, "interestRatio": 44.1}`
* **POST `/api/financial/compound`**:
  * **Payload**: `{"initialDeposit": 10000, "monthlyDeposit": 500, "annualRate": 8.5, "years": 10, "frequency": 12}`
  * **Response**: `{"success": true, "futureValue": 120144.50, "totalInvested": 70000.00, "totalInterest": 50144.50, "wealthRatio": 41.7}`

### 5. Linear Algebra & Equations
* **POST `/api/matrix/analyze`**:
  * **Payload**: `{"matrix": [[1, 2], [3, 4]]}`
  * **Response**: `{"success": true, "order": "2x2", "trace": 5, "determinant": -2, "isSingular": false}`
* **POST `/api/equations/quadratic`**:
  * **Payload**: `{"a": 1, "b": -5, "c": 6}`
  * **Response**: `{"success": true, "discriminant": 1, "type": "two_real", "roots": [3, 2], "vertex": {"x": 2.5, "y": -0.25}}`

---

## 🛡️ Security & Mathematical Hardening

- **Dynamic Math Parser Token Whitelisting**: The graphing and calculus evaluators extract all word tokens and validate them against an approved mathematical identifier set (`sin`, `cos`, `tan`, `sqrt`, `exp`, `log`, `pi`, `e`, etc.). Dangerous JavaScript primitives (`constructor`, `__proto__`, `window`, `document`, `eval`, `Function`, `process`) are blocked before execution.
- **Payload Size Limiting**: `express.json({ limit: '100kb' })` prevents oversized request denial-of-service attacks.
- **Production-Safe Error Handling**: Error middleware suppresses stack traces and internal paths in production mode.
- **Precision Validation**: Computations explicitly check `Number.isFinite()` and protect against division by zero, non-invertible singular matrices, and negative logarithms.

---

## 📂 Repository Structure

```text
calculator/
├── dist/                     # Production build output (generated by vite build)
│   ├── assets/               # Bundled & minified JS and CSS
│   ├── favicon.svg
│   └── index.html
├── public/                   # Public static assets
│   ├── favicon.svg
│   └── icons.svg
├── server/                   # Backend Express server
│   └── index.js              # API routes, static asset serving, and port binding
├── src/                      # Frontend React 19 source
│   ├── components/           # Calculator modules and workspaces
│   │   ├── Calculator.jsx          # Core & Programmer calculator
│   │   ├── CalculusLab.jsx         # Numerical integration & derivatives
│   │   ├── ComplexPhysicsLab.jsx   # Complex numbers & physics lab
│   │   ├── FinancialCalculator.jsx # Loan, compound interest & tip tools
│   │   ├── FunctionGrapher.jsx     # 2D Cartesian canvas plotter
│   │   ├── HistoryDrawer.jsx       # Calculation tape drawer
│   │   ├── MatrixAlgebra.jsx       # Matrix studio & polynomial solver
│   │   ├── Navbar.jsx              # Navigation, sound & theme switcher
│   │   └── UnitConverter.jsx       # Multi-category unit converter
│   ├── utils/
│   │   └── audio.js          # Web Audio API sound synthesis
│   ├── App.jsx               # Application root state & tape persistence
│   ├── index.css             # Glassmorphic themes & global tokens
│   └── main.jsx              # Vite React entry point
├── test/                     # Automated test suites
│   ├── api.test.js           # API endpoints & SPA route tests
│   ├── integrity.test.js     # Build assets & secret leak scans
│   ├── math.test.js          # Mathematical accuracy & security checks
│   └── smoke.js              # Production server startup & HTTP smoke tests
├── index.html                # HTML entry point
├── package.json              # Dependencies, scripts, and engine requirements
├── package-lock.json         # Audited dependency lockfile
├── render.yaml               # Render Infrastructure-as-Code Blueprint
└── vite.config.js            # Vite configuration with /api development proxy
```

---

## 💻 Prerequisites & Getting Started

### Prerequisites
- **Node.js**: `>=20.0.0` (LTS 20.x, 22.x, or 24.x recommended)
- **npm**: `v10+` or `v11+`

### 1. Clone & Install
```bash
git clone https://github.com/adityakaldhone09/calculator.git
cd calculator
npm ci
```

### 2. Local Development Mode
Run both frontend and backend in concurrent terminal windows:

```bash
# Terminal 1: Launch Backend API Server (runs on http://localhost:5001)
npm run server

# Terminal 2: Launch Vite Dev Server (runs on http://localhost:5173 with /api proxy)
npm run dev
```

Visit `http://localhost:5173` in your browser.

### 3. Production Build & Local Preview
```bash
# Compile React frontend into dist/
npm run build

# Start production server (serves dist/ and /api on port 10000 or $PORT)
npm start
```

Visit `http://localhost:10000` in your browser.

---

## 🧪 Automated Testing & Verification

CalcPulse uses Node.js's native test runner (`node:test`) for zero-dependency, high-speed execution:

```bash
# Run all automated test suites (API, Math, Integrity, and Smoke tests)
npm test

# Run code quality linting via oxlint
npm run lint

# Run dedicated production server startup and HTTP smoke test
node test/smoke.js
```

### Verified Test Coverage:
* `test/api.test.js`: Health endpoint, calculation CRUD, conversion rates, EMI, compound interest, matrices, quadratics, unknown route 404s, and SPA fallback.
* `test/math.test.js`: Mathematical formulas and security injection blocking (`constructor`, `__proto__`, `window`, `eval`).
* `test/integrity.test.js`: Validates `dist/` bundles, component imports, and verifies no committed secrets exist.
* `test/smoke.js`: Boots the server on a simulated port, tests HTTP responses, and terminates cleanly.

---

## ☁️ Production Deployment on Render

### Deploy via Render Blueprint (Recommended)

1. Push your changes to GitHub.
2. In the [Render Dashboard](https://dashboard.render.com), click **New +** -> **Blueprint**.
3. Connect your repository.
4. Render automatically reads [`render.yaml`](file:///Users/adityak/Projects/calculator/render.yaml):
   - **Environment**: Node.js
   - **Build Command**: `npm ci && npm run build`
   - **Start Command**: `npm start`
   - **Health Check Path**: `/api/health`
5. Click **Apply** to deploy.

### Manual Web Service Configuration
If setting up manually in the Render dashboard:
* **Runtime**: `Node`
* **Root Directory**: *(Leave empty)*
* **Build Command**: `npm ci && npm run build`
* **Start Command**: `npm start`
* **Advanced Settings**:
  * **Environment Variables**: `NODE_ENV` = `production`
  * **Health Check Path**: `/api/health`

---

## ❓ Troubleshooting & FAQ

<details>
<summary><b>Why did my Render deploy fail with <code>vite: not found</code>?</b></summary>
<p>
This occurs if the <b>Start Command</b> is accidentally set to <code>npm ci && npm run build</code> instead of <code>npm start</code>. In production containers, <code>NODE_ENV=production</code> causes <code>npm ci</code> to skip <code>devDependencies</code>, pruning Vite. Always ensure the Start Command is set to <code>npm start</code>.
</p>
</details>

<details>
<summary><b>How does calculation tape history persist across deploys?</b></summary>
<p>
Calculation history is stored in an in-memory buffer on the backend and synchronized with browser <code>localStorage</code> on the client. For multi-instance horizontal scaling or permanent multi-year persistence across cold container restarts, attach a managed PostgreSQL or Redis instance.
</p>
</details>

<details>
<summary><b>How do I enable CORS for an external frontend?</b></summary>
<p>
Supply the <code>CORS_ORIGIN</code> environment variable (e.g. <code>CORS_ORIGIN=https://mycalc.com</code>). When unset in production, same-origin requests are permitted by default.
</p>
</details>

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
