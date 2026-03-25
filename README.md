# tensorQTL trans-SuSiE Workflow

This repository contains a WDL workflow for running **trans-QTL analysis with SuSiE fine-mapping** using [tensorQTL](https://github.com/broadinstitute/tensorqtl). The workflow tests trans associations between all variants (genome-wide) and a set of phenotypes, then applies SuSiE fine-mapping at a provided list of loci.

## Workflow Overview

**File:** `tensorQTL_trans_susie.wdl`

The workflow consists of a single task (`tensorqtl_trans`) that:
1. Derives the PLINK file base path from the provided `.pgen` file.
2. Runs `python3 -m tensorqtl` in `--mode trans_susie`, which performs genome-wide trans-QTL mapping and SuSiE fine-mapping at specified loci.
3. Outputs a SuSiE results pickle file.

```
tensorqtl_trans_workflow
└── tensorqtl_trans   (runs tensorQTL in trans_susie mode)
```

## Inputs

| Name | Type | Description |
|---|---|---|
| `plink_pgen` | File | PLINK 2 `.pgen` genotype file |
| `plink_pvar` | File | PLINK 2 `.pvar` variant information file |
| `plink_psam` | File | PLINK 2 `.psam` sample information file |
| `phenotype_bed` | File | Phenotype matrix in BED format (bgzipped and tabix-indexed) |
| `covariates` | File | Covariate matrix (tab-separated, samples as columns) |
| `susie_loci` | File | File specifying loci at which SuSiE fine-mapping will be applied |
| `prefix` | String | Output file prefix |
| `maf_threshold` | Float | Minor allele frequency (MAF) filter applied to variants |
| `fdr` | Float? | (Optional) FDR threshold for filtering trans associations |
| `max_effects` | Int | Maximum number of causal effects (L) passed to SuSiE |
| `memory` | Int | Memory to allocate, in GB |
| `disk_space` | Int | Disk space to allocate, in GB |
| `num_threads` | Int | Number of CPU threads |
| `num_gpus` | Int | Number of GPUs (NVIDIA Tesla P100) |
| `num_preempt` | Int | Number of preemptible retries |

## Outputs

| Name | Type | Description |
|---|---|---|
| `qtls` | File | SuSiE results serialized as a Python pickle file (`<prefix>.SuSiE.pickle`) |

## Data Preparation

### Genotype Files (PLINK 2 format)

The workflow requires genotype data in [PLINK 2](https://www.cog-genomics.org/plink/2.0/) format (`.pgen` / `.pvar` / `.psam`). To prepare these files:

1. **Starting from VCF:** Convert using PLINK 2:
   ```bash
   plink2 --vcf input.vcf.gz \
       --make-pgen \
       --out output_prefix
   ```
2. **Filter by MAF** (optional pre-filter; the workflow also applies `maf_threshold` at runtime):
   ```bash
   plink2 --pfile input_prefix \
       --maf 0.01 \
       --make-pgen \
       --out output_prefix_maf_filtered
   ```
3. All three files (`*.pgen`, `*.pvar`, `*.psam`) must be provided as separate WDL inputs.

### Phenotype File (BED format)

The phenotype file must be a **bgzipped, tabix-indexed BED file** compatible with tensorQTL. Each row is a phenotype/gene; each column (after the first four BED columns) is a sample.

Expected format:
```
#chr  start  end  phenotype_id  sample1  sample2  ...
chr1  100    101  ENSG000001    0.5      1.2       ...
```

Steps to prepare:
1. Ensure columns are: `chr`, `start`, `end`, `phenotype_id`, then one column per sample.
2. Sort by chromosome and position.
3. Compress and index:
   ```bash
   bgzip phenotypes.bed
   tabix -p bed phenotypes.bed.gz
   ```
4. Sample order must match the sample order in the PLINK `.psam` file and in the covariates file.

### Covariates File

A tab-separated text file where:
- The first column is the covariate name.
- Remaining columns are sample IDs (matching the phenotype BED and PLINK files).

Example:
```
id       sample1  sample2  ...
PC1      0.01     -0.02    ...
PC2      0.03      0.01    ...
sex      0         1       ...
```

Common covariates include genetic principal components (PCs), PEER factors, sex, and age.

### SuSiE Loci File

A file specifying the genomic loci at which SuSiE fine-mapping will be performed. This is typically derived from a prior trans-QTL scan, containing the significant loci to be fine-mapped. The expected format follows tensorQTL's `trans_susie` mode requirements (see the [tensorQTL documentation](https://github.com/broadinstitute/tensorqtl) for details).

## Runtime

The workflow runs on Google Cloud via [Terra](https://terra.bio/) using the following runtime configuration:

- **Docker image:** `gcr.io/broad-cga-francois-gtex/tensorqtl:latest`
- **GPU:** NVIDIA Tesla P100 (zone: `us-central1-c`)
- **Boot disk:** 25 GB
- **Preemptible:** configurable via `num_preempt`

## Running the Workflow

### On Terra

1. Import the workflow from [Dockstore](https://dockstore.org) (configured via `.dockstore.yml`) or upload `tensorQTL_trans_susie.wdl` directly to your Terra workspace.
2. Create a JSON input file specifying all required inputs (see [Inputs](#inputs) above).
3. Submit the workflow through the Terra UI or the Firecloud API.

### Example Input JSON

```json
{
  "tensorqtl_trans_workflow.tensorqtl_trans.plink_pgen": "gs://your-bucket/genotypes.pgen",
  "tensorqtl_trans_workflow.tensorqtl_trans.plink_pvar": "gs://your-bucket/genotypes.pvar",
  "tensorqtl_trans_workflow.tensorqtl_trans.plink_psam": "gs://your-bucket/genotypes.psam",
  "tensorqtl_trans_workflow.tensorqtl_trans.phenotype_bed": "gs://your-bucket/phenotypes.bed.gz",
  "tensorqtl_trans_workflow.tensorqtl_trans.covariates": "gs://your-bucket/covariates.txt",
  "tensorqtl_trans_workflow.tensorqtl_trans.susie_loci": "gs://your-bucket/susie_loci.txt",
  "tensorqtl_trans_workflow.tensorqtl_trans.prefix": "my_analysis",
  "tensorqtl_trans_workflow.tensorqtl_trans.maf_threshold": 0.01,
  "tensorqtl_trans_workflow.tensorqtl_trans.fdr": 0.05,
  "tensorqtl_trans_workflow.tensorqtl_trans.max_effects": 10,
  "tensorqtl_trans_workflow.tensorqtl_trans.memory": 64,
  "tensorqtl_trans_workflow.tensorqtl_trans.disk_space": 100,
  "tensorqtl_trans_workflow.tensorqtl_trans.num_threads": 4,
  "tensorqtl_trans_workflow.tensorqtl_trans.num_gpus": 1,
  "tensorqtl_trans_workflow.tensorqtl_trans.num_preempt": 2
}
```

## References

- [tensorQTL GitHub](https://github.com/broadinstitute/tensorqtl)
- [SuSiE R package](https://github.com/stephenslab/susieR)
- [PLINK 2](https://www.cog-genomics.org/plink/2.0/)
