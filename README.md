# Magnetic Hyperthermia: Machine-Learning-Based SAR Prediction and Nanoparticle Optimization

## Project Overview

This project is a research-oriented machine-learning workflow for **magnetic hyperthermia**. It uses experimental and literature-derived magnetic nanoparticle data to predict **specific absorption rate (SAR)** and explore nanoparticle properties and dopant compositions that may produce high predicted SAR under defined design constraints.

The main regression target is `f_SAR_W_g`, representing SAR in watts per gram (W/g). The notebooks examine relationships between SAR and material/process variables such as average core width, saturation magnetization, coercivity, applied magnetic-field strength, frequency, nanoparticle concentration, coating, particle shape, magnetic phase, and elemental dopant composition.

The repository is organized as a sequence of research analyses:

1. Compare a range of regression algorithms and data-splitting strategies.
2. Develop and interpret selected TabPFN and CatBoost models.
3. Repeat the TabPFN workflow after a DOI-level retrospective exclusion of high-SAR literature records.
4. Assess optimized candidates using applicability-domain and quantitative-recovery analyses.

The archive contains Jupyter notebooks, plots, and selected Excel result files. It does **not** contain all source datasets or a pinned Python environment, so the complete workflows require additional data and environment setup before they can be reproduced.

## Main Objectives

- Predict magnetic nanoparticle SAR from experimental/material descriptors.
- Compare alternative regression approaches under different train/validation/test split strategies.
- Examine feature contributions and model behaviour using SHAP values, partial-dependence plots, and residual diagnostics.
- Search for candidate nanoparticle properties and dopant compositions using model-guided numerical optimization.
- Apply Linear Response Theory (LRT)-related field–frequency constraints and composition constraints during candidate search.
- Determine whether optimized candidates are similar to the training data and whether they recover regions associated with high-performing literature records.

## Repository Structure

The folder names below follow the names in the supplied archive (including the original spelling of some directory names).

```text
Magnetic Hyperthermia/
│
├── 1.Models Comparision/
│   ├── 1.Linear Regression/
│   ├── 2.Ridge Regression/
│   ├── 3.K-Nearest Neighbors/
│   ├── 4.Decision Trees/
│   ├── 5.Gaussian Process Regression/
│   ├── 6.Random Forest/
│   ├── 7.XGBoost/
│   ├── 8.LightGBM/
│   ├── 9.CatBoost/
│   ├── 10.Multi Layer Perceptron/
│   └── 11.TabPFN/
│
├── 2.Final Models/
│   ├── 1.TabPFN/
│   │   ├── Hyperthermia_TabPFN.ipynb
│   │   ├── top_candidates.xlsx
│   │   └── model evaluation, interpretation, and optimization plots
│   │
│   └── 2.CatBoost/
│       ├── Hyperthermia_CB.ipynb
│       └── model evaluation, interpretation, and diagnostic plots
│
├── 3.Retrospective Analysis/
│   ├── Hyperthermia_TabPFN_Retrospective.ipynb
│   ├── top_candidates_retrospective.xlsx
│   └── retrospective optimization plots
│
└── 4.Applicability Domian Analysis/
    ├── applicability_domain_multiple_percentiles.ipynb
    ├── Integrated_PCA_Analysis.ipynb
    ├── Applicability_Domain_Candidate_Results.xlsx
    ├── top_existing_performers.xlsx
    └── applicability-domain and PCA analysis outputs
```

The archive also contains Jupyter checkpoint files and an Anaconda project database under the applicability-domain directory. These are environment/editor artifacts rather than core workflow steps.

## Analysis Modules

### 1. Model Comparison

The `1.Models Comparision` directory contains separate notebooks for 11 regression approaches:

| Model | Notebook area |
|---|---|
| Linear Regression | `1.Linear Regression` |
| Ridge Regression | `2.Ridge Regression` |
| K-Nearest Neighbors (KNN) | `3.K-Nearest Neighbors` |
| Decision Tree | `4.Decision Trees` |
| Gaussian Process Regression (GPR) | `5.Gaussian Process Regression` |
| Random Forest | `6.Random Forest` |
| XGBoost | `7.XGBoost` |
| LightGBM | `8.LightGBM` |
| CatBoost | `9.CatBoost` |
| Multi-Layer Perceptron (MLP) | `10.Multi Layer Perceptron` |
| TabPFN | `11.TabPFN` |

The comparison notebooks use multiple data-splitting strategies. These include manual and paper-stratified splits, category/material-specific splits, publication-level splits, and random splits. The precise split definitions and input filenames are specified in the individual notebooks.

