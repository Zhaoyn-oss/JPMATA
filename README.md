# JPMATA

**Joint Modeling of Paired Metagenomic and Metatranscriptomic Data for Microbial Abundance and Transcriptional Activity Analysis**

## Overview

Changes in microbial transcript abundance can arise from shifts in genomic abundance, transcriptional activity, or both. Metatranscriptomic (MTX) data alone cannot distinguish these sources. JPMATA jointly models paired metagenomic (MGX) and MTX count data to separate them, providing estimates and statistical inference for three effects per taxon:

| Effect | Meaning | Question |
|---|---|---|
| **DA** | Differential MGX abundance | Does the genomic abundance of the taxon change? |
| **TA** | Differential transcriptional activity | Does its transcription change relative to its genomic abundance? |
| **DE** | Differential MTX expression | Does its total transcript abundance change? |

On the log scale, the three effects are related by **DE = DA + TA**. A taxon can therefore have opposing DA and TA effects that cancel out and are missed by DE analysis alone.

JPMATA supports:

- cross-sectional and longitudinal (repeated-measures) designs
- binary and continuous exposures
- covariate adjustment

## Installation

```r
# install.packages("remotes")
remotes::install_github("Zhaoyn-oss/JPMATA")
```

## Usage

```r
library(JPMATA)

# Cross-sectional design
fit <- JPMATA(
  R = mtx_counts,        # MTX count matrix
  G = mgx_counts,        # MGX count matrix
  metadata = metadata,   # sample-level data
  fix_formula = "exposure + covariate"
)

# Longitudinal design with a subject-specific random intercept
fit <- JPMATA(
  R = mtx_counts,
  G = mgx_counts,
  metadata = metadata,
  fix_formula = "exposure + covariate",
  rand_formula = "(1 | subject)"
)
```

See `?JPMATA` for all arguments and the output format.

## Citation

Manuscript in preparation.

 
