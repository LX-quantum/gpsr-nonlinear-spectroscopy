# Nonlinear spectroscopy with generalized parameter-shift rules

Download and extract both archives into the same directory. `Source Data.zip` contains the numerical data for the manuscript, organized by figure or appendix. `Code.zip` contains the reconstruction, analysis and selected simulation routines. No equipment access or account credentials are required to read the tables.

| Display | Data and conventions |
|---|---|
| Fig. 1 | Schematic; the numerical examples shown for context are indexed below. |
| Fig. 2(a-c) | One CSV per panel: independent variable, driven signal, orders 0 through 7, and truncation residual. |
| Fig. 3(a-f) | One CSV per panel, with separate columns for the noiseless **ten-step circuit** (`Ref_10_steps`), experimental GPSR derivative before and after envelope processing (`Exp`, `Exp_post`), and the **continuous-time limit of the circuit evolution** (`Exact_continuous`). Panels a,c,e contain 51 time samples; b,d,f contain 26 nonnegative FFT bins in cycles per time unit. Transform: subtract the mean, then take the unwindowed real FFT magnitude without normalization. The first two observables are fourth derivatives; the last is the two-pump fifth directional derivative. No factorial division is applied. |
| Fig. 4 | `a.csv`: complex response by string geometry; `bd.csv`: complex contrast samples shared by the histogram and scatter plot; `e_*`: integrated diagonal/off-diagonal powers and their frequency grids; `f_slopes.csv`: fitted slopes versus signed coupling. For panel c, the supplied zero-coupling collective-response grids match the displayed coordinate ranges as described in Appendix J.2; the precise final manual assembly command is not available. |
| Fig. 5(b-e) | Direct and shared-auxiliary TLS models in separate time and spectrum tables. Time-table array axes are indexed by coherence and detection time respectively. Spectrum coordinates are centered DFT-bin indices. The direct 20-by-20 signal is unwindowed; the shared 40-by-40 signal uses a separable 2D Hann window. Panel a is a schematic. |
| Appendices C-E | C: rectangular-pulse response curves and errors. D: setting counts, signed-gap counts and the setting-count heat map. For fixed support in panel (a), only orders at least the support size are shown. E: measured and noiseless finite-amplitude signals and spectra; these are not normalized derivatives. |
| Appendices F-J | F: magnetization; G: spin correlations; H: currents. Each named archive contains the signal and order-resolved arrays. I: response-order correlations, organized by model; file-key suffixes distinguish cases. J.1: three archived entropy diagnostics; J.2 and J.3 use Figs. 4 and 5. Read NPZ files with `numpy.load(path, allow_pickle=False)`; `.files` gives the original array names. |
| Appendix K | Hardware error metrics relative to the ten-step circuit, and finite-step/time-grid refinement diagnostics. The windowed error metric is distinct from the unwindowed FFT displayed in Fig. 3. |

**Hardware-data boundary.** The earliest experimental records in this release are reconstructed response arrays, not per-shot bitstrings. IBM count dictionaries and job identifiers are not included. The six text files in `Fig3/envelope_inputs` retain the additional orders needed for the joint envelope fits. They are not six additional experiments.

**Circuit convention.** The Fig. 3 reference code uses Pauli matrices and the archived gate angles: the continuous generator is `-sum(XX + YY) - 0.75 sum(Z)` on an open chain, with a local pump `RX(-2 eta)`. These are the circuit coefficients, not an assertion that the exchange sign and units equal those of the generic spin Hamiltonian printed in the text. The three MATLAB functions under `Code/Fig3/circuits` generate the shifted circuit families locally; they do not submit hardware jobs.

**Quick numerical check (Python 3.10+, NumPy, SciPy).** From the directory containing the two extracted folders:

```bash
python Code/Fig3/check_evolution.py "Source Data/Fig3"
```

This recomputes all three exact time-domain derivatives and their ten-step references in the zero-, one- and two-excitation subspace of the archived circuit. For the two-pump circuit the second propagation interval is `t - 1`, including at `t < 1`. To rerun an archived envelope fit, use a working copy of `Fig3/envelope_inputs` as the current directory and run the desired `Code/Fig3/envelope_*.py` script there. It writes a new output file to that directory.

With Matplotlib installed, `python Code/check_figures.py "Source Data" plots` replots the numerical series in Figs. 2, 3, and 5, verifies the direct TLS time evolution and checks both TLS spectra. These are numerical checks, not reproductions of the final typesetting.

The selected model scripts are provided separately from the plotted data. They are not needed to inspect the release and are not a command to rerun all simulations. Depending on the script they also use Matplotlib, PennyLane, Seaborn, tqdm, or scikit-learn.
