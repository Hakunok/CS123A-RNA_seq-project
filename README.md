# CS123A RNA-seq Project

An educational Google Colab notebook that explains how bulk RNA sequencing becomes a gene-expression table and demonstrates how a small RNA-seq feature panel changes simple machine-learning predictions of Alzheimer’s disease versus control.

The complete analysis is in [`RNAseq_Explained_and_ML_Comparison.ipynb`](RNAseq_Explained_and_ML_Comparison.ipynb).

## Project questions

1. How do tissue collection, library preparation, sequencing, read assignment, and counting produce RNA-seq measurements?
2. Do 18 selected gene-expression measurements add predictive information beyond age and recorded sex in this teaching example?

Every model predicts the same recorded diagnosis:

- `0` — Control
- `1` — Alzheimer’s disease

“With RNA-seq” means that gene-expression features are supplied to the model. It does not mean that the model predicts whether sequencing was performed.

## Dataset

The notebook downloads public study **GSE125583** from NCBI GEO. The study contains postmortem fusiform-gyrus tissue from:

- 219 Alzheimer’s disease donors
- 70 control donors
- 289 donors total

The downloaded archive contains processed, assigned-read count tables and study metadata. It is not a FASTQ dataset: laboratory sequencing, read alignment, and gene counting were performed by the original researchers.

## Analysis workflow

The notebook:

1. Introduces a short-read, cDNA-based bulk RNA-seq workflow.
2. Uses a small toy example to illustrate counting reads assigned to genes.
3. Downloads and validates GSE125583 metadata and count files, caching them under `data/`.
4. Converts counts to CPM using each donor’s total measured counts, then applies `log2(CPM + 1)`.
5. Builds two input tables using the same donors:
   - **Without RNA-seq:** age and recorded sex (2 features)
   - **With RNA-seq:** age, recorded sex, and 18 selected genes (20 features)
6. Splits donors into the same stratified 80/20 training and test sets for both experiments, using random seed `42`.
7. Fits three classifiers to each input table:
   - Decision tree
   - Random forest with 200 trees
   - Single-layer perceptron
8. Compares accuracy, control recall, Alzheimer’s recall, balanced accuracy, predictions, and confusion matrices.
9. Saves tables, figures, run settings, and a ZIP archive under `rnaseq_comparison_results/`.

The selected genes are:

`C1QA`, `C1QB`, `C1QC`, `AIF1`, `TYROBP`, `TREM2`, `CD68`, `RBFOX3`, `SNAP25`, `SYP`, `SYN1`, `DLG4`, `CAMK2A`, `GRIN1`, `MAP2`, `GFAP`, `SLC1A2`, and `SLC1A3`.

## Running the notebook

### Google Colab

1. Open the `.ipynb` file in [Google Colab](https://colab.research.google.com/).
2. Select a standard CPU runtime.
3. Choose **Runtime → Run all**.

The notebook installs missing Python packages, downloads the public data automatically, and does not require a GPU or Google Drive mount. The download is approximately 90 MB and requires network access.

### Local Jupyter environment

The notebook can also be run locally with Python 3. Install the packages used by the notebook, then open the notebook in Jupyter:

```bash
python -m pip install "scikit-learn>=1.4,<2" numpy pandas matplotlib seaborn tqdm jupyter
jupyter notebook RNAseq_Explained_and_ML_Comparison.ipynb
```

The notebook itself also checks for and installs missing packages when executed.

## Outputs

Running all cells creates:

```text
data/
├── GSE125583_family.soft.gz
├── GSE125583_RAW.tar
├── GSE125583_counts.pkl
└── GSE125583_counts_source_sha256.txt

rnaseq_comparison_results/
├── 01_demographic_information.png
├── 02_added_gene_expression.png
├── 03_with_and_without_rna_comparison.png
├── 04_six_confusion_matrices.png
├── six_model_scores.csv
├── paired_balanced_accuracy_comparison.csv
├── all_test_predictions_0_control_1_AD.csv
├── donor_split.csv
└── run_settings.json
```

The notebook also creates `RNAseq_comparison_results.zip` for convenient download from Colab.

## Interpretation and limitations

- Balanced accuracy is the primary comparison metric because the Alzheimer’s and control groups are imbalanced.
- The comparison uses one fixed train/test split and six fixed model fits; it does not provide cross-validation, hyperparameter tuning, or formal significance testing.
- The baseline uses only age and recorded sex. It is not a complete clinical assessment.
- The 18-gene panel is intentionally small and does not represent everything RNA-seq can measure.
- Bulk tissue mixes cell types, and RNA abundance does not directly measure protein activity, inflammation, neuronal loss, disease progression, or brain function.
- The data come from postmortem tissue. The results are not evidence for a living-person screening test, an individual prognosis, or a clinical recommendation to order RNA sequencing.
- A change in balanced accuracy applies only to this dataset, feature panel, model configuration, and test split. It does not establish the general or causal value of RNA-seq.

## References

- [NCBI GEO: GSE125583](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE125583)
- [Representative GEO sample: GSM3577588](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM3577588)
- [Srinivasan et al. (2020)](https://doi.org/10.1016/j.celrep.2020.107843)
- [NHGRI: Ribonucleic Acid fact sheet](https://www.genome.gov/about-genomics/educational-resources/fact-sheets/ribonucleic-acid-fact-sheet)
- [EMBL-EBI: RNA sequencing](https://www.ebi.ac.uk/training/online/courses/functional-genomics-ii-common-technologies-and-data-analysis-methods/rna-sequencing/)
- [scikit-learn documentation](https://scikit-learn.org/stable/)

## License and data note

This README and notebook are intended for education and reproducible demonstration. Please consult the original study and NCBI GEO terms for dataset provenance and reuse conditions.
