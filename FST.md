# Fst Estimations

---
> **NOTE:** There are two different methods for estimating *F*<sub>ST</sub> with ANGSD-wrapper <br />
> The first method uses [ANGSD](http://www.popgen.dk/angsd/index.php/Main_Page). This method does not have a visualization aspect <br />
> The second method uses [ngsPopGen](https://github.com/mfumagalli/ngsPopGen), and has a visualization aspect with Shiny graphing <br />
> To use ANGSD *F*<sub>ST</sub>, please use the following command from within the ANGSD-wrapper directory:
> ```shell
git checkout master
>```
> To use ngsPopGen Fst, please run the following command from within the ANGSD-wrapper directory
> ```shell
git checkout ngsPopGen_Fst
>```

This method estimates *F*<sub>ST</sub> using [ANGSD](http://www.popgen.dk/angsd/index.php/Main_Page). Please see ANGSD's [tutorial page](http://popgen.dk/angsd/index.php/Fst) for full details. When using [ngsPopGen](https://github.com/mfumagalli/ngsPopGen) for calculating *F*<sub>ST</sub>, please see ngsPopGen's [documentation](https://github.com/mfumagalli/ngsPopGen#ngsfst) for full details.

## Basic Usage

To run this method, use the following command

```shell
angsd-wrapper Fst FST_Config
```

where `FST_Config` is the full path to the configuration file for the *F*<sub>ST</sub> estimations.

When using ngsPopGen for Fst estimations, use the following command

```shell
angsd-wrapper 2DSFS 2DSFS_Fst_Config
```

where `2DSFS_Fst_Config` is the full path to the configuration file for the *F*<sub>ST</sub> estimations.

## Input files

All inputs should be specified in `FST_Config` or `2DSFS_Fst_Config`.

## Common Variables
This method uses [`Common_Config`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Common-Config). Variables and their functions are listed below:

| Variable | Function |
| -------- | -------- |
| `ANC_SEQ` | Path to ancestral sequence |
| `REF_SEQ` | Path to reference sequence |
| `PROJECT` | Name given to all outputs in ANGSD-wrapper |
| `SCRATCH` | Place to store files, the full path is `SCRATCH/PROJECT/Fst` |
| `REGIONS` | Limit the scope of ANGSD-wrapper to certain genomic regions |

## Method-Specific Variables
These variables are specific to this method:

| Variable | Function |
| -------- | -------- |
| `GROUP_1` | The name of the first population |
| `G1_SAMPLE_LIST` <br /> `G1_SAMPLES` on `dev` | A list with the full file path to all BAM files in `GROUP_1`|
| `G1_INBREEDING` | A list of inbreeding coefficients for `GROUP_1` |
| `GROUP_2` | The name of the second population |
| `G1_SAMPLE_LIST` <br /> `G2_SAMPLES` on `dev` | A list with the full file path to all BAM files in `GROUP_2`|
| `G2_INBREEDING` | A list of inbreeding coefficients for `GROUP_2` |

## Method Parameters

The parameters for this method can be tweaked as necessary, they have been set for optimal generalized function:

| Parameter | Function |
| --------- | -------- |
| [`DO_SAF`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#do_saf) | Creates a site frequency spectrum |
| [`UNIQUE_ONLY`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#unique_only) | Use uniquely mapped reads only |
| [`MIN_BASEQUAL`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#min_basequal) | Minimum base quality score |
| [`BAQ`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#baq) | Adjust Q scores around indels |
| [`MIN_IND1`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#min_ind) | Minimum number of individuals in `GROUP_1` needed to use this site |
| [`MIN_IND2`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#min_ind) | Minimum number of individuals in `GROUP_2` needed to use this site |
| [`GT_LIKELIHOOD`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#gt_likelihood) | Estimates genotype likelihoods |
| [`MIN_MAPQ`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#min_mapq) | Minimum base mapping quality |
| [`N_CORES`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#n_cores) | Number of cores to use, please do not set above the limits of your system |
| [`DO_MAJORMINOR`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#do_majorminor) | Estimate major/minor alleles |
| [`DO_MAF`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#do_maf) | Calculate per-site frequencies |
| [`DO_POST`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#do_post) | Calculate the posterior probability using per-site frequencies |
| [`BLOCKSIZE`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#blocksize) | Number of sites in each chunk |
| [`OVERRIDE`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#override) | If `true`, will recalculate files that already exist |
| `RELATIVE` ] | Set if input are absolute counts or relative frequencies, *used with ngsPopGen only* |
| `MAX_LIKE` ] | Method for computing maximum likelihood estimate, *used with ngsPopGen only* |

## Output files

| Naming Scheme | Contents |
| ------------- | -------- |
| `GROUP_1_Intergenic.arg` | Details of arguments for `GROUP_1` |
| `GROUP_1_Intergenic.saf[.gz]` | Site frequency data for `GROUP_1` in old (`.saf`) and new (`saf.gz`) formats |
| `GROUP_1_Intergenic.saf.idx` | Index of site frequency data for `GROUP_1` |
| `GROUP_1_Intergenic.mafs.gz` | Minor allele frequencies for `GROUP_1` |
| `GROUP_1_Intergenic.saf.pos.gz` | Position data of the saf file `GROUP_1` |
| `GROUP_2_Intergenic.arg` | Details of arguments for `GROUP_2` |
| `GROUP_2_Intergenic.saf[.gz]` | Site frequency data for `GROUP_2` in old (`.saf`) and new (`saf.gz`) formats |
| `GROUP_2_Intergenic.saf.idx` | Index of site frequency data for `GROUP_2` |
| `GROUP_2_Intergenic.mafs.gz` | Minor allele frequencies for `GROUP_2` |
| `GROUP_2_Intergenic.saf.pos.gz` | Position data of the saf file for `GROUP_2` |
| `shared.pos` | Overlapping sites of both groups |
| `2DSFS_Intergenic.GROUP_1.GROUP_2.sfs` | 2DSFS results |
| `GROUP_1.GROUP_2.spectrum.txt` | The prior spectrum data for *F*<sub>ST</sub> estimations |
| `GROUP_1.GROUP_2.fst` | Fst results in a tab-delimited table|

The `2DSFS_Intergenic.GROUP_1.GROUP_2.sfs` file will contain the 2DSFS results in matrix form. More recent versions of ANGSD automatically calculate 2DSFS on intersecting regions.

The .fst outfile will contain results in a tab-delimited file with columns "A, AB, f, FST, Pvar; where A is the expectation of genetic variance between populations, AB is the expectation of the total genetic variance, f is the correcting factor for the ratio of expectations, *F*<sub>ST</sub> is the per-site *F*<sub>ST</sub> value, Pvar is the probability for the site of being variable" ([mfumagalli](https://github.com/mfumagalli/ngsPopGen)). There are no headers in the `.fst` outfile.

## Visualization

ANGSD *F*<sub>ST</sub> does not have visualization.

***

# ngsFST

This method estimates *F*<sub>ST</sub> with [ngsPopGen](https://github.com/mfumagalli/ngsPopGen). This method includes a Shiny graphing interface. To use this method, please run the following command:

```
git checkout ngsPopGen_Fst
```

You will have to run *F*<sub>ST</sub> from this branch to generate files that can be visualized with the Shiny graphing interface.

## Output files

| Naming Scheme | Contents |
| ------------- | -------- |
| `GROUP_1_Intergenic.arg` | Details of arguments for `GROUP_1` |
| `GROUP_1_Intergenic.saf[.gz]` | Site frequency data for `GROUP_1` in old (`.saf`) and new (`saf.gz`) formats |
| `GROUP_1_Intergenic.saf.idx` | Index of site frequency data for `GROUP_1` |
| `GROUP_1_Intergenic.mafs.gz` | Minor allele frequencies for `GROUP_1` |
| `GROUP_1_Intergenic.saf.pos.gz` | Position data of the saf file `GROUP_1` |
| `GROUP_2_Intergenic.arg` | Details of arguments for `GROUP_2` |
| `GROUP_2_Intergenic.saf[.gz]` | Site frequency data for `GROUP_2` in old (`.saf`) and new (`saf.gz`) formats |
| `GROUP_2_Intergenic.saf.idx` | Index of site frequency data for `GROUP_2` |
| `GROUP_2_Intergenic.mafs.gz` | Minor allele frequencies for `GROUP_2` |
| `GROUP_2_Intergenic.saf.pos.gz` | Position data of the saf file for `GROUP_2` |
| `shared.pos` | Overlapping sites of both groups |
| `2DSFS_Intergenic.GROUP_1.GROUP_2.sfs` | 2DSFS results |
| `GROUP_1.GROUP_2.spectrum.txt` | The prior spectrum data for *F*<sub>ST</sub> estimations |
| `GROUP_1.GROUP_2.fst` | Fst results in a tab-delimited table|

The `2DSFS_Intergenic.GROUP_1.GROUP_2.sfs` file will contain the 2DSFS results in matrix form. More recent versions of ANGSD automatically calculate 2DSFS on intersecting regions.

The .fst outfile will contain results in a tab-delimited file with columns "A, AB, f, FST, Pvar; where A is the expectation of genetic variance between populations, AB is the expectation of the total genetic variance, f is the correcting factor for the ratio of expectations, *F*<sub>ST</sub> is the per-site *F*<sub>ST</sub> value, Pvar is the probability for the site of being variable" ([mfumagalli](https://github.com/mfumagalli/ngsPopGen)). There are no headers in the `.fst` outfile.

## Visualization

`GROUP_1.GROUP_2.fst` can be visualized with the Shiny graphing interface. A web browser with a graphical user interface is required.
