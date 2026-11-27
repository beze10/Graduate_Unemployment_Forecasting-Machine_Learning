# Graduate Unemployment Forecasting — Machine Learning Project

Forecasting annual unemployment rates among tertiary-educated adults aged 25–64, both sexes, in 26 EU countries using Eurostat data. The project compares a previous-year baseline, Ridge regression, a multilayer perceptron (MLP), and TabPFN v2.

## Research question

How accurately do different models predict the following year's unemployment rate among tertiary-educated adults in selected EU countries compared with a previous-year baseline?

## Data and experimental design

Source: [Eurostat — Unemployment rates by educational attainment level (`lfsa_urgaed`)](https://ec.europa.eu/eurostat/databrowser/view/lfsa_urgaed/default/table?lang=en).

The selected data covers 2005–2025: 546 country-year observations before constructing historical inputs. Malta is excluded because of missing observations. EU and euro-area aggregates are excluded. Quality flags are retained.

Lags are constructed separately within each country. Models are fitted to pooled country-year observations; country names identify observations but are not model inputs. The input experiments use either `Lag1` or `Lag1`, `Lag2`, and `Lag3`. Both use identical target years starting in 2008.

| Split | Prediction years | Observations |
|---|---|---:|
| Training | 2008–2019 | 312 |
| Validation | 2020–2022 | 78 |
| Test | 2023–2025 | 78 |

Hyperparameters are selected using validation MAE. Ridge and MLP scaling is fitted on training data only. Models are not refitted on validation data before testing. Each forecast uses observed rates from previous years, including earlier test years where applicable. These are successive one-year-ahead predictions, not a three-year forecast issued in 2022.

## Models and settings

- **Previous-year baseline:** predicts `Lag1`, without fitting parameters.
- **Ridge:** training-only `StandardScaler` followed by Ridge. Candidate alpha values: 0.01, 0.1, 1, 10 and 100. Selected alpha: 0.01 for one-year inputs and 100 for three-year inputs.
- **MLP:** training-only `StandardScaler`, one hidden layer, ReLU activation and L-BFGS optimisation. Search: 4 or 8 neurons and alpha values 0.001, 0.1 or 1. Selected settings: 4 neurons with alpha 0.001 for one-year inputs; 4 neurons with alpha 1 for three-year inputs. `max_iter=2000`, `max_fun=25000`, and `early_stopping=False`.
- **TabPFN:** pretrained V2 regressor, CPU execution, eight internal estimators, default `predict()` output, and no external standardisation. Fitting supplies the training examples to the pretrained model; it does not train the foundation model from scratch.

MLP and TabPFN use seeds 0–4. Their reported scores are means of the individual seed scores, not scores obtained by averaging predictions into an ensemble. Sample standard deviations describe variation across seeds, not confidence intervals for future forecasting performance.

## Folder structure

```text
01_data_exploration.ipynb
README.md
LICENSE
data/
    Eurostat_Data_set.xlsx
    prepared/
        train.csv
        validation.csv
        test.csv
results/
    final_test/
        combined_test_results.csv
        all_test_predictions.csv
        ... individual model and diagnostic CSV files ...
        figures/
        reproducibility/
            local_experiment_record.json
        tabpfn/
            final_test_results/
                baseline_test_scores.csv
                baseline_test_predictions.csv
                tabpfn_test_seed_scores.csv
                tabpfn_test_predictions.csv
                tabpfn_test_summary.csv
```

The separate nested checkout named `Graduate_Unemployment_Forecasting-Machine_Learning/` is ignored by Git and is not part of the execution workflow.

## Environment and setup

Local experiments run in VS Code with a Python notebook kernel. Required packages include NumPy, pandas, SciPy, scikit-learn, matplotlib, openpyxl (Excel loading), and ipykernel. Use a dedicated environment and select its kernel in VS Code.

Recorded Python, operating-system and numerical-library versions, along with the fitted Ridge and MLP configurations, are in `results/final_test/reproducibility/local_experiment_record.json`. This JSON documents the environment; it does not install dependencies or store fitted models. It was recorded after the experiments and does not constitute a complete dependency lockfile.

TabPFN ran separately in Google Colab. Local and Colab execution times are not directly comparable.

## Running the local analysis

1. Open this project folder in VS Code. Run the notebook with this folder as the working directory so its relative paths resolve correctly.
2. Open `01_data_exploration.ipynb` and run cells in order. Initial cells load the Excel workbook, prepare the data and flags, construct lags, and create chronological splits.
3. Run the baseline, Ridge and MLP validation cells. They select configurations using validation data and retain fitted models in memory.
4. Run the export cell to create the three CSV files in `data/prepared/`.
5. Continue through the fixed-model Ridge and MLP test evaluation cells.
6. At the TabPFN-loading cell, ensure the five exported CSV files are directly inside `results/final_test/tabpfn/final_test_results/`. The saved exports are already included for reproducing the local comparisons.
7. Continue through the consistency checks, combined results, country/year breakdowns, quality-flag analysis, error examples and figure generation.

The import checks verify that all ten TabPFN runs use the same country-year observations, actual rates and historical inputs as the local test split.

Restarting the kernel clears fitted models and variables. Rerun prerequisite cells before dependent evaluation cells. Running output cells again overwrites their corresponding result files. Reproduction should retain the original splits, candidates and seeds; test results should not be used to retune the models.

## Reproducing the TabPFN experiments

The repository currently contains TabPFN test exports, but the Colab training/evaluation notebook and `tabpfn_experiment_record.json` still need to be added to complete reproduction of the TabPFN runs themselves.

The intended workflow is:

1. Open the original TabPFN notebook in Colab and follow its setup cells.
2. Upload the prepared training and validation CSV files and run the validation experiments for both input settings and seeds 0–4.
3. Use the separate test CSV only for final evaluation with the fixed settings.
4. Download and extract `final_test_results.zip` into the TabPFN results location shown above.
5. Keep the Colab notebook in the project and place its environment JSON beside the local environment record before final submission.

Downloading the pretrained checkpoint requires access to its model host and compliance with the applicable access and licence terms. Package defaults and checkpoint versions should match those used in the original experiment.

## Final test results

All errors are in percentage points. MLP and TabPFN values below are averages across five seeds.

| Model | Historical inputs | MAE | RMSE |
|---|---|---:|---:|
| Previous-year baseline | One year | 0.343590 | 0.446640 |
| Ridge | One year | 0.332961 | 0.429828 |
| Ridge | Three years | 0.531821 | 0.621923 |
| MLP | One year | 0.338355 | 0.434255 |
| MLP | Three years | 0.314075 | 0.421363 |
| TabPFN | One year | 0.332231 | 0.431776 |
| TabPFN | Three years | 0.296132 | 0.402821 |

Three-year TabPFN has the lowest overall test errors among the evaluated configurations. One-year inputs performed better during validation for all three learned model families; the test ranking does not replace that original validation-based selection. Both input settings were planned experiments.

Saved outputs also include individual seed scores, country-level and yearly comparisons, representative signed and absolute errors, and figures in PNG and PDF formats.

## Interpretation and limitations

- Testing covers only three future years for countries represented during training, not previously unseen countries. Countries may share economic shocks, so country-year observations are not necessarily independent.
- A lower overall error does not imply improvement in every country or year, nor establish statistical significance.
- The quality analysis groups rows according to flags in the target or any of the three historical inputs, using the same grouping for every model. The unflagged group contains only 2025 observations, so flag status and prediction year are confounded. The full-data evaluation remains the primary analysis.
- Netherlands, Ireland and Greece are illustrative cases selected after examining results. Full country tables are retained to avoid presenting only favourable examples.
- These retrospective forecasts use the downloaded data, not verified historical releases available at each prediction date.
- Aggregate unemployment rates cannot establish causes of unemployment or determine individual graduate employment prospects.
- Consult `LICENSE` for this repository's terms. Eurostat data and third-party software/model weights remain subject to their own applicable terms.
