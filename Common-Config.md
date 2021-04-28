The `Common_Config` file holds variables that are used by multiple methods in ANGSD-wrapper:

| Variable | Function |
| -------- | -------- |
| `GROUP_SAMPLES` | A list of samples to be used in calculations |
| `GROUP_INBREEDING` | A list of inbreeding coefficients, where each line here corresponds to a line in `GROUP_SAMPLES` |
| `ANC_SEQ` | Path to ancestral sequence |
| `REF_SEQ` | Path to reference sequence |
| `PROJECT` | Name given to all outputs in ANGSD-wrapper |
| `SCRATCH` | Place to store files, the full path is `SCRATCH/PROJECT/<name of method>` |
| `REGIONS` | Limit the scope of ANGSD-wrapper to certain regions |
| [`UNIQUE_ONLY`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#unique_only) | Use uniquely mapped reads only |
| [`MIN_BASEQUAL`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#min_basequal) | Minimum base quality score |
| [`BAQ`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#BAQ) | Calculate base alignment quality |
| [`MIN_IND`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#min_ind) | Minimum number of individuals needed to use each site |
| [`GT_LIKELIHOOD`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#gt_likelihood) | Calculate genotype likelihoods
| [`MIN_MAPQ`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#min_mapq) | Minimum base mapping quality |
| [`N_CORES`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#n_cores) | Number of cores to use, please do not set above the limits of your system |
| [`DO_MAJORMINOR`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#do_majorminor) | Determine major and minor alleles |
| [`DO_GENO`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#do_geno) | Call genotypes from genotype likelihoods. See [this](http://www.popgen.dk/angsd/index.php/Genotype_calling) for further information. |
| [`DO_MAF`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#DO_MAF) |
| [`DO_POST`](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Parameters#DO_POST) | Calculates posterior probabilities |
