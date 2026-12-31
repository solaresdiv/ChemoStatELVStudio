<img width="2172" height="724" alt="ChemoStatELVStudio-banner" src="https://github.com/user-attachments/assets/1882ad40-b563-48a8-9cd3-28ddb666aabc" />
<div align="center">

<img src="assets/app-icon.png" alt="ChemoStat ELV Studio" width="120" />

# ChemoStat ELV Studio — Version 2.0

**Interactive Bifurcation Analysis & Dynamical Systems Studio**  
**for the Extended Lotka–Volterra Chemostat Model**

![Version](https://img.shields.io/badge/version-2.0.0-007aff?style=flat-square) ![macOS](https://img.shields.io/badge/macOS-Universal-5856d6?style=flat-square) ![Windows](https://img.shields.io/badge/Windows-x64-0d9488?style=flat-square) ![Offline](https://img.shields.io/badge/runtime-100%25%20offline-10b981?style=flat-square)

Explore chemostat dynamics, bifurcations and biological stability in one desktop studio.

**[Download macOS (.dmg)](https://github.com/solaresdiv/ChemoStatELVStudio/raw/refs/heads/main/ChemoStatELVStudio-v2.0-macOS-Universal.dmg)** · **[Windows Setup (.exe)](https://github.com/solaresdiv/ChemoStatELVStudio/raw/refs/heads/main/ChemoStatELVStudio-v2.0-Windows-x64-Setup.exe)** · **[Windows Portable (.exe)](https://github.com/solaresdiv/ChemoStatELVStudio/raw/refs/heads/main/ChemoStatELVStudio-v2.0-Windows-x64.exe)** · **[Website](https://solaresdiv.github.io/ChemoStatELVStudio/)**

</div>

---

## About the Application

**ChemoStat ELV Studio** is an offline desktop application for exploring the dynamics of a two-species microbial chemostat with competition and cross-feeding mutualism. It brings model explanations, simulations, equilibrium analysis and bifurcation diagrams together for research and teaching.

The application uses the Extended Lotka–Volterra (ELV) model derived from a five-dimensional Monod chemostat system. Biological positivity is enforced by default; an optional XPPAUT comparison mode also shows negative-population branches.

The project is based on the research of **Muhammad Shamsul Naim Bin Mohd Sukri and Mohd Hafiz Bin Mohd**, School of Mathematical Sciences, Universiti Sains Malaysia, and builds on the model described by Vet and colleagues (2018).

## Screenshot Gallery & Main Features

### 1. Model Description & Chemostat Ecology

Explore the three-vessel chemostat, nutrient interaction network, governing equations and parameter tables. Mathematical notation is rendered with offline KaTeX.

![Model description and chemostat schematics](assets/01-model-description.png)

### 2. Step-by-Step ELV Derivation

Follow the reduction from the five-dimensional Monod chemostat model to the two-dimensional ELV model, including conservation variables, Taylor expansion and parameter baselines.

![Step-by-step derivation of the ELV model](assets/02-derivation-taylor.png)

### 3. Phase Plane, Basins & Separatrix

Visualise nullclines, equilibria, trajectories, basins of attraction and the saddle separatrix. Click on the phase plane to launch a trajectory from a chosen initial condition.

![Phase plane with tristability, basins and separatrix](assets/03-phase-plane-tristability.png)

### 4. Co-Dimension 1 Bifurcation Analysis

Sweep individual or coupled parameters to inspect equilibrium branches and detected transcritical, saddle-node and Hopf points. The view includes a hysteresis overlay and optional XPPAUT comparison mode.

![Co-dimension 1 bifurcation analysis](assets/04-codim1-bifurcation.png)

### 5. Co-Dimension 2 Parameter Space

Explore pairs of parameters using bifurcation curves and regime maps, with publication-resolution grids and click-to-inspect navigation to other analysis views.

![Co-dimension 2 parameter space analysis](assets/05-codim2-parameter-space.png)

### 6. Extended Research Suite — New in v2.0

Launch six prepared research experiments covering mutualism, competition, operational control, biological maps, model reduction and basin resilience. Export a research plan in Markdown.

![Extended research suite](assets/06-extended-research.png)

### More Research Tools

- **Local stability:** quartic equilibrium solver, Jacobian, eigenvalues, Routh–Hurwitz checks and Bendixson–Dulac analysis.
- **Time series:** adjustable initial conditions, equilibrium asymptotes, multiple trajectories and CSV export.
- **Research Lab:** compare the 5D Monod, 2D quadratic and 2D ELV models, and export a research report.
- **Live parameter inspector:** 11 sliders and numeric inputs, research presets and quick selectors.
- **Publication figure studio:** export SVG and PNG at 150, 300 or 600 DPI, print to PDF, adjust axes and choose from four palettes.

## System Requirements & Downloads

| Platform | Requirements | Download |
| --- | --- | --- |
| macOS | macOS 11 Big Sur or later; Apple Silicon or Intel | [Universal disk image (.dmg)](https://github.com/solaresdiv/ChemoStatELVStudio/raw/refs/heads/main/ChemoStatELVStudio-v2.0-macOS-Universal.dmg) · 1.9 MB |
| Windows | Windows 10 or 11, 64-bit | [Windows Setup (.exe)](https://github.com/solaresdiv/ChemoStatELVStudio/raw/refs/heads/main/ChemoStatELVStudio-v2.0-Windows-x64-Setup.exe) · 974 KB |
| Windows portable | Windows 10 or 11, 64-bit; Microsoft Edge or Chrome | [Portable application (.exe)](https://github.com/solaresdiv/ChemoStatELVStudio/raw/refs/heads/main/ChemoStatELVStudio-v2.0-Windows-x64.exe) · 1.2 MB |

The application is standalone and runs offline. The Windows portable version opens in a dedicated browser app window using a local connection on the computer.

## Installation Guide

### macOS (Apple Silicon & Intel)

1. Download the [Universal `.dmg` file](https://github.com/solaresdiv/ChemoStatELVStudio/raw/refs/heads/main/ChemoStatELVStudio-v2.0-macOS-Universal.dmg).
2. Open the disk image and drag **ChemoStat ELV Studio v2.app** into **Applications**.
3. Open the application from Applications. This build is ad-hoc signed; macOS may warn that the developer cannot be verified. If you trust the file and wish to proceed, use the relevant option in **System Settings → Privacy & Security**.

### Windows 10 / 11 (64-bit)

1. Download [Windows Setup](https://github.com/solaresdiv/ChemoStatELVStudio/raw/refs/heads/main/ChemoStatELVStudio-v2.0-Windows-x64-Setup.exe) and follow the installation prompts. The installer adds Start Menu and desktop shortcuts and an uninstaller.
2. Alternatively, download the [portable `.exe`](https://github.com/solaresdiv/ChemoStatELVStudio/raw/refs/heads/main/ChemoStatELVStudio-v2.0-Windows-x64.exe) and run it without installing. It uses Microsoft Edge or Chrome for its application window.

## Citation & References

If you use the studio in a thesis, presentation or publication, please cite:

```bibtex
@software{chemostat_elv_studio_v2,
  author = {Sukri, Muhammad Shamsul Naim Bin Mohd and Mohd, Mohd Hafiz Bin},
  title = {ChemoStat ELV Studio v2.0: Interactive Bifurcation Analysis Studio for the Extended Lotka-Volterra Chemostat Model},
  year = {2026},
  version = {2.0.0},
  institution = {School of Mathematical Sciences, Universiti Sains Malaysia}
}
```

Vet, S., de Buyl, S., Faust, K., Danckaert, J., Gonze, D., & Gelens, L. (2018). Bistability in a system of two species interacting through mutualism as well as competition. *PLOS ONE*, 13(6), e0197462. [doi:10.1371/journal.pone.0197462](https://doi.org/10.1371/journal.pone.0197462)

---

<div align="center"><sub>Developed for Master's research at the School of Mathematical Sciences, Universiti Sains Malaysia (USM).</sub></div>
