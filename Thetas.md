This method estimates Thetas values and other neutrality statistics. Please see [ANGSD](http://popgen.dk/angsd/index.php/Tajima) for full details on this method.

___
> ## Note:
> This method requires output from the [site frequency spectrum](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Site-Frequency-Spectrum) to run

> Please calculate a site frequency spectrum before estimating Thetas

___

## Basic Usage

To run this method, use the following command

```shell
angsd-wrapper Thetas Thetas_Config
```

where `Thetas_Config` is the full path to the configuration file for the site frequency spectrum.

## Input files

All inputs should be specified in `Thetas_Config`.

## Common Variables
This method does make use of [`Common_Config`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Common-Config), those that are used are listed below:

| Variable | Function |
| -------- | -------- |
| `SAMPLE_LIST` <br /> `GROUP_SAMPLES` on `dev` | A list of samples to be used in calculations |
| `SAMPLE_INBREEDING` <br /> `GROUP_INBREEDING` on `dev` | A list of inbreeding coefficients, where each line here corresponds to a line in `SAMPLE_LIST` or `GROUP_SAMPLES` on `dev` |
| `ANC_SEQ` | Path to ancestral sequence |
| `PROJECT` | Name given to all outputs in ANGSD-wrapper |
| `SCRATCH` | Place to store files, the full path is `SCRATCH/PROJECT/Thetas` |
| `REGIONS` | Limit the scope of ANGSD-wrapper to certain regions |

## Method-Specific Variables
This variable is specific to this method:

| Variable | Function |
| -------- | -------- |
| `PEST` | The [site frequency spectrum](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Site-Frequency-Spectrum) file, this should be the `DerivedSFS` file |

## Method Parameters
The parameters for this method can be tweaked as necessary, they have been set for optimal generalized function:

| Parameter | Function |
| --------- | -------- |
| [`DO_SAF`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#do_saf) | Creates a site frequency spectrum |
| [`UNIQUE_ONLY`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#unique_only) | Use uniquely mapped reads only |
| [`MIN_BASEQUAL`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#min_basequal) | Minimum base quality score |
| [`BAQ`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#baq) | Adjust Q scores around indels |
| [`MIN_IND1`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#min_ind) | Minimum number of individuals needed to use this site |
| [`GT_LIKELIHOOD`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#gt_likelihood) | Estimates genotype likelihoods |
| [`MIN_MAPQ`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#min_mapq) | Minimum base mapping quality |
| [`N_CORES`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#n_cores) | Number of cores to use, please do not set above the limits of your system |
| [`DO_MAJORMINOR`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#do_majorminor) | Estimate major/minor alleles |
| [`DO_MAF`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#do_maf) | Calculate per-site frequencies |
| [`OVERRIDE`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#override) | If `true`, will recalculate files that already exist |
| [`SLIDING_WINDOW`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#sliding_window) | Enable sliding window analysis |
| [`WIN`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#win) | Window size for sliding window analysis |
| [`STEP`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#step) | Step size for sliding window analysis |

## Output files

| Naming Scheme | Contents |
| ------------- | -------- |
| `PROJECT_Diversity.arg` | Details of arguments |
| `PROJECT_Diversity.mafs.gz` | Minor allele frequencies |
| `PROJECT_Diversity.thetas.gz` | Diversity statistics |
| `PROJECT_Diversity.thetas.gz.bin` | Binary index of diversity statistics |
| `PROJECT_Diversity.thetas.gz.idx` | Index of diversity statistics |
| `PROJECT_Diversity.thetas.gz.pestPG` | Final Thetas estimations |

### Visualization

`PROJECT.thetas.graph.me` can be visualized with the Shiny graphing interface. A web browser with a graphical user interface is required.
