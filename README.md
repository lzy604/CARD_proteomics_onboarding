# CARD Proteomics Onboarding

Welcome to the CARD dry-lab proteomics onboarding handbook. This repository helps new members learn NIH HPC/Biowulf, R, platform-specific QC, primary processing, and downstream analysis across mass spectrometry, SomaScan, Olink, and NULISA.

**Open the rendered handbook:** [CARD Proteomics Onboarding website](https://lzy604.github.io/CARD_proteomics_onboarding/)

> **Scope:** This handbook is for dry-lab analysis only. It does not cover sample preparation or instrument operation. Restricted input files remain on approved NIH/Biowulf or group storage and are not uploaded to GitHub.

## Start here: follow this order

| Step | Module | What you will do |
|---:|---|---|
| Start | [Getting Started](https://lzy604.github.io/CARD_proteomics_onboarding/onboarding.html) | Follow the first-week learning plan and confirm access to required resources. |
| 1 | [NIH HPC and Biowulf](https://lzy604.github.io/CARD_proteomics_onboarding/biowulf.html) | Request an account, learn login/storage basics, and submit a first SLURM job. |
| 2 | [Learn R for Proteomics](https://lzy604.github.io/CARD_proteomics_onboarding/learn-r.html) | Build R, data-wrangling, visualization, and biomedical-analysis skills. |
| 3 | [Learn Proteomics](https://lzy604.github.io/CARD_proteomics_onboarding/learn-proteomics.html) | Learn core proteomics concepts and measurement principles. |
| 4 | [Choose a Platform](https://lzy604.github.io/CARD_proteomics_onboarding/platforms.html) | Select mass spectrometry, SomaScan, Olink, or NULISA guidance. |
| 5 | [Mass Spectrometry Processing](https://lzy604.github.io/CARD_proteomics_onboarding/ms.html) | Continue to DIA-NN, Spectronaut, FASTA, and database-search guidance. |
| 6 | [ProtPipe / ProtPipe2](https://lzy604.github.io/CARD_proteomics_onboarding/protpipe.html) | Follow the shared downstream-analysis framework. |
| 7 | [Data Analysis Principles](https://lzy604.github.io/CARD_proteomics_onboarding/data-analysis.html) | Review QC, preprocessing, statistics, and functional analysis. |
| 8 | [Example Dataset](https://lzy604.github.io/CARD_proteomics_onboarding/example-dataset.html) | Practice the workflow and compare with expected results. |
| 9 | [Troubleshooting](https://lzy604.github.io/CARD_proteomics_onboarding/troubleshooting.html) | Save the right information and diagnose common problems. |

## Page outline

```text
CARD Proteomics Onboarding
├── Start here
│   └── First-week dry-lab path
├── 1. NIH HPC / Biowulf
│   ├── Account request and login
│   ├── File systems and data movement
│   └── SLURM jobs
├── 2. Learn R for proteomics
│   ├── Beginner R resources
│   ├── Biomedical data analysis
│   └── Quarto reports
├── 3. Proteomics fundamentals
├── 4. Choose a platform
│   ├── Mass spectrometry
│   │   ├── DIA-NN
│   │   └── Spectronaut DirectDIA
│   ├── SomaScan
│   ├── Olink
│   └── NULISA
├── 5. ProtPipe / ProtPipe2
├── 6. Downstream data analysis
├── 7. Example dataset
└── 8. Troubleshooting and reproducibility template
```

## Shared analysis resources

- [Universal Contaminants FASTA — 381 entries](resources/fasta/Universal_Contaminants_381.fasta)
- [Contaminants FASTA citation and integrity information](resources/fasta/README.md)
- [NIH HPC account instructions](https://hpc.nih.gov/docs/accounts.html)

## Edit the handbook and publish GitHub Pages

1. Edit the appropriate `.qmd` page in [`quarto/`](quarto/).
2. From the repository root, run `quarto render quarto` (or click **Render Website** in RStudio).
3. Review the generated website in `docs/`.
4. Commit the updated Quarto source files and generated `docs/` files, then push to `main`.

GitHub Pages publishes the `docs/` folder. The older `rmarkdown/` source is retained temporarily as a migration fallback; new edits should be made in `quarto/`.
