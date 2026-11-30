# CYRA

**CYRA** is a research-oriented music emotion and listener modeling
project. The project investigates perceived and felt music emotion,
listener differences, music and attentional state, offline personalized
music selection, and selective adaptation with abstention.

> **Note:** The supplied archive contains research notebooks, analysis
> outputs, CSV/JSON result files, and figures. It is not a packaged
> application or a ready-to-install Python library.

## Research tasks

### Task 1 --- Cross-dataset music emotion prediction

Evaluates whether frozen **MERT-v1-95M** audio embeddings and ridge
regression can predict perceived valence and arousal across **DEAM** and
**PMEmo2019**.

-   DEAM → PMEmo and PMEmo → DEAM
-   MERT layers 3--8, mean pooling, 30-second centre crop
-   Ridge regression and audio-feature/mean baselines
-   Reports cross-dataset prediction and scale-related evaluation
    caveats

### Task 2 --- Felt emotion and listener differences

Uses the **HKU956** dataset to study how felt valence and arousal relate
to music audio, listener identity, TIPI personality, calibration
ratings, and wrist physiology.

-   30 listeners, 956 records, 592 songs
-   Felt emotion ratings rescaled from \[-10, 10\] to \[0, 1\]
-   Audio obtained from Jamendo; 590 of 592 tracks were available and
    953 records were used
-   Frozen MERT embeddings and ridge regression
-   Includes known-listener/new-song and new-listener/new-song
    evaluation, calibration, physiology, and perceived-to-felt transfer

### Task 3A --- Music and attentional state

Analyzes three public sustained-attention study datasets from OSF to
examine music-versus-silence differences in mind-wandering, task-focus,
mood, arousal, and performance measures.

-   Probe-level mixed models and GEE logistic models
-   Participant-level paired effects and random-effects meta-analysis
-   Holm correction for multiple comparisons

### Task 3B --- Offline personalized music adaptation

Evaluates selecting one song from a six-song candidate set for an
emotional goal:

-   **Energize:** maximize arousal
-   **Calm:** minimize arousal
-   **Uplift:** maximize valence

The policy's gain is compared with the candidate-set average and the
best possible candidate (oracle). Few-shot personalization is evaluated
using listener ratings.

### Task 4 --- Harm-bounded selective adaptation

Extends the offline adaptation analysis with a selective policy. The
system adapts only when the predicted margin exceeds a threshold;
otherwise, it abstains and uses a no-intervention fallback.

The measured "harm" is **rating-defined**: the selected song's felt
rating is worse for the goal than the candidate-set mean. It is not a
measure of clinical, personal, or wellbeing harm. The calibration
procedure is cross-conformal/approximate and should not be described as
an exact guarantee.

## Repository contents

The `CYRA/` directory in the archive includes:

### Notebooks

-   `Task1_DEAM_PMEmo_MERT.ipynb`
-   `Task2_HKU956.ipynb`
-   `Task3A_OSF_cognition.ipynb`
-   `Task4_selective_adaptation.ipynb`

### Main figures

-   `scatter_cross_dataset.png`
-   `task2_summary.png`
-   `adaptation_figure.png`
-   `osf_forest.png`
-   `task4_figure.png`

### Results and analysis files

The archive includes CSV/JSON outputs for regression results, task
summaries, adaptation, calibration, physiology, OSF study effects,
robustness checks, hypothesis tests, and negative controls. Examples
include:

-   `regression_results.csv`
-   `summary_task1.csv`
-   `task2_all_results.csv`
-   `adaptation_summary.csv`
-   `adaptation_raw.csv`
-   `task4_primary_rho_grid.csv`
-   `task4_robustness.csv`
-   `task4_holm.csv`
-   `negative_control_repeated.csv`
-   `osf_pooled_effects.csv`
-   `osf_per_study_effects.csv`
-   `physiology_models.csv`

## Getting started

1.  Download and extract `CYRA.zip`.
2.  Open the `CYRA/` folder.
3.  Open the relevant notebook in Jupyter Notebook, JupyterLab, or
    Google Colab.
4.  Follow the notebook sections in order, beginning with data setup and
    preprocessing.
5.  Review the notebook's data-download, file-path, and dependency cells
    before running the analysis.

The archive does **not** include all original datasets or the full song
audio collection. Some notebooks retrieve audio or data from external
sources and may require access to those sources and changes to local
paths. Refer to each notebook for its specific setup instructions.

## Data and model sources

-   **DEAM:** https://cvml.unige.ch/databases/DEAM/
-   **PMEmo repository:** https://github.com/HuiZhangDB/PMEmo
-   **HKU956 dataset DOI:** https://doi.org/10.25442/hku.21080821
-   **MERT-v1-95M model:** https://huggingface.co/m-a-p/MERT-v1-95M
-   **Jamendo:** https://www.jamendo.com/
-   **OSF study 8u6bm:** https://osf.io/8u6bm/
-   **OSF study n9w5m:** https://osf.io/n9w5m/

## Reproducibility and interpretation notes

-   Use the result CSVs and notebook outputs as the source of reported
    numerical values; verify results against the relevant notebook
    before publication.
-   Task 1 uses a 30-second centre crop, while Task 2 uses the first 30
    seconds of each song.
-   Task 1's MERT extraction revision was not recorded in its notebook.
    Task 2 records a model revision.
-   The datasets differ in annotation and source characteristics;
    cross-dataset correlations should be interpreted with those
    differences in mind.
-   Task 2 and Task 3B are offline analyses and do not establish
    real-world listener benefit.
-   Task 3A uses self-selected music and observational analyses;
    associations should not be interpreted as causal effects.
-   Task 4's rating-defined harm and approximate calibration are limited
    to the analyzed rating data and design.
-   Outputs produced with `USE_SYNTH=True` in Task 4 are software tests,
    not real-data results.
-   Task 3B results were known before Task 4; overlapping Task 4
    hypotheses should not be presented as independent confirmation.

## Citation and acknowledgment

Please cite the original dataset and model papers when using their data
or pretrained models. Consult the notebooks and the dataset/model source
pages for the relevant citation information. Verify the bibliographic
details of the OSF study papers before including them in a final
publication.

## License and usage

The archive does not specify a single license for the complete CYRA
project. Dataset, audio, and pretrained-model licenses may differ. Check
the original source terms before redistributing data, audio, model
weights, or derived files.

## Project status

CYRA is an experimental research workflow. Its notebooks and result
files document the current analyses; it should not be treated as a
deployed music intervention or a clinical/wellbeing system.
