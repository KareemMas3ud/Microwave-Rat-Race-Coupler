# 2.4 GHz Microstrip Rat-Race Coupler: Design, Simulation & Fabrication

<p align="center">
  <img src="https://img.shields.io/badge/Operating%20Frequency-2.40%20GHz-0EA5E9?style=for-the-badge" alt="Operating Frequency 2.40 GHz" />
  <img src="https://img.shields.io/badge/EM%20Solver-ANSYS%20HFSS-D97706?style=for-the-badge" alt="ANSYS HFSS" />
  <img src="https://img.shields.io/badge/Substrate-FR4%20(%CE%B5r%3D4.4%2C%201.58%20mm)-10B981?style=for-the-badge" alt="FR4 Substrate" />
  <img src="https://img.shields.io/badge/Validation-VNA%20(0%E2%80%934%20GHz)-6366F1?style=for-the-badge" alt="VNA 0-4 GHz" />
  <img src="https://img.shields.io/badge/BUE%20ECE-Group%206-334155?style=for-the-badge" alt="BUE ECE Group 6" />
</p>

<p align="center">
  <img src="docs/assets/rat-race-coupler-showcase-16x9.png" alt="2.4 GHz Microstrip Rat-Race Coupler Showcase — Fabricated FR4 Prototype, ANSYS HFSS Full-Wave S-Parameters, VNA Sweep & Parametric Layout" width="100%" />
</p>

> End-to-end RF/microwave hardware engineering study of a planar **2.4 GHz 180° hybrid-ring (Rat-Race) coupler** implemented in microstrip technology on **1.58 mm Glass-Epoxy FR4** ($\varepsilon_r = 4.4$, $\tan\delta = 0.02$) — spanning analytical sizing, literature parameter error correction, 3D full-wave electromagnetic modeling in **ANSYS HFSS**, chemical-etching PCB fabrication with four **50 $\Omega$ SMA** launches, and wideband **0–4 GHz Vector Network Analyzer (VNA)** experimental verification.

---

## 1. Project Overview & Engineering Workflow

Hybrid-ring (Rat-Race) couplers are fundamental four-port passive microwave networks used for equal power division/combining and precise $0^\circ / 180^\circ$ phase manipulation in mixers, antenna feed networks, and retrodirective backscatter arrays. This project documents the complete hardware realization workflow carried out by **Group 6** at the Department of Electrical Engineering and Communications, **The British University in Egypt (BUE)**.

```mermaid
flowchart LR
    A["1. Literature Audit<br/>Identify Swapped Dimensions"] --> B["2. Microstrip Sizing<br/>50 Ohm Feeds & 70.7 Ohm Ring"]
    B --> C["3. 3D EM Simulation<br/>ANSYS HFSS DrivenModal<br/>1.5-3.5 GHz Sweep"]
    C --> D["4. PCB Fabrication<br/>FR4 Chemical Etching &<br/>4x 50 Ohm SMA Soldering"]
    D --> E["5. VNA Testing<br/>SOLT Calibrated 0-4 GHz<br/>3-Port Permutations"]
    E --> F["6. Verification & Noise Audit<br/>Sim vs. Hardware Benchmark"]
```

---

## 2. Theoretical Background & Literature Correction

### 2.1 Ideal Hybrid-Ring Scattering Matrix
A conventional Rat-Race coupler consists of four $Z_0 = 50\,\Omega$ ports connected to a closed transmission-line ring of characteristic impedance $Z_{\text{ring}} = \sqrt{2}Z_0 \approx 70.7\,\Omega$ and total electrical circumference $3\lambda_g/2$, partitioned into three $\lambda_g/4$ ($60^\circ$) arcs and one $3\lambda_g/4$ ($180^\circ$) arc. Under lossless, perfectly matched conditions at $f_0$, its scattering matrix is:

$$
[S] = \frac{-j}{\sqrt{2}}
\begin{bmatrix}
0 & 1 & 1 & 0 \\
1 & 0 & 0 & -1 \\
1 & 0 & 0 & 1 \\
0 & -1 & 1 & 0
\end{bmatrix}
$$

