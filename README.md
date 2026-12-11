# Tight-Binding Models of Quantum Materials with PyQula
 
Numerical study of minimal tight-binding models for normal metals, conventional and unconventional superconductors, a topological chain, and altermagnets, built with [PyQula](https://github.com/joselado/pyqula).
 
Carried out remotely during the JINR INTEREST programme, Wave 15 (October 22 to December 1, 2026), with the Bogoliubov Laboratory of Theoretical Physics, Joint Institute for Nuclear Research, under the supervision of Dr. Majed Nashaat AbdelGhani.
 
The full write-up, with analytic derivations for every model, is in [`report/JINR_INTEREST_report.pdf`](report/JINR_INTEREST_report.pdf).
 
## Notebooks
 
| Notebook | System | What it covers |
|---|---|---|
| [`01_normal_metal`](notebooks/01_normal_metal.ipynb) | 1D chain | Bands with onsite energy, Zeeman splitting, and a staggered onsite potential that opens a gap 2V |
| [`02_s_wave_superconductor`](notebooks/02_s_wave_superconductor.ipynb) | 1D chain (BdG) | Quasiparticle spectrum vs pairing amplitude and chemical potential; Zeeman field closing the gap at h = Δ |
| [`03_ssh_chain`](notebooks/03_ssh_chain.ipynb) | SSH chain | Trivial vs topological phase, winding number of q(k), four zero modes (two per end, counting spin) in an open chain |
| [`04_unconventional_superconductors`](notebooks/04_unconventional_superconductors.ipynb) | 2D square lattice (BdG) | s, p (chiral, triplet), d<sub>x²-y²</sub> and d<sub>xy</sub> pairing: momentum-resolved spectra and DOS |
| [`05_altermagnets`](notebooks/05_altermagnets.ipynb) | 2D square lattice | Néel antiferromagnet vs d-wave altermagnet: spin splitting, nodal lines, spin-resolved contours and DOS |
 
## Main results
 
- A Zeeman field closes the gap of the 1D s-wave superconductor at h = Δ (at fixed, non-self-consistent Δ).
- The SSH chain has |W| = 1 for t₂ > t₁, and the open chain hosts zero-energy end states.
- The DOS fingerprints the pairing symmetry: a hard gap for s-wave, linear vanishing for p and d<sub>x²-y²</sub>, and finite low-energy weight for d<sub>xy</sub> at μ = 0.
- The altermagnet has a d-wave spin splitting E<sub>↑</sub> - E<sub>↓</sub> = -2·am·(cos k<sub>x</sub> - cos k<sub>y</sub>) but identical spin-up and spin-down DOS, while the Néel antiferromagnet stays spin degenerate.
 
## Conventions
 
- Nearest-neighbour hopping t = 1 and lattice constant a = 1, so energies are in units of t. All models are spinful.
- PyQula's hopping is +t, so the square-lattice dispersion is ε<sub>k</sub> = 2t(cos k<sub>x</sub> + cos k<sub>y</sub>).
- **Square-lattice band plots in notebook 04:** these use PyQula's default path along the zone diagonal Γ → M → Γ. The horizontal axis labelled "ka" is the distance along this path, equal to a√(k<sub>x</sub>² + k<sub>y</sub>²) on the Γ → M leg. It is not a single momentum component. Because the cut runs along the diagonal, it passes through the d<sub>x²-y²</sub> nodes but misses the p and d<sub>xy</sub> nodes, which sit at (π, 0) and (0, π). For the full picture, use the Brillouin-zone maps and the DOS.
- The same Δ = 0.5 gives different maximum gaps for different symmetries because of PyQula's form factors (for example |Δ<sub>k</sub>| = 4Δ|sin k<sub>x</sub> sin k<sub>y</sub>| for d<sub>xy</sub>). See Eq. (8) of the report.
 
## Running the notebooks
 
```bash
git clone https://github.com/abdelrahman-26/pyqula-tight-binding-models.git
cd pyqula-tight-binding-models
pip install -r requirements.txt
jupyter notebook notebooks/
```
 
If a notebook does not render on GitHub, open it on [nbviewer](https://nbviewer.org/) by pasting its GitHub URL.
 
## Author
 
Abdelrahman Ibrahim Abdelgalil Mohamed, Physics of the Universe program, University of Science and Technology at Zewail City, Egypt.
 
