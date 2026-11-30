# mobile-rack-asrs

Code and data for the paper:

> W. Fandi, S. Kouloughli, L. Ghomri. **Optimization of the Temporal Dimensions of a Mobile Rack AS/RS for Multi-cycle Operations Using Simulated Annealing**. *The International Journal of Advanced Manufacturing Technology* (under review).

The complete code is provided in the archive **`mobile-rack-asrs_v1.1.zip`** (version 1.1, MIT licence).

## Contents of the archive

| Item | Description |
|---|---|
| `asrs_mobile_rack/` | Analytical travel-time models E(SC1), E(SC2), E(TB) (Appendix A) and the multi-cycle time E(MC) with the simulated-annealing algorithm (Section 6) |
| `run_experiments.py` | Optimal designs for the 410 configurations (t_r = 0, 0.1, …, 4; k = 1, …, 10) |
| `fit_correlations.py` | Two-regime design correlations, Eqs. (13)–(22) |
| `feasibility.py` | Feasible design rule t_h = 1/(t_p t_v) and cycle-time penalty (Section 7.3) |
| `make_tables.py`, `make_figures.py` | Tables of Appendix B and Figs. 2–11 |
| `verification/` | Monte Carlo validation (Section 7.4), benchmark of simulated annealing (Table 2), stabilization thresholds and out-of-sample tests (Section 7.3), worked design example (Section 7.5), audit of the analytical expressions |
| `results/` | All generated data: optimal designs, coefficients, validation results, figures |
| `README.md` | Detailed documentation and algorithm settings |

## Usage

1. Download `mobile-rack-asrs_v1.1.zip` (button **Download raw file**) and unzip it.
2. Install the dependencies (Python 3.8 or later):

   ```bash
   cd mobile-rack-asrs
   pip install -r requirements.txt
   ```

3. Reproduce the results:

   ```bash
   python run_experiments.py      # optimal designs, about 6 minutes
   python fit_correlations.py     # design correlations
   python feasibility.py          # feasible designs
   ```

The random seed is fixed, so every run gives exactly the numbers reported in the paper. See `README.md` inside the archive for the full documentation.

## License

MIT
