# Machine Learning Work — Organized Repository

This repository contains the notebooks and supporting files from the uploaded ML archive, reorganized by topic.

## Folder guide
- **`01_model_building_fundamentals/`** — Model-building workflow, pipelines, and general training practice.
- **`02_classification/`** — Classification algorithms and classification experiments.
- **`03_regression/`** — Regression models and gradient-descent experiments.
- **`04_feature_selection/`** — Filter, wrapper, and embedded feature-selection experiments.
- **`05_validation_and_tuning/`** — Train/test evaluation, cross-validation, and hyperparameter tuning.
- **`06_preprocessing_and_imputation/`** — Preprocessing, missing values, and feature transformations.
- **`07_applied_ml_projects/`** — Applied tabular ML projects and dataset-specific notebooks.
- **`08_nlp/`** — Text cleaning, NLP, and sentiment-analysis work.
- **`09_computer_vision/`** — Image processing, computer vision, and image-classification work.
- **`10_statistics_and_exploration/`** — Statistical relationships, variance, and exploratory exercises.
- **`99_review_and_unsorted/`** — Notebooks with generic names or too little context; review and rename after opening.
- **`data/`** — CSV/Excel and other datasets supplied in the archive.
- **`assets/`** — image files used in exercises and notebooks.
- **`saved_model_artifacts/`** — serialized model files (`.pkl`, etc.). Treat these as trusted local artifacts only; do not load pickle files from unknown sources.
- **`other_support_files/`** — files that did not fit the categories above.

## Notebook inventory

| Folder | Notebook | Code cells | Markdown cells |
|---|---|---:|---:|
| `01_model_building_fundamentals` | `DAY_4_Model_Building_PROD_files (1).ipynb` | 78 | 25 |
| `01_model_building_fundamentals` | `Model_building.ipynb` | 65 | 23 |
| `01_model_building_fundamentals` | `model_building_pipeline_22_12.ipynb` | 45 | 10 |
| `01_model_building_fundamentals` | `model_building_pipeline_sample.ipynb` | 71 | 18 |
| `02_classification` | `Logistic_Regression.ipynb` | 32 | 5 |
| `02_classification` | `Logistics_Regression.ipynb` | 23 | 5 |
| `02_classification` | `classification_knn_vs_gnb.ipynb` | 20 | 14 |
| `02_classification` | `knn_sample_example.ipynb` | 2 | 0 |
| `02_classification` | `model_building_using_Naive_bayes_presentation.ipynb` | 75 | 1 |
| `02_classification` | `naive_bayes_basic (1).ipynb` | 15 | 14 |
| `03_regression` | `SGD.ipynb` | 11 | 0 |
| `03_regression` | `gradient_descent_regression.ipynb` | 11 | 11 |
| `03_regression` | `linear_regression_16_12.ipynb` | 15 | 0 |
| `04_feature_selection` | `Feature selection (1).ipynb` | 70 | 11 |
| `04_feature_selection` | `Feature selection.ipynb` | 73 | 11 |
| `04_feature_selection` | `Feature_Selection_Perfect.ipynb` | 52 | 8 |
| `05_validation_and_tuning` | `Cross_Validation.ipynb` | 31 | 4 |
| `05_validation_and_tuning` | `Train_Score (1).ipynb` | 17 | 0 |
| `05_validation_and_tuning` | `cross_validation_22_12.ipynb` | 41 | 4 |
| `05_validation_and_tuning` | `knn_iris_holdout_tuning (1)_hyperparameter_tunning.ipynb` | 10 | 10 |
| `05_validation_and_tuning` | `train_score.ipynb` | 9 | 0 |
| `06_preprocessing_and_imputation` | `KNN_Missing_Values_Imputation.ipynb` | 11 | 12 |
| `06_preprocessing_and_imputation` | `Sample_DataSet_Preprocessing_for_ML_23_11.ipynb` | 50 | 11 |
| `06_preprocessing_and_imputation` | `Untitled4.ipynb` | 33 | 11 |
| `06_preprocessing_and_imputation` | `Untitled5.ipynb` | 45 | 4 |
| `07_applied_ml_projects` | `loan_approval_column_transformer (1).ipynb` | 46 | 10 |
| `07_applied_ml_projects` | `movies_classification.ipynb` | 37 | 0 |
| `07_applied_ml_projects` | `zomato_data_ML_2_presentation.ipynb` | 46 | 18 |
| `07_applied_ml_projects` | `zomato_dataset_for_regression.ipynb` | 43 | 4 |
| `08_nlp` | `NLP_CASESTUDY.ipynb` | 37 | 0 |
| `08_nlp` | `Text_cleaning.ipynb` | 16 | 7 |
| `08_nlp` | `imdb_reviews_SENTIMENTAL_project.ipynb` | 38 | 2 |
| `09_computer_vision` | `Image Processing.ipynb` | 41 | 8 |
| `09_computer_vision` | `MNIST _12_1_2026.ipynb` | 29 | 5 |
| `09_computer_vision` | `MNIST.ipynb` | 1 | 0 |
| `09_computer_vision` | `image_cv2_1_12_26.ipynb` | 14 | 2 |
| `09_computer_vision` | `image_project.ipynb` | 26 | 1 |
| `09_computer_vision` | `saving_img_using_cv2.ipynb` | 12 | 0 |
| `10_statistics_and_exploration` | `Relationships_Function.ipynb` | 5 | 0 |
| `10_statistics_and_exploration` | `sample_variance_trade_off_11_12_26.ipynb` | 10 | 0 |
| `99_review_and_unsorted` | `Untitled.ipynb` | 5 | 0 |
| `99_review_and_unsorted` | `Untitled1.ipynb` | 14 | 0 |
| `99_review_and_unsorted` | `Untitled11.ipynb` | 13 | 0 |
| `99_review_and_unsorted` | `Untitled2.ipynb` | 1 | 0 |
| `99_review_and_unsorted` | `Untitled3.ipynb` | 23 | 0 |

## Important notes

1. The original notebook contents were preserved; this organization does not claim that every notebook has been executed or validated.
2. Jupyter checkpoint copies (`.ipynb_checkpoints/`) were excluded because they duplicate autosaved notebook versions. The main notebooks were retained.
3. Notebooks with names such as `Untitled*.ipynb` are placed in `99_review_and_unsorted/` so you can inspect and rename them later.
4. Dataset and image files were moved into dedicated folders. Some notebooks may still contain paths that refer to the original flat `ML/` folder. If a notebook cannot find a file, update its read path to `../data/<filename>` (or the appropriate relative path from that notebook's folder).
5. Similar-looking notebooks were retained when their contents differed; no learning experiment was silently deleted.

## Suggested daily experiment log

For each new experiment, add a short entry to your notebook or a dated Markdown file with:
- Date and objective
- Dataset and target variable
- Baseline model and evaluation metrics
- Feature engineering / feature-selection changes
- Hyperparameter tuning and validation strategy
- Final comparison and what you learned

## Suggested next step

Start with `01_model_building_fundamentals/`, then move through feature selection, validation/tuning, and applied projects. Add a short, honest result summary to each notebook before linking it from your portfolio.