*(Indexing aligned to the project's HFSS port assignment: Port 1 = Sum $\Sigma$ port splitting in-phase to Ports 2 & 3 with Port 4 isolated; Port 4 = Difference $\Delta$ port splitting $180^\circ$ out-of-phase to Ports 2 & 3 with Port 1 isolated; symmetrically, Ports 2 and 3 are mutually isolated.)*

Key analytical microstrip sizing equations applied on FR4 ($\varepsilon_r = 4.4$, $h = 1.58\text{ mm}$, $f_0 = 2.40\text{ GHz}$):

$$
\lambda_0 = \frac{c}{f_0} = 125.0\text{ mm}, \qquad
\varepsilon_{\text{eff}} = \frac{\varepsilon_r + 1}{2} + \frac{\varepsilon_r - 1}{2}\left(1 + \frac{12h}{w}\right)^{-1/2}, \qquad
\lambda_g = \frac{\lambda_0}{\sqrt{\varepsilon_{\text{eff}}}}, \qquad
R = \frac{3\lambda_g}{4\pi}
$$

### 2.2 Parameter Audit & Literature Discrepancy Correction
Initial design dimensions were audited against the reference study by Mahalakshmi & Vallikannu (2020) (*Bull. Sci. Res.*, Table 1). Critical evaluation revealed two pairs of transposed typographical values that would render the ring physically invalid and severely mismatched:

| Physical Parameter | Reference Paper (Printed) | Group 6 Corrected Value | Engineering Justification |
| :--- | :---: | :---: | :--- |
| **Inner Ring Radius ($r_1$)** | `17.56 mm` *(typo)* | **`16.46 mm`** | Restored physical geometry ($r_1 < r_2$); mean radius $R = 17.01\text{ mm}$ ($\approx 1.505\,\lambda_g/2\pi$) |
| **Outer Ring Radius ($r_2$)** | `16.46 mm` *(typo)* | **`17.56 mm`** | Establishes ring trace width $w_{\text{ring}} = r_2 - r_1 = 1.10\text{ mm}$ |
| **Feed Line Width ($w_{\text{feed}}$)** | `9.36 mm` *(typo)* | **`3.00 mm`** | Restores $50\,\Omega$ microstrip match ($Z_0 \approx 50.4\,\Omega$ on $1.58\text{ mm}$ FR4; `9.36 mm` causes severe mismatch) |
| **Feed Line Length ($L_{\text{feed}}$)** | `3.00 mm` *(typo)* | **`9.36 mm`** | Provides sufficient feed run and edge clearance for $50\,\Omega$ SMA launch soldering |
| **Substrate Thickness ($h$)** | `1.58 mm` | **`1.58 mm`** | Standard commercial Glass-Epoxy FR4 ($\varepsilon_r = 4.4$, $\tan\delta = 0.02$) |

<p align="center">
  <img src="docs/figures/microstrip-layout-blueprint.png" alt="Exact Parametric Microstrip Geometry Reconstructed from ANSYS HFSS Project.aedt" width="100%" />
</p>

*Figure 1 — Exact planar geometry reconstructed verbatim from [`HFSS File/Project.aedt`](HFSS%20File/Project.aedt), aligned to the top-view simulation and PCB orientation, with microstrip stackup boundaries and corrected literature dimensions.*

---

## 3. Design Specifications & Verified RF Performance

All parameters and quantitative metrics below are verified directly from [`HFSS File/Project.aedt`](HFSS%20File/Project.aedt), [`Report/Microwave Project Report.pdf`](Report/Microwave%20Project%20Report.pdf), exported HFSS S-parameter plots, and SOLT-calibrated VNA sweeps.

| Specification / Metric | Target / Ideal | ANSYS HFSS Simulation | Fabricated Prototype (VNA) |
| :--- | :---: | :---: | :---: |
| **Center Operating Frequency ($f_0$)** | `2.40 GHz` | `2.40 GHz` *(notch @ 2.30–2.32 GHz)* | **`2.40 GHz`** *(notch @ 2.35–2.44 GHz)* |
| **Substrate Material & Dimensions** | FR4 ($\varepsilon_r = 4.4$) | `FR4_epoxy` ($\tan\delta = 0.02$), `51.64 × 50.97 × 1.58 mm` | Chemically etched FR4 (`h = 1.58 mm`), `4 × 50 Ω SMA` |
| **Solver / Measurement Sweep** | — | `DrivenModal`, Interpolating `1.5–3.5 GHz` (`0.1 GHz` step) | SOLT-calibrated 3-port VNA, `0–4 GHz` (`s132`, `s134`, `s142`) |
| **Power Split / Insertion Loss (`|S21|, |S31|`, etc.)** | `−3.01 dB` | **`−3.49 dB`** @ `2.40 GHz` | **`−3.67 to −3.82 dB`** @ `2.40 GHz` |
| **Port Return Loss (`|S11|–|S44|`)** | `< −15 dB` | **`−19.0 to −21.5 dB`** @ `2.40 GHz` *(min `−23.0 dB`)* | **`−14.7 to −14.9 dB`** @ `2.40 GHz` *(min `~−16.2 dB`)* |
| **Port Isolation (`|S14|`, `|S23|`)** | `< −20 dB` | **`−35.8 dB`** (`|S14|`) / **`−36.7 dB`** (`|S23|`) | **`−26.9 to −27.5 dB`** (`|S14|`) / **`−26.7 dB`** (`|S23|`) |
| **Peak Isolation Notch Depth** | — | **`−42.6 dB`** @ `2.30 GHz` (`|S14|`) | **`−29.8 dB`** @ `2.35–2.44 GHz` (`|S23|`) |
| **Hybrid Phase Balance ($\Sigma$ / $\Delta$)** | `0°` / `180°` | **`0°` / `~179.3°`** *(de-embedded within `<0.5°` @ 2.4 GHz)* | Confirmed `0° / 180°` wrapping across `0–4 GHz` |

---

## 4. Electromagnetic Simulation (ANSYS HFSS)

The 3D full-wave model in [`HFSS File/Project.aedt`](HFSS%20File/Project.aedt) simulates the copper rat-race geometry and bottom ground plane (`Perfect E` boundaries) on a lossy `FR4_epoxy` dielectric (`Calculate Lossy Dielectrics = true`) enclosed in a `100 × 100 × 100 mm` air radiation box (`Rad1`). Four `3.00 × 1.58 mm` lumped ports (`50 Ω` renormalized) excite the network with adaptive meshing at `2.40 GHz` (`MaxDeltaS = 0.02`, up to `20` passes).

<p align="center">
  <img src="docs/figures/hfss-s-parameters-magnitude.png" alt="ANSYS HFSS Simulated S-Parameter Magnitude Response from 1.5 to 3.5 GHz" width="100%" />
</p>

*Figure 2 — Full-wave simulated S-parameter magnitude response (1.5–3.5 GHz) verifying equal power division (`−3.49 dB`), strong port matching (`−19.0 to −21.5 dB`), and deep isolation (`−35.8 / −36.7 dB`) at `2.40 GHz`. The slight downward notch shift to ~`2.30–2.32 GHz` reflects microstrip fringing fields and $\varepsilon_{\text{eff}}$ dispersion.*

<p align="center">
  <img src="docs/figures/hfss-phase-response.png" alt="ANSYS HFSS Simulated Angular Phase Response from 1.5 to 3.5 GHz" width="100%" />
</p>

*Figure 3 — Simulated transmission phase response (1.5–3.5 GHz). Accounting for the ~`43.8°` electrical extension of the mitered/bent edge-routing segments on Ports 1 and 3 relative to the straight Ports 2 and 4 confirms the required `0°` in-phase and `180°` out-of-phase hybrid ring relationships at `2.40 GHz`.*

---

## 5. Fabrication & Experimental VNA Validation

### 5.1 Prototype Realization
The verified HFSS planar layout was transferred onto a `1.58 mm` Glass-Epoxy FR4 copper-clad laminate via standard chemical etching and fitted with four edge-launched `50 Ω` SMA connectors for RF instrumentation interfacing.

<p align="center">
  <img src="docs/figures/hfss-em-model-and-prototype.png" alt="Side-by-Side Comparison of ANSYS HFSS 3D EM Model and Fabricated FR4 Rat-Race Coupler Prototype" width="100%" />
</p>

*Figure 4 — 1-to-1 physical realization comparing the ANSYS HFSS top-view electromagnetic model (left) and the chemically etched FR4 prototype populated with four `50 Ω` SMA connectors (right).*

<details>
<summary>View standalone high-resolution hardware photograph (1954 × 2062 px)</summary>
<br />
<p align="center">
  <img src="docs/figures/fabricated-prototype.png" alt="High-Resolution Photograph of Fabricated 2.4 GHz Microstrip Rat-Race Coupler on FR4 with 4 SMA Connectors" width="62%" />
</p>
</details>

### 5.2 Wideband VNA Measurements (0–4 GHz)
Experimental S-parameters were acquired using a **SOLT-calibrated** Vector Network Analyzer across `0–4 GHz` over three 3-port connection permutations (`s132`, `s134`, `s142`) with the fourth coupler port terminated in a `50 Ω` matched load.

<p align="center">
  <img src="docs/figures/vna-s-parameters-magnitude.png" alt="Measured VNA S-Parameter Magnitude Response across 0 to 4 GHz for Three Port Permutations" width="100%" />
</p>

*Figure 5 — Measured VNA magnitude S-parameters (0–4 GHz) across all three 3-port excitation sets. Isolation notches align tightly on `2.40 GHz` (`−26.7 to −27.5 dB`, peaking at `−29.8 dB`), with balanced coupled transmission of `−3.67 to −3.82 dB`.*

<p align="center">
  <img src="docs/figures/vna-phase-response.png" alt="Measured VNA Angular Phase Response across 0 to 4 GHz" width="100%" />
</p>

*Figure 6 — Measured VNA angular phase sweeps (`−180°` to `+180°`, `0–4 GHz`) verifying linear guided phase delay and hybrid phase relationships across the fabricated microstrip ring.*

---

## 6. Simulation vs. Hardware Benchmark & Practical Loss Analysis

<p align="center">
  <img src="docs/figures/sim-vs-vna-summary.png" alt="Quantitative Benchmark Comparing ANSYS HFSS Simulation vs. VNA Prototype Measurements at 2.40 GHz" width="100%" />
</p>

*Figure 7 — Direct `2.40 GHz` performance comparison between ideal lossless theory, ANSYS HFSS full-wave simulation, and VNA prototype measurements.*

Close agreement in resonant center frequency (`2.40 GHz`) and equal power division (`ΔIL ≈ 0.25 dB` between HFSS and VNA) validates the design. Minor ripple and attenuation differences observed on the VNA traces arise from three well-understood RF hardware effects:

1. **SMA Connector Impedance Discontinuity:** Manual soldering of the coaxial SMA center pins and ground tabs onto the `3.00 mm` planar pads introduces localized parasitic shunt capacitance and series inductance, generating slight standing-wave ripples across the `0–4 GHz` sweep.
2. **Measurement Environment & SOLT Calibration:** High-frequency VNA traces are sensitive to RF coaxial cable flexing and small residual imperfections in the Short-Open-Load-Through (SOLT) reference plane calibration.
3. **FR4 Substrate Dielectric Losses:** Commercial Glass-Epoxy FR4 exhibits a relatively high loss tangent ($\tan\delta \approx 0.02$) at `2.4 GHz`, contributing to the measured excess insertion loss (`−3.67 to −3.82 dB` vs. `−3.01 dB` ideal lossless split) alongside copper surface roughness and conductor losses.

---

## 7. Repository Structure

```text
Microwave-Rat-Race-Coupler/
├── HFSS File/
│   └── Project.aedt                                 # ANSYS HFSS 3D EM model (DrivenModal, 1.5–3.5 GHz)
├── Paper/
│   └── Design of Rat-Race based Retrodirective      # Reference publication (Mahalakshmi & Vallikannu, 2020)
│       Arrays for Backscatter Communications.pdf
├── Report/
│   ├── Microwave Project Report.pdf                 # Full Group 6 academic technical report (12 pages)
│   ├── Microwave Project Report.docx                # Editable report manuscript
│   └── Pics/                                        # Raw exported HFSS plots, VNA screenshots & prototype photo
├── docs/
│   ├── assets/
│   │   └── rat-race-coupler-showcase-16x9.png       # 1920×1080 (16:9) portfolio showcase banner
│   └── figures/
│       ├── microstrip-layout-blueprint.png          # Exact CAD geometry, stackup & literature correction table
│       ├── hfss-em-model-and-prototype.png          # HFSS 3D model vs. fabricated FR4 hardware comparison
│       ├── fabricated-prototype.png                 # Curated full-resolution hardware prototype photo
│       ├── hfss-s-parameters-magnitude.png          # Annotated ANSYS HFSS S-parameter magnitude plot
│       ├── hfss-phase-response.png                  # Annotated ANSYS HFSS angular phase plot
│       ├── vna-s-parameters-magnitude.png           # 3-panel VNA magnitude sweep (0–4 GHz)
│       ├── vna-phase-response.png                   # 3-panel VNA phase sweep (0–4 GHz)
│       └── sim-vs-vna-summary.png                   # Quantitative 2.40 GHz HFSS vs. VNA benchmark
├── .gitignore
└── README.md
```

---

## 8. Credits, Supervision & Reference

### Project Team — Group 6
- **Kareem Mohammed** (`238253`)
- **Rawan Essam** (`235067`)
- **Mahmoud Tarek** (`229210`)
- **Rawan Walaa** (`209673`)

### Academic Supervision
- **Prof. Hani Ghali**
- **TA Malak Ibrahim**
- *Department of Electrical Engineering and Communications, The British University in Egypt (BUE).*

### Reference
- P. Mahalakshmi and A. L. Vallikannu, *"Design of Rat-Race based Retrodirective Arrays for Backscatter Communications,"* **Bulletin of Scientific Research**, Vol. 2, Iss. 2, pp. 8–13, 2020. DOI: [10.34256/bsr2022](https://doi.org/10.34256/bsr2022).
