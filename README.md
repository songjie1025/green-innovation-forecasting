<h1 align="center">🌱 Forecasting Green Innovation</h1>

<p align="center">
  <b>Can country-level conditions predict a nation's future share of global green-technology inventions?</b><br>
  An interpretable ML study on a 174-country panel (1999–2023), benchmarked against naive persistence.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/XGBoost-189FDD" alt="XGBoost">
  <img src="https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/tested_with-pytest-0A9EDC?logo=pytest&logoColor=white" alt="pytest">
</p>

<p align="center">
  Course project · LMU Munich – Managerial AI (Prof. Stefan Feuerriegel), Summer Semester 2026
</p>

---

## 🎯 Key results

<p align="center">
  <img width="75%" alt="Change-space forecast vs no-change baseline" src="https://github.com/user-attachments/assets/8c85b206-a824-4e32-b7c3-7ea741b3834a"/>
  <br>
  <sub><i>Predicting year-to-year change: our models beat the "no change" baseline (Clark–West test)</i></sub>
</p>

| | Finding |
|---|---|
| **87.4%** | of the target's variance lies *between* countries, not over time, so national rankings are highly persistent |
| **0.312** | MAE of the naive persistence forecast. **No feature-based model beats it** when predicting levels |
| **−29%** | error reduction once the task is reframed to *year-to-year change* (main model: MAE 0.275 vs 0.387, Clark–West p = 0.044) |
| **25 / 25** | random seeds on which the R&D block significantly improves the change forecast (−27%, p = 0.021), versus 0/25 in level space |

**Takeaway:** a high in-sample fit can simply reproduce a stable international ranking. Once persistence is benchmarked properly, economic and R&D indicators still carry a real, seed-robust signal, but for *how a country's position changes*, not for where it currently stands.

## 💡 Research question

Which country-level conditions predict a nation's future position in the global green-technology frontier?

- **Target:** each country's percentage share of worldwide environment-related inventions (OECD patent indicators, ENV-TECH classification)
- **Predictors:** four domains: macroeconomic development, R&D capacity, energy structure, and environmental policy (World Bank WDI, OECD EPS index, RISE, WGI)
- **Core difficulty:** country-level innovation is highly persistent, so a model can look accurate without forecasting any real change

## ⚙️ Method

<p align="center">
  <img width="80%" alt="Modeling pipeline" src="https://github.com/user-attachments/assets/b71243d2-fd02-4a1e-93ee-1badd8c2c5d8" />
</p>

- **Panel:** 174 countries × 1999–2023. Every predictor is a 3-year lagged moving average, so no future information leaks into the predictors.
- **Predictor screening:** a documented 4-phase funnel (35 → 17 features), including merging GDP and scientific output into one `size_factor` to resolve collinearity (VIF 14 → 2.6).
- **Models:** OLS, Ridge, Lasso, ElasticNet, Random Forest and XGBoost, selected by validation MAE on a chronological split (train 1999–2018, validation 2019–2020, test 2021–2023).
- **Leakage control:** every learned transform is fitted on the training fold only. The test set is evaluated once.
- **Robustness checks:**
  - 6-fold rolling-origin evaluation;
  - same-sample nested submodels;
  - a 25-seed Random Forest;
  - Clark–West tests for nested forecast comparison.

<p align="center">
  <img width="70%" alt="Permutation importance in level space" src="https://github.com/user-attachments/assets/e3c598f0-7e11-4af6-bf58-16e0330be517"/>
  <br>
  <sub><i>In level space, one axis dominates: economic scale + research capacity (size_factor)</i></sub>
</p>

## 🗂️ Repository structure

```
0_organization/       Project rules & full decision log
1_literature_review/  Paper notes, variable framework, review synthesis
2_data/               Download & cleaning scripts, exploration notebooks, data dictionary
3_models/             Modeling scripts, notebooks (linear, tree, persistence-adjusted)
tests/                pytest suite for data and modeling code
```

## 🚀 Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pytest                     # run the test suite
```

The modeling notebooks are in `3_models/notebooks/`. All design decisions are documented in [`0_organization/decision_log.md`](0_organization/decision_log.md).

## 👩‍💻 My role

**Jie Song**: project lead, research & modeling

- **Project management:** set up the repository and the project organization, and tracked progress and decisions throughout the semester in the decision log.
- **Literature & data:** conducted the literature review (paper notes, predictor framework) and collected the data sources for the target and the predictors.
- **Modeling:**
  - built the tree-based baselines (Random Forest, XGBoost), the statistical predictor screening and the `size_factor` merge;
  - introduced `manufacturing_share` as the main predictor.
- **Statistical testing & robustness:** implemented the Clark–West significance test, the tree persistence-augmented robustness check, the R&D sub-model nested check in change space and the RMSE baseline comparisons.
- **Communication:** wrote the paper and designed the main part of presentation slides and figures.

## 👥 Team

Jie Song · Julia Ho · Dongkai (Marc) Jin

## 🧭 Limitations

- Results are associational, not causal: predictors are past indicators, not interventions.
- Most of the target's variance is cross-sectional, which puts a hard ceiling on how forecastable it is.
- The test window is short (3 years). Policy and R&D effects may need longer forecasting horizons.
