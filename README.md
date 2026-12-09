# TBC ML pipeline

Machine learning pipeline that predicts the effective thermal conductivity of a thermal barrier coating (YSZ on a CMSX-4 nickel superalloy substrate) from properties of the YSZ layer. Training data come from randomized ABAQUS heat-transfer simulations.

## Results

Numbers from `results/ml_results.json` (Random Forest, 412 training and 100 test samples out of 512 simulated variants):

- Test R2 = 0.990, test MAE = 1.6e-4 W/(mm K), test RMSE = 2.1e-4 W/(mm K).
- Feature importance: YSZ mean conductivity 0.913, YSZ thickness 0.083, density 0.002, mean specific heat 0.002.
- The dataset has 4 YSZ thicknesses (0.5, 1.0, 1.5, 2.0 mm) with 128 random property sets each (see `src/generate_cards.py`).

## Quick start

```bash
git clone https://github.com/akmal523/tbc-ml-pipeline
cd tbc-ml-pipeline
pip install -r requirements.txt
python run_pipeline.py
```

If the `abaqus` command is on PATH, `run_pipeline.py` runs all three stages (generate cards, simulate, train). Without ABAQUS it skips the simulations and trains on the committed `results/dataset.json`.

Single stages:

```bash
python src/generate_cards.py data/materials.json out_dir   # needs ABAQUS
python src/train_model.py                                  # needs results_ml/dataset.json (copy of results/dataset.json)
```

## Layout

```
run_pipeline.py        entry point
src/                   generate_cards.py, abaqus_ml_pipeline.py, train_model.py, comp.py, tbc_ml_plots.py
data/materials.json    reference YSZ and CMSX-4 properties
results/               dataset.json, ml_results.json, ml_results_description.txt, plots
```

## Method

Steady-state heat transfer in ABAQUS/Standard, hot side 1400 K, cold side 600 K, substrate 10 mm. k_eff = q * L_total / dT with dT = 800 K. Units are mm-t-s. Details are in `results/ml_results_description.txt`.

## Limitations

- Only YSZ properties vary; the substrate is fixed.
- Stage 2 needs a licensed ABAQUS installation.

## License

MIT, see `LICENSE`.