Several comparison workflows use Optuna to search model hyperparameters against validation performance. The notebooks generally report regression metrics such as R² and RMSE, along with a 90th-percentile absolute prediction error in workflows that calculate it.

### 2. Final TabPFN Model

`2.Final Models/1.TabPFN/Hyperthermia_TabPFN.ipynb` contains an end-to-end SAR prediction workflow using `TabPFNRegressor`.

Its principal stages are:

1. Load and clean the source Excel data.
2. Explore the target distribution, feature types, and missing values.
3. Split the data into training, validation, and test partitions (80%, 10%, and 10% in the notebook).
4. Engineer presence indicators for coating, shape, and magnetic-phase fields.
5. Encode categorical variables and impute missing numerical values.
6. Scale the input features and apply `log1p` plus Min-Max scaling to the SAR target.
7. Train TabPFN and evaluate predictions.
8. Examine feature influence and model behaviour using SHAP and partial-dependence analysis.
9. Search for candidate nanoparticle designs and export candidate compositions.

The preprocessing transformations are fitted on the training partition and then applied to validation and test data. The notebook also includes an optimization stage based on SciPy's differential-evolution algorithm. It varies selected nanoparticle properties and dopant fractions, uses the trained model to estimate SAR, applies design/constraint penalties, and encourages diversity among the returned candidates.

The workbook `top_candidates.xlsx` contains optimized candidate records, including property values, dopant fractions, predicted SAR, composition information, and constraint-related fields.

### 3. Final CatBoost Model

`2.Final Models/2.CatBoost/Hyperthermia_CB.ipynb` implements a CatBoost regression workflow with Optuna hyperparameter optimization.

The notebook includes:

- Data inspection and an 80/10/10 train/validation/test split.
- Feature engineering for coating, shape, and magnetic-phase presence.
- Missing-value handling using MissForest for numerical columns and an `Unknown` category for missing categorical values.
- Quantile-based feature scaling.
- CatBoost training with categorical features.
- Optuna search using validation RMSE and a TPE sampler.
- Test-set evaluation, actual-versus-predicted plots, and error analysis.
- SHAP-based feature and dopant importance.
- Residual diagnostics and one- and two-dimensional partial-dependence plots.
- Dopant/LRT-related analysis and a differential-evolution candidate optimization workflow.

The notebook persists its Optuna study in a local SQLite database named `catboost_optuna.db` when run. This allows a study to be resumed when the same database is available.

### 4. Retrospective Analysis

`3.Retrospective Analysis/Hyperthermia_TabPFN_Retrospective.ipynb` repeats the TabPFN workflow under a retrospective data-exclusion setup.

In the notebook, records with SAR greater than **1500 W/g** are identified. The DOI values associated with those records are then excluded at publication level, meaning the exclusion is applied to all records associated with those DOI values rather than only to the individual high-SAR rows. A model is trained using the remaining dataset, and the notebook performs model evaluation and candidate optimization.

The resulting candidate workbook is `top_candidates_retrospective.xlsx`. The directory also contains optimization-convergence and random-seed analysis plots.

### 5. Applicability-Domain and Quantitative-Recovery Analysis

The `4.Applicability Domian Analysis` directory examines how closely optimized candidates resemble the data used to build the model.

The multiple-percentile applicability-domain notebook:

- Standardizes the selected feature space using the training data.
- Calculates leave-one-out nearest-neighbour distances within the training data.
- Uses the 80th, 85th, 90th, and 95th percentiles of those distances as alternative applicability-domain thresholds.
- Measures each candidate's distance to its nearest training record.
- Classifies candidates as `Within AD` or `Outside AD` at each threshold.
- Uses PCA to visualize training records and candidates in two dimensions.
- Exports candidate-level classifications, threshold values, classification summaries, and training reference distances to Excel.

**Important:** PCA is used for visualization. The applicability-domain classification is based on nearest-neighbour distances in the standardized feature space, not on the two-dimensional PCA coordinates.

The integrated PCA/recovery analysis also compares optimized candidates with high-performing experimental regions withheld by DOI. It evaluates feature-space distances and dopant-composition similarity to assess quantitative recovery. The directory contains PCA plots and Excel workbooks associated with these analyses.

## Data Requirements

### Primary dataset

The final TabPFN, CatBoost, and retrospective notebooks load a file named:

```text
Final.xlsx
```

This file is **not present in the supplied archive**. Place the dataset in the notebook's working directory or edit the relevant `pd.read_excel(...)` path.

