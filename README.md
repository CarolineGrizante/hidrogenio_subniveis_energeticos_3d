<div align="center">

<h1> Hydrogen Orbitals 3D · Computer Graphics </h1>

<p>
  <strong>Interactive 3D visualization and computational simulation of the wave function $\psi_{n,l,m}(r, \theta, \phi)$ and probability density $\vert{}\psi\vert{}^2$ of the hydrogen atom.</strong>
</p>

<p>
  <a href="README.pt-BR.md">🇧🇷 Read in Portuguese</a>
</p>

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-WebGL_3D-black?style=for-the-badge&logo=three.js&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-Single_File-orange?style=for-the-badge&logo=html5&logoColor=white)

</div>

---

## About the Project

**Hydrogen Orbitals · 3D Explorer** is a didactic tool designed to turn abstract quantum mechanics equations into intuitive, real-time manipulable visual representations.

The repository features **two complementary approaches**:
1. **Web Version (`Subniveis_Hidrogenio.html`):** A self-contained application built with **Three.js (WebGL)**, running directly in the browser with volumetric/point-cloud rendering, orbital camera controls, and instant switching between quantum states.
2. **Python Version (`vizualizador_hidrogenio.py`):** A scientific script for generating 3D isosurface meshes, cross-sections, and numerical analysis of wave functions in a desktop environment.

---

## Visual Demonstration

### 1. Interactive Web Version (`Subniveis_Hidrogenio.html`)

The web interface lets you explore orbitals directly in the browser with real-time volumetric rendering, resolution controls, and color customization.

#### Home Page · Ground State Orbital ($1s$)
![Web Home Page](Imagens/VersãoWeb_PaginaInicial.png)
> Visualization of the ground state ($n=1, l=0, m=0$) with radial node metrics, spatial scale in Bohr radii ($a_0$), and browser processing time.

<br>

#### Exploring Complex Orbitals ($4d, m=+1$)
![4d Orbital](Imagens/VersãoWeb_Exemplo1.png)
> Representation of the four-lobed electron cloud, visually distinguishing the positive (red) and negative (blue) phases of the wave function.

<br>

#### Resolution and Threshold Control ($4d, m=+2$)
![Resolution Adjustment](Imagens/VersãoWeb_Exemplo2.png)
> Increased point density ($64^3$) and isosurface threshold adjustment to highlight the internal geometry of the lobes.

<br>

#### Phase and Color Customization ($3p, m=-1$)
![Color Customization](Imagens/VersãoWeb_InteracaoUsuario.png)
> Real-time RGB picker to change the colors of the wave function phases and automatic camera rotation controls.

---

### 2. Scientific Python Version (`vizualizador_hidrogenio.py`)

The Python script focuses on generating high-resolution meshes (*Marching Cubes* algorithm) and analyzing the internal structure of orbitals, displaying performance metrics in the terminal.

#### Parameter Input and Terminal Benchmarking

<p align="center">
  <img src="Imagens/VersãoPython_ComandoPrompt.png" alt="Python Terminal" />
</p>

> The user enters the quantum numbers ($n, l, m$) and the 3D grid resolution (e.g., $350 \times 350 \times 350$ voxels). Upon completion, the system displays exact processing time and RAM usage.

<br>

#### $3p$ Orbital ($n=3, l=1, m=0$) — Full View and Cross-Section
![3p Orbital Python](Imagens/VersãoPython_Exemplo1.png)
> On the left, the full 3D surface; on the right, the cross-section revealing the **internal radial nodes** (regions where the probability density is zero).

<br>

#### High-Order Orbital — Multilobular Symmetry
![Complex Orbital Python](Imagens/VersãoPython_Exemplo2.png)
> High-definition rendering demonstrating geometric complexity, cross-section, and phase inversions at higher energy levels.

---

## Key Features

- **Real-Time 3D Visualization:** Free $360^\circ$ rotation, zoom, and pan to inspect spherical ($s$), dumbbell ($p$), cloverleaf ($d$), and complex ($f$) symmetries.
- **Quantum Number Selection:** Explore different combinations of:
  - **Principal Quantum Number ($n$):** Energy level and radial size ($n = 1, 2, 3, 4...$).
  - **Azimuthal Quantum Number ($l$):** Subshell and orbital shape ($s, p, d, f$, where $0 \le l < n$).
  - **Magnetic Quantum Number ($m_l$):** Spatial orientation on the Cartesian axis ($-l \le m_l \le +l$).
- **Phase or Density Coding:** Visual distinction between positive ($+$) and negative ($-$) wave function phases, plus nodal planes/surfaces where $\vert{}\psi\vert{}^2 = 0$.
- **Zero Web Dependencies:** `Subniveis_Hidrogenio.html` comes with **Three.js** embedded — just open it in your browser or host it on **GitHub Pages**.

---

## Repository Structure

```text
├── Imagens/                           # Screenshots of the Web and Python versions
├── Subniveis_Hidrogenio.html          # Interactive 3D Web App (embedded Three.js)
├── Slide_Subniveis_Hidrogenio.html    # Presentation slides
├── vizualizador_hidrogenio.py         # Python version for scientific simulation & plotting
├── Projeto_ComputaçãoGráfica.pdf      # Research paper on the topic
├── README.md                          # Project documentation (English)
└── README.pt-BR.md                    # Project documentation (Portuguese)
```

---

## 3D Controls

| Action | Mouse (Desktop) | Touch (Mobile/Tablet) |
| :--- | :--- | :--- |
| **Rotate** | Left Click + Drag | 1-Finger Drag |
| **Zoom** | Scroll Wheel | Pinch Gesture |
| **Pan** | Right Click + Drag | 2-Finger Drag |

---

## Core Equation

The spatial distribution of the electron is calculated from the solutions of the time-independent Schrödinger equation in spherical coordinates:

$$\psi_{n,l,m}(r, \theta, \phi) = R_{n,l}(r) \cdot Y_l^m(\theta, \phi)$$

- **$R_{n,l}(r)$:** Radial component (Associated Laguerre Polynomials).
- **$Y_l^m(\theta, \phi)$:** Angular component (Spherical Harmonics).

---

## How to Run

### 1. Clone the Repository
```bash
git clone [https://github.com/CarolineGrizante/hidrogenio_subniveis_energeticos_3d.git](https://github.com/CarolineGrizante/hidrogenio_subniveis_energeticos_3d.git)
cd hidrogenio_subniveis_energeticos_3d
```

### 2. Web Version (`Subniveis_Hidrogenio.html`)
No dependencies or local server required. Simply double-click `Subniveis_Hidrogenio.html` to open it in any modern browser (Chrome, Edge, Firefox, or Safari).

### 3. Python Version (`vizualizador_hidrogenio.py`)
1. Install the required libraries (requires `scipy>=1.15.0` for `sph_harm_y` support):
   ```bash
   pip install numpy "scipy>=1.15.0" pyvista psutil
   ```
   *(If using a `requirements.txt` file, run `pip install -r requirements.txt`)*

2. Run the script:
   ```bash
   python vizualizador_hidrogenio.py
   ```

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
