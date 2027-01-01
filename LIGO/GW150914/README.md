# GW150914

This project area is for exploring the gravitational-wave event GW150914 using
public LIGO data.

## Project layout

- `data/raw/` — downloaded, unmodified input data.
- `data/processed/` — derived datasets and intermediate analysis outputs.
- `notebooks/` — sequential exploratory and analysis notebooks.
- `src/` — reusable data loading, signal processing, and visualization code.
- `figures/` — generated plots.
- `results/` — generated numerical results and summaries.

Keep raw inputs unchanged; save derived files and generated outputs in their
respective directories. The notebooks are ordered as a suggested workflow:

1. `01_data_exploration.ipynb`
2. `02_strain_visualization.ipynb`
3. `03_fourier_analysis.ipynb`
4. `04_noise_analysis.ipynb`
5. `05_detector_comparison.ipynb`
