# CARD Proteomics Onboarding

Welcome to the Proteomics Group dry-lab onboarding handbook. This repository helps new members learn the computational side of proteomics: NIH HPC/Biowulf, database searching, R, QC, and downstream analysis.

**Open the rendered handbook:** [CARD Proteomics Onboarding website](https://lzy604.github.io/CARD_proteomics_onboarding/)

> **Scope:** This handbook is for dry-lab analysis only. It does not cover sample preparation or instrument operation. Raw mass-spectrometry files remain on approved NIH/Biowulf or group storage and are not uploaded to GitHub.

## Start here: follow this order

| Step | Module | What you will do |
|---:|---|---|
| Start | [Getting Started](https://lzy604.github.io/CARD_proteomics_onboarding/onboarding.html) | Follow the first-week learning plan and confirm access to required resources. |
| 1 | [NIH HPC and Biowulf](https://lzy604.github.io/CARD_proteomics_onboarding/biowulf.html) | Request an account, learn login/storage basics, and submit a first SLURM job. |
| 2 | [Learn R for Proteomics](https://lzy604.github.io/CARD_proteomics_onboarding/learn-r.html) | Build R, data-wrangling, visualization, and biomedical-analysis skills. |
| 3 | [Learn Proteomics](https://lzy604.github.io/CARD_proteomics_onboarding/learn-proteomics.html) | Understand DIA, DDA, peptides, protein groups, FDR, and QC. |
| 4 | [Database Search](https://lzy604.github.io/CARD_proteomics_onboarding/database-search.html) | Prepare raw files, metadata, FASTA files, and search settings. |
| 5A | [Spectronaut DirectDIA](https://lzy604.github.io/CARD_proteomics_onboarding/spectronaut-directdia.html) | Run the library-free Spectronaut workflow step by step. |
| 5B | [DIA-NN](https://lzy604.github.io/CARD_proteomics_onboarding/database-search.html#dia-nn) | Run or learn the DIA-NN library-free workflow. |
| 6 | [ProtPipe](https://lzy604.github.io/CARD_proteomics_onboarding/protpipe.html) | Perform downstream QC, normalization, statistical analysis, and visualizations. |
| 7 | [Example Dataset](https://lzy604.github.io/CARD_proteomics_onboarding/example-dataset.html) | Practice the complete workflow and compare with expected results. |
| 8 | [Troubleshooting](https://lzy604.github.io/CARD_proteomics_onboarding/troubleshooting.html) | Save the right information and diagnose common problems. |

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
├── 3. Learn proteomics
│   ├── Proteomics basics
│   ├── DDA versus DIA
│   └── Raw files → peptides → proteins
├── 4. Database search
│   ├── Inputs, FASTA, and metadata
│   ├── DIA-NN
│   └── Spectronaut DirectDIA
├── 5. ProtPipe
│   ├── Input and configuration
│   ├── Run on Biowulf
│   └── QC and output review
├── 6. Example dataset
└── 7. Troubleshooting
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