The notebooks expect a target column named:

```text
f_SAR_W_g
```

Other columns used by different workflows include (the exact set varies by notebook and dataset version):

- `f_avg_core_width_nm` — average nanoparticle core width.
- `f_Ms_emu_g_MNP` — saturation magnetization.
- `f_Hc_Oe` — coercivity.
- `f_H_Oe` — applied magnetic-field strength.
- `f_FCY_kHz` — frequency.
- `f_conc_MNP_mg_mL` — nanoparticle concentration.
- `c_coating` — coating category.
- `c_shape_type` — particle-shape category.
- `c_magnetic_phase` — magnetic-phase category.
- `is_doped` and dopant composition columns such as `Zn_comp`, `Co_comp`, `Ca_comp`, `Cu_comp`, `Ni_comp`, `Fe_comp`, `Mg_comp`, and `Mn_comp`.
- `DOI` — publication identifier used in some splitting and retrospective workflows.

Some notebooks remove identifiers or non-predictive/source-description columns such as `DOI`, `c_core_composition`, `c_dopant_element`, and `f_dopant_ratio` before model fitting. Review the feature and target configuration in the notebook being run; the expected schema is not identical across all notebooks.

### Model-comparison datasets

The model-comparison notebooks refer to additional Excel datasets and split files through hard-coded Kaggle paths or notebook constants such as `DATASET_DIR`. Depending on the selected split strategy, these can include:

- Manual training, testing, and validation workbooks.
- Paper-stratified training, testing, and validation workbooks.
- Fe3O4 and MFe2O4 category-specific workbooks.
- Pure and doped material-specific workbooks.
- A publication-level split workbook such as `MHT_DOI_PaperWise_Stratified_Split.xlsx`.

These datasets are also **not bundled in the supplied archive**. Obtain the intended source/split files and update each notebook's data path before running the comparison experiments.

## Software Requirements

The archive does not include a `requirements.txt`, `environment.yml`, or pinned package versions. The notebooks use the following Python ecosystem:

- Python and Jupyter Notebook/JupyterLab
- `numpy`
- `pandas`
- `scikit-learn`
- `matplotlib`
- `seaborn`
- `scipy`
- `optuna`
- `shap`
- `catboost`
- `xgboost`
- `lightgbm`
- `tabpfn`
- `missforest`
- `openpyxl`
- `joblib`

A practical starting point for a notebook environment is:

```bash
python -m venv .venv
```

Activate the environment, then install the packages:

**macOS / Linux**
```bash
source .venv/bin/activate
```

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

```bash
python -m pip install --upgrade pip
python -m pip install jupyterlab ipykernel numpy pandas scikit-learn matplotlib seaborn scipy optuna shap catboost xgboost lightgbm tabpfn missforest openpyxl joblib
```

Package compatibility, especially for TabPFN and MissForest, can depend on the Python and package versions. The command above is a starting point, not a tested lockfile. For reproducible research, record the Python version and freeze the working package environment after confirming that the notebooks run successfully.

## Running the Notebooks

1. Extract the archive.
2. Obtain the missing source datasets and split workbooks described above.
3. Create and activate a Python environment, then install the required packages.
4. Update any hard-coded Kaggle paths or file paths so they point to the local datasets.
5. Start JupyterLab from the project directory:

   ```bash
   jupyter lab
   ```

6. Open the notebook corresponding to the analysis you want to reproduce.
7. Read its configuration and input-file cells before execution. Run the notebook from top to bottom in a fresh kernel unless the notebook explicitly requires variables created by another notebook.
8. Check the generated workbooks and plots, and record the package versions, random seeds, and data-split definitions used for the run.

### Suggested execution order

For a full workflow, the intended high-level sequence is:

1. **Model comparison:** run the individual model notebooks using the correct split datasets.
2. **Final modelling:** run the TabPFN and/or CatBoost final-model notebook with `Final.xlsx`.
3. **Retrospective experiment:** run the retrospective TabPFN notebook with the same source dataset and verify the DOI-exclusion procedure.
4. **Applicability-domain analysis:** provide the original dataset and the candidate workbooks, then run the nearest-neighbour/PCA and quantitative-recovery analysis.

The applicability-domain notebook expects its input workbooks to be available at the paths used in its data-loading cell. Check those filenames and paths before running it.

## Outputs and Evaluation

Depending on the notebook, execution can generate:

