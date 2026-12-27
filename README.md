<div align="center">

<img src="app-icon.png" alt="ChemoStat ELV Studio Icon" width="112" height="112" />

# ChemoStat ELV Studio v2.0

**Interactive Bifurcation Analysis & Dynamical Systems Studio for the Extended Lotka–Volterra Chemostat Model**

[![Version](https://img.shields.io/badge/version-2.0.0-007aff?style=flat-square)](#download--installation)
[![macOS](https://img.shields.io/badge/macOS-Universal%20(arm64%20%2B%20x86__64)-5856d6?style=flat-square)](#macos-universal)
[![Windows](https://img.shields.io/badge/Windows-x64%20Portable%20%2B%20Installer-0d9488?style=flat-square)](#windows-x64)
[![Math Rendering](https://img.shields.io/badge/math-Offline%20KaTeX-10b981?style=flat-square)](#key-features)
[![Zero Dependencies](https://img.shields.io/badge/runtime-100%25%20Offline%20Standalone-f59e0b?style=flat-square)](#download--installation)

</div>

---

## Overview & Research Context

**ChemoStat ELV Studio** is a lightweight, 100% offline desktop application for **macOS (Apple Silicon & Intel)** and **Windows (x64)** built to investigate, visualize, and extend the dynamical and bifurcation analysis of a two-species microbial chemostat system with simultaneous **competition and cross-feeding mutualism**.

It is based on the Master's research thesis and paper:

- **Muhammad Shamsul Naim Bin Mohd Sukri & Mohd Hafiz Bin Mohd**, *"Bifurcation Analysis of Chemostat System Using an Extended Lotka-Volterra Model"*, School of Mathematical Sciences, Universiti Sains Malaysia (USM), Penang, Malaysia.
- **S. Vet, S. de Buyl, K. Faust, J. Danckaert, D. Gonze, & L. Gelens (2018)**, *"Bistability in a system of two species interacting through mutualism as well as competition"*, *PLOS ONE* 13(6): e0197462 (`pone.0197462`).

Traditional numerical continuation packages (such as XPPAUT/AUTO) follow algebraic equilibrium branches seamlessly across zero into **biologically impossible negative populations** ($x < 0$ or $y < 0$), which can introduce spurious Hopf points, limit cycles, and misclassified bistability regions. **ChemoStat ELV Studio** solves the exact quartic equilibrium system, enforces strict biological positivity ($x \ge 0, y \ge 0$) by default (with an optional *XPPAUT Mode* toggle for side-by-side comparison), and produces crisp, scalable, publication-ready vector figures.

---

## Mathematical Model

Starting from the 5-dimensional nonlinear Monod chemostat system describing two species ($X_1, X_2$) competing for a shared carbon substrate ($S_0$) while cross-feeding metabolites ($S_1, S_2$), the reduced 2-dimensional **Extended Lotka–Volterra (ELV)** model (with $X_1 \equiv x$, $X_2 \equiv y$) is:

$$
\begin{aligned}
\frac{dx}{dt} &= \Bigl(r_1\bigl(a_1 - b_{11} x + b_{12} y - c_1 y^2\bigr) - d\Bigr) x, \\[6pt]
\frac{dy}{dt} &= \Bigl(r_2\bigl(a_2 - b_{22} y + b_{21} x - c_2 x^2\bigr) - d\Bigr) y.
\end{aligned}
$$

Unlike classical Lotka–Volterra equations with linear nullclines, the negative quadratic terms $-c_1 y^2$ and $-c_2 x^2$ bend the nullclines into **intersecting parabolas**, allowing extinction, single-species exclusion, coexistence, bistability, and spontaneous symmetry-breaking tristability.

### Parameter Reference (Table 2 Baseline)

| Parameter | Ecological Meaning | Default / Baseline |
| :---: | :--- | :---: |
| $r_1, r_2$ | Intrinsic growth rate scaling of species $x$ and $y$ | Varied (e.g. `0.027`, `0.05`) |
| $a_1, a_2$ | Input nutrient concentration ($\tilde{S}_0 \tilde{S}_j$) | `50` |
| $b_{11}, b_{22}$ | Intraspecific competition / self-inhibition | Varied (e.g. `5`, `10`) |
| $b_{12}, b_{21}$ | Cross-feeding mutualistic strength | `10` |
| $c_1, c_2$ | Quadratic interspecific competition | `0.2` |
| $d$ | Chemostat flow / dilution (washout) rate | `2` |

---

## Key Features

The studio organizes every stage of the research workflow into **9 integrated modules** paired with a live **Parameters & Presets** inspector on the right:

1. **Model Description & Ecology** — Clean vector schematics of the 3-vessel chemostat ($N \to C \to O$) and competition–mutualism nutrient network ($S_0, S_1, S_2$), governing equations, Table 1 (dimensions), and Table 2 (parameter baselines) rendered in textbook typography via **offline KaTeX**.
2. **Step-by-Step ELV Derivation (`pone.0197462`)** — A beginner-friendly, zero-skipped-steps walkthrough of the entire 3-stage reduction from the 5D Monod chemostat to the 2D ELV model: conservation variables $P_i(t) \to \tilde{S}_i$ solved via separation of variables, physical feasibility cone inequalities, Maclaurin/Taylor expansion of the Monod function with an inline visual diagram, all 4 limiting regimes, $K' = 100K$ steady-state invariance scaling, full $3 \times 3$ polynomial expansion, and a worked numerical check mapping directly to Table 2.
3. **Local Stability & Bendixson–Dulac Analysis** — Exact quartic polynomial equilibrium solver, live symbolic and numerically evaluated Jacobian $J(x^*, y^*)$, trace $\tau$, determinant $\Delta$, eigenvalues $\lambda_{1,2}$, Routh–Hurwitz verification, analytical **Bendixson–Dulac** non-existence proof for biological limit cycles when $r_1 b_{11}, r_2 b_{22} > 0$, and one-click **Copy LaTeX Table** (`.tex`) export.
4. **Time Series Simulation & Analysis** — Interactive initial conditions $(x_0, y_0)$, custom **X/Y axis min–max** bounds, equilibrium asymptotes, total biomass $x(t)+y(t)$, multi-initial-condition overlay, and **CSV** export.
5. **Phase Plane Portrait, Basins & Separatrix** — Normalized vector direction field, parabolic $x$- and $y$-nullclines, color-coded equilibria with coordinate callouts, **click-anywhere to launch custom trajectories**, exact saddle **Separatrix** (stable manifold), and quantitative **Basin of Attraction & Ecological Resilience (%)** shading.
6. **Co-Dimension 1 Bifurcation Analysis** — Sweep any of the 11 individual parameters **plus 5 coupled symmetric pairs** ($r_1=r_2$, $b_{11}=b_{22}$, $b_{12}=b_{21}$, $c_1=c_2$, $a_1=a_2$). Automatically detects and labels Transcritical ($BP$), Saddle-Node ($LP$), and Hopf ($HB$) points, displays regime intervals, supports **Quasistatic Hysteresis Loop** overlays, **XPPAUT Mode** comparison ($x,y < 0$), and click-to-set parameter inspection.
7. **Co-Dimension 2 Parameter Space Analysis** — Map joint effects of **any pair of parameters** $(p_1, p_2)$ with crisp Marching Squares bifurcation curves ($BP, LP, HB$), selectable grid resolution up to **Publication (`220²`)**, automatic **Regime Area (%)** breakdown, and **click-to-inspect** jump buttons straight to Phase Plane, Time Series, or Eigenvalues.
8. **Research Lab (5D vs. 2D Validator & Report)** — Side-by-side simulation of the full **5D Monod Chemostat (Eq. 1)**, **2D Full Quadratic Model (Eq. 13)**, and **2D ELV Model (Eq. 15)** with an interactive $K'/K$ rescaling slider ($1\times$–$100\times$) verifying steady-state invariance, plus one-click **Export Research Report (`.md`)**.
9. **Extended Research Suite *(New in v2.0)*** — Six mathematically verified continuation experiments with **1-click launch buttons** directly into the right simulation tabs and parameter bounds, plus **Export Plan (`.md`)**.

### Live Right-Hand Inspector & Publication Figure Studio
- **11 Live Sliders + Numeric Inputs** — Adjust any parameter in real time and watch equilibrium tables, phase portraits, and bifurcation diagrams update immediately.
- **Research Focus (1–4)** — Quick-load buttons for the 4 core dynamical regimes: *Extinction (Low Growth)*, *Stable Coexistence*, *Bistability*, and *High Coexistence*.
- **Bifurcation Quick Selectors** — Dedicated Co-Dim 1 and Co-Dim 2 parameter pickers ordered cleanly from growth rates ($r_1, r_2$) through intraspecific competition ($b_{11}, b_{22}$), mutualism ($b_{12}, b_{21}$), interspecific competition ($c_1, c_2$), input nutrients ($a_1, a_2$), down to flow/dilution rate ($d$).
- **Publication-Ready Export & Scaling** — Explicit X/Y axis `min–max` bounds, live zoom & font scale sliders, **4 color palettes** (*Modern Scientific*, *Journal Print Nature/PLOS*, *Colorblind-Safe Okabe–Ito*, *Classic USM Paper*), **Light / Dark macOS theme**, infinite-resolution **SVG**, **150 / 300 / 600 DPI PNG**, and clean **Print / Save as PDF** (`⌘P` / `Ctrl+P`).

---

## Screenshots

| Model Description & Chemostat Schematics | Step-by-Step ELV Derivation (Offline KaTeX) |
| :---: | :---: |
| ![Model Description](01-model-description.png) | ![ELV Derivation](02-derivation-taylor.png) |
| *Interactive 3-vessel chemostat diagram, interaction network, and governing equations.* | *Plain-English breakdown of 5D → 2D elimination, Monod Taylor expansion, and parabolic nullclines.* |

| Phase Plane: Tristability, Basins & Separatrix | Co-Dimension 1 Bifurcation + Hysteresis Loop |
| :---: | :---: |
| ![Phase Plane Tristability](03-phase-plane-tristability.png) | ![Co-Dimension 1 Bifurcation](04-codim1-bifurcation.png) |
| *Three simultaneous biological attractors at $r_1=r_2=0.032, b_{11}=b_{22}=6, b_{12}=b_{21}=20, c_1=c_2=0.55$.* | *Fig. 9 parameter sweep showing $LP_1$, $BP_1$, $BP_2$, stability branches, and hysteresis overlay.* |

| Co-Dimension 2 Parameter Space (`220²` Grid) | Extended Research Suite (Tab 9 — New in v2.0) |
| :---: | :---: |
| ![Co-Dimension 2 Parameter Space](05-codim2-parameter-space.png) | ![Extended Research Suite](06-extended-research.png) |
| *Joint effect of growth rate $r_1$ and mutualism $b_{12}$ partitioning the plane into 5 distinct regimes.* | *Six verified thesis & journal continuation experiments with 1-click launchers.* |

---

## Scientific Highlights & v2.0 Research Extensions

The **Extended Research** tab packages **6 verified experiments** designed to complete the Master's investigation and support journal submission:

| # | Experiment | Axes Explored | Key Verified Findings |
| :---: | :--- | :--- | :--- |
| **1** | **Mutualism vs. Interspecific Competition** | $(b_{12}=b_{21},\ c_1=c_2)$ | **1A** ($r=0.032, b_{\text{intra}}=6$): Extinction `49.2%`, Bistability $(0,0)/(x,y)$ `43.6%`, and **biological Tristability** `7.2%` via spontaneous symmetry breaking (3 attractors: $(0,0)$, $(19.14, 28.14)$, $(28.14, 19.14)$ at $b_{\text{mut}}=20, c=0.55$). **1B** ($r=0.045, b_{\text{intra}}=5$): true biological **Coexistence–Coexistence Bistability** `28.2%`. |
| **2** | **Asymmetric Mutualism & Cheater Collapse** | $(b_{12},\ b_{21})$ & $b_{21}$ sweep | Reveals critical saddle-node tipping point ($LP_1$) and **hysteresis collapse** to extinction when one species cheats (low $b_{21}$) while exploiting high mutualistic return ($b_{12}=14$). |
| **3** | **Bioreactor Operational Control** | $(a_1=a_2,\ d)$ & $d$ sweep | Maps pump-controlled parameters into Safe Coexistence (`31.5%`), Washout-Risk Bistability (`26.9%`), and Total Washout (`41.6%`). |
| **4** | **Bridging Growth Rate with $b_{12}$ & $c_1$** | $(r_1, b_{12})$ & $(r_1, c_1)$ | Extends the thesis slice ($r_2=0.027, b_{11}=b_{22}=5$) into **5 distinct regimes** in $(r_1, b_{12})$ and **4 regimes** in $(r_1, c_1)$. |
| **5** | **Corrected Biological Maps & Bendixson–Dulac** | $(r_1, r_2)$ & $(r_1, b_{22})$ | Pure positive-quadrant ($x, y \ge 0$) reproductions of Figs. 8–12 removing negative-density XPPAUT artifacts, backed by the Bendixson–Dulac proof: $\frac{\partial}{\partial x}(\frac{\dot{x}}{xy}) + \frac{\partial}{\partial y}(\frac{\dot{y}}{xy}) = -\frac{r_1 b_{11}}{y} - \frac{r_2 b_{22}}{x} < 0$. |
| **6** | **5D Reduction Validation & Basin Resilience** | $K'/K = 1\times \to 100\times$ | Confirms exact convergence (`0.000` steady-state discrepancy at $K'=100K$) between 5D Monod, 2D Full Quadratic, and 2D ELV models, plus quantitative basin-stability percentages. |

---

## Download & Installation

Prebuilt standalone binaries are included in this repository:

### macOS (Universal)
- **`ChemoStatELVStudio-v2.0-macOS-Universal.dmg`** (`1.9 MB`) — Open the disk image and drag **ChemoStat ELV Studio v2.app** into **Applications**.
- **`ChemoStat ELV Studio v2.app`** — Native Cocoa + `WKWebView` Universal binary (`arm64` + `x86_64`), compatible with macOS 11.0 Big Sur and later.
- *Note for ad-hoc signed builds:* If Gatekeeper warns that the app is from an unidentified developer, **right-click → Open** once, or run:
  ```bash
  xattr -cr "/Applications/ChemoStat ELV Studio v2.app"
  ```

### Windows (x64)
- **`ChemoStatELVStudio-v2.0-Windows-x64.exe`** (`1.2 MB`) — Single-file portable PE32+ executable with all web assets and offline KaTeX fonts embedded. No installation required; double-click to run on Windows 10/11 (launches in a dedicated standalone Microsoft Edge/Chrome app window using a strictly local `127.0.0.1` ephemeral port).
- **`ChemoStatELVStudio-v2.0-Windows-x64-Setup.exe`** (`974 KB`) — NSIS installer that creates Start Menu entries, a Desktop shortcut, and an uninstaller.

---

## Project Structure

```text
ChemoStatELVStudio/
├── assets/
│   ├── make_icon.swift          # Vector CoreGraphics icon generator
│   ├── icon_1024.png            # Master 1024×1024 app icon
│   ├── AppIcon.icns             # macOS icon bundle
│   └── AppIcon.ico              # Windows multi-size icon
├── docs/
│   └── screenshots/             # README gallery screenshots & app icon
├── macos/
│   ├── main.m                   # Native Cocoa + WKWebView Universal wrapper
│   └── Info.plist               # macOS bundle metadata (v2.0.0)
├── web/
│   ├── index.html               # 9-tab application shell
│   ├── css/macos-ui.css         # Modern macOS Sequoia light/dark & print styles
│   ├── js/
│   │   ├── math-engine.js       # Exact quartic solver, RK4, Codim-1/2, 5D ODEs, 6 experiments
│   │   ├── plot-studio.js       # Publication-quality SVG renderer & PNG/SVG exporter
│   │   ├── content-math.js      # Offline KaTeX Model Description & Derivation guide
│   │   └── app.js               # Interactive UI controller & deep-link support
│   └── vendor/katex/            # Slimmed offline KaTeX v0.16.11 JS/CSS/WOFF2 fonts
├── windows/
│   ├── main.cpp                 # Single-file Win32 HTTP server & app-window launcher
│   ├── pack_assets.py           # Embeds web/ assets into C++ header
│   ├── resource.rc              # Windows icon & version metadata (v2.0.0.0)
│   └── installer.nsi            # NSIS installer script
└── dist/                        # Built macOS & Windows v2.0 executables and installers
```

---

## Building from Source

### macOS Universal (`arm64` + `x86_64`)
Requires Xcode Command Line Tools (`clang`, `lipo`, `codesign`, `hdiutil`):

```bash
clang -arch arm64  -mmacosx-version-min=11.0 -O2 -fobjc-arc -framework Cocoa -framework WebKit macos/main.m -o macos/bin_arm64
clang -arch x86_64 -mmacosx-version-min=11.0 -O2 -fobjc-arc -framework Cocoa -framework WebKit macos/main.m -o macos/bin_x86_64
lipo -create macos/bin_arm64 macos/bin_x86_64 -output macos/ChemoStatELVStudio
rm -f macos/bin_arm64 macos/bin_x86_64

APP="dist/ChemoStat ELV Studio v2.app"
rm -rf "$APP" && mkdir -p "$APP/Contents/MacOS" "$APP/Contents/Resources"
cp macos/ChemoStatELVStudio "$APP/Contents/MacOS/ChemoStatELVStudio"
chmod +x "$APP/Contents/MacOS/ChemoStatELVStudio"
cp macos/Info.plist "$APP/Contents/Info.plist"
cp assets/AppIcon.icns "$APP/Contents/Resources/AppIcon.icns"
cp -R web "$APP/Contents/Resources/web"
codesign --force --deep --sign - "$APP"

rm -rf dist/dmg_stage dist/ChemoStatELVStudio-v2.0-macOS-Universal.dmg
mkdir -p dist/dmg_stage && cp -R "$APP" dist/dmg_stage/ && ln -s /Applications dist/dmg_stage/Applications
hdiutil create -volname "ChemoStat ELV Studio v2.0" -srcfolder dist/dmg_stage -ov -format UDZO dist/ChemoStatELVStudio-v2.0-macOS-Universal.dmg
rm -rf dist/dmg_stage
```

### Windows x64 (Cross-Compiled on macOS or Linux)
Requires `mingw-w64` (`x86_64-w64-mingw32-g++`, `windres`, `strip`), `python3`, and `makensis`:

```bash
python3 windows/pack_assets.py
x86_64-w64-mingw32-windres windows/resource.rc -O coff -o windows/resource.res
x86_64-w64-mingw32-g++ -std=c++17 -O2 -mwindows -static -static-libgcc -static-libstdc++ \
  windows/main.cpp windows/resource.res \
  -o dist/ChemoStatELVStudio-v2.0-Windows-x64.exe -lws2_32 -lshell32 -luser32 -lole32
x86_64-w64-mingw32-strip dist/ChemoStatELVStudio-v2.0-Windows-x64.exe
makensis -V2 windows/installer.nsi
```

---

## Citation & References

If you use **ChemoStat ELV Studio** in your thesis, presentation, or publication, please cite:

```bibtex
@software{chemostat_elv_studio_v2,
  author  = {Sukri, Muhammad Shamsul Naim Bin Mohd and Mohd, Mohd Hafiz Bin},
  title   = {ChemoStat ELV Studio v2.0: Interactive Bifurcation Analysis Studio for the Extended Lotka-Volterra Chemostat Model},
  year    = {2026},
  version = {2.0.0},
  institution = {School of Mathematical Sciences, Universiti Sains Malaysia}
}
```

### Key Literature
1. Vet, S., de Buyl, S., Faust, K., Danckaert, J., Gonze, D., & Gelens, L. (2018). Bistability in a system of two species interacting through mutualism as well as competition. *PLOS ONE*, 13(6), e0197462. https://doi.org/10.1371/journal.pone.0197462
2. Smith, H. L., & Waltman, P. (1995). *The Theory of the Chemostat: Dynamics of Microbial Competition*. Cambridge University Press.
3. Aliyu, M. B., & Mohd, M. H. (2021). Repeated introduction of mutualism and competition shapes biodiversity. *Ecological Modelling*, 452, 109595.

---

<div align="center">
  <sub>Developed for Master's research at the School of Mathematical Sciences, Universiti Sains Malaysia (USM).</sub>
</div>
