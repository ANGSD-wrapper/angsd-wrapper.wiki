This method calculates inbreeding coefficients using [ngsF](https://github.com/fgvieira/ngsF). Please see the [paper](http://genome.cshlp.org/content/23/11/1852.full) for full details on the method.

## Basic Usage

To run this method, use the following command

```shell
angsd-wrapper Inbreeding Inbreeding_Coefficients_Config
```

where `Inbreeding_Coefficients_Config` is the full path to the configuration file for the 2D site frequency spectrum and Fst estimations.

## Input files

All inputs should be specified in `Inbreeding_Coefficients_Config`.

## Common Variables
This method does make use of [`Common_Config`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Common-Config), those that are used are listed below:

| Variable | Function |
| -------- | -------- |
| `SAMPLE_LIST` <br /> `GROUP_SAMPLES` on `dev` | A list of samples to be used in calculations |
| `ANC_SEQ` | Path to ancestral sequence |
| `REF_SEQ` | Path to reference sequence |
| `PROJECT` | Name given to all outputs in ANGSD-wrapper |
| `SCRATCH` | Place to store files, the full path is `SCRATCH/PROJECT/Inbreeding_Coefficients` |
| `REGIONS` | Limit the scope of ANGSD-wrapper to certain regions |

## Method-Specific Variables
This method has *no* method-specifc variables

## Method Parameters
The parameters for this method can be tweaked as necessary, they have been set for optimal generalized function:

| Parameter | Function |
| --------- | -------- |
| [`MIN_BASEQUAL`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#min_basequal) | Minimum base quality score |
| [`GT_LIKELIHOOD`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#gt_likelihood) | Estimates genotype likelihoods |
| [`DO_GLF`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#do_glf) | Specify the output filetype |
| [`MIN_MAPQ`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#min_mapq) | Minimum base mapping quality |
| [`N_CORES`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#n_cores) | Number of cores to use, please do not set above the limits of your system |
| [`DO_MAJORMINOR`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#do_majorminor) | Estimate major/minor alleles |
| [`DO_MAF`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#do_maf) | Calculate per-site frequencies |
| [`SNP_PVAL`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#snp_pval) | P-value cutoff for calling SNPs |
| [`OVERRIDE`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#override) | If `true`, will recalculate files that already exist |
| [`MIN_EPSILON`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#min_epsilon) | Epsilon value for EM converging |
| [`SEED`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#seed) | Set the seed value, uses the random number generator by default |

## Output files

| Naming Scheme | Contents |
| ------------- | -------- |
| `PROJECT.approx_indF` | Results from approximate EM calculation, used as a prior for full EM |
| `PROJECT.approx_indF.pars` | Results from approximate EM calculation in binary format |
| `PROJECT.mafs.gz` | Minor allele frequencies |
| `PROJECT.indF` | Inbreeding coefficients |
| `PROJECT.indF.pars` | Inbreeding coefficients in binary format |

Final results are in the `*.indF` file. Files labeled `*.approx.indF` are rough estimate files to speed up analysis in the full EM step of the calculation.