- Excel workbooks containing model-comparison metrics and optimized candidate designs.
- Actual-versus-predicted plots.
- Target and feature-distribution plots.
- SHAP feature-importance and dopant-importance plots.
- Residual-distribution and residual-versus-feature plots.
- Partial-dependence plots (PDP/ICE).
- Optimization-convergence and random-seed plots.
- Applicability-domain PCA plots and candidate classification workbooks.
- Quantitative-recovery PCA plots.

The archive already includes several generated outputs, including `top_candidates.xlsx`, `top_candidates_retrospective.xlsx`, and applicability-domain result workbooks. These are analysis artifacts, not a substitute for the missing raw datasets or a fully reproducible run.

**Metric-scale caution:** the notebooks do not all report metrics on the same target scale. Some calculate R²/RMSE on transformed or scaled SAR values, while other workflows inverse-transform predictions to W/g before reporting. Verify the metric calculation cells before comparing numbers across notebooks.

## Reproducibility, Data Leakage, and Interpretation Notes

- Several final-model notebooks explicitly split data before fitting preprocessing steps and fit imputers/encoders/scalers on the training partition only. Preserve this order when adapting the workflows.
- The model-comparison notebooks use different split strategies and, in some cases, different dataset locations. Results should only be compared when the underlying data and split definitions are understood.
- The retrospective analysis excludes publications by DOI based on a SAR threshold. This is a different evaluation setting from an ordinary random split and should be described separately when reporting results.
- Applicability-domain labels depend on the selected features, standardization, distance metric, and chosen percentile threshold. They are not a guarantee of experimental success.
- Model-predicted SAR and numerically optimized compositions are computational results. They should be treated as candidates for further validation, not as experimentally confirmed performance or clinical guidance.
- LRT-related calculations and constraints are implemented as part of the notebook's candidate-search logic. Their scientific assumptions and units should be independently reviewed before using optimized values in experimental design.

## Important Setup Checks and Known Archive Issues

Before running the notebooks, review the following:

1. **Missing source data:** `Final.xlsx` and the comparison split datasets are not included in the ZIP archive.
2. **External paths:** several comparison notebooks refer to Kaggle dataset directories. Update `DATASET_DIR` and any direct absolute paths for the local environment.
3. **Retrospective candidate filenames:** the applicability-domain notebook refers to `top_candidates_retro.xlsx`, and a later cell refers to `top_candidates_retrons.xlsx`, while the supplied retrospective workbook is named `top_candidates_retrospective.xlsx`. Update these references or use one consistent filename. The integrated PCA notebook also uses a lowercase `doi` column name in one function; check it against the dataset's `DOI` column.
4. **Notebook dependencies and versions:** there is no dependency lockfile. Confirm package compatibility, particularly for TabPFN and MissForest.
5. **TabPFN credentials:** the supplied TabPFN notebooks contain a hard-coded `TABPFN_TOKEN` assignment. Treat that credential as exposed: revoke or rotate it, remove the literal value from the notebook, and provide a replacement through an environment variable or a secure secret manager. Do not commit API tokens to source control.
6. **Metric consistency:** confirm whether each evaluation is performed on scaled, log-transformed, or original SAR values before making cross-model comparisons.

For a local environment variable, set the credential outside the notebook and have the notebook read it:

**macOS / Linux**
```bash
export TABPFN_TOKEN="your-new-token"
```

**Windows PowerShell**
```powershell
$env:TABPFN_TOKEN = "your-new-token"
```

Then remove the hard-coded token assignment from the notebook. Do not put the actual token in this README, in a committed `.env` file, or in screenshots.

## Limitations

- Raw source data and several comparison split files are not included in the archive.
- No trained-model serialization or standardized inference API is provided as a standalone application.
- No pinned environment or automated test suite is included.
- Re-running optimization can be computationally expensive and may produce different candidates depending on random seeds, package versions, and optimization settings.
- Predicted SAR, optimized compositions, applicability-domain status, and retrospective recovery require experimental and domain-level validation.

## License and Citation

No license file, formal citation metadata, or publication reference is included in the supplied archive. Add the appropriate license and cite the associated research publication or dataset source before redistributing or publishing results. Until a license is specified, reuse and redistribution terms are not defined by this repository.

## General Description

**Magnetic Hyperthermia** is a computational materials-research project that combines machine learning, model interpretation, numerical optimization, and data-domain validation to investigate magnetic nanoparticles for hyperthermia applications. Its central task is to learn the relationship between nanoparticle characteristics and specific absorption rate (SAR), compare alternative predictive models, and use selected models to propose candidate material properties and dopant compositions. The final analyses examine whether those candidates are supported by the available training-data domain and whether they resemble high-performing experimental regions identified in the literature.
