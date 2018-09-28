This is a list of all possible parameters for various methods in ANGSD-wrapper

## `BAQ`
### Function
Calculate base alignment quality
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| 0 | Do not calculate BAQ score |
| 1 | Standard BAQ score |
| 2 | Extended BAQ score |
### Methods that use this parameter
 - [Site Frequency Spectrum](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Site-Frequency-Spectrum)
 - [Thetas Estimation](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Thetas)


## `BLOCKSIZE`
### Function
Set the size for each block
### Legal Values
Any integer higher than the linkage disequilibrium
### Methods that use this parameter
 - [Abbababa](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Abbababa)


## `CALL`
### Function
Perform genotype calling
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| 0 | Do **not** call genotypes |
| 1 | Call genotypes |
### Methods that use this parameter
 - [Principle Component Analysis](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Principle-Component-Analysis)

<!--## `CHECK_BAM_HEADERS`
### Methods that use this parameter
 - Abbababa-->

## `DO_ABBABABA`
### Function
Perform Abbababa analysis
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| 1 | Perform Abbababa |
### Methods that use this parameter
 - [Abbababa](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Abbababa)


## `DO_COUNTS`
### Function
Count allele frequencies
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| 0 | Do **not** count allele frequencies |
| 1 | Count allele frequencies
### Methods that use this parameter
 - [Abbababa](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Abbababa)
 - [Ancestral Sequence](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Ancestral-Sequence)


## `DO_FASTA`
### Function
Extract FASTA sequence from BAM file
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| 0 | Do **not** extract FASTA sequence |
| 1 | Extract FASTA sequence by sampling random base at each position |
| 2 | Use the most common base |
| 3 | Use base with highest effective depth |
### Methods that use this parameter
 - [Ancestral Sequence](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Ancestral-Sequence)


## `DO_GENO`
### Function
Call genotypes from genotype likelihoods
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| 1 | Print in major-minor format |
| 2 | Print in *-1*, *0*, *1*, *2* format |
| 4 | Print in allele format |
| 8 | Print all three posteriors |
| 16 | Print posterior of called genotype |
| 32 | Binary posterior |
*__Note:__ These values can be summed to combine output types*
### Methods that use this parameter
 - Genotype
 - [Principle Component Analysis](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Principle-Component-Analysis)
 - [Site Frequency Spectrum](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Site-Frequency-Spectrum)


## `DO_GLF`
### Function
Output genotype likelihood frequency file
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| 1 | Binary file with log 10 likelihoods |
| 2 | Beagle file |
| 3 | Beagle binary file |
| 4 | Flat text file with log 10 likelihoods |
### Methods that use this parameter
 - [Genotype Likelihoods](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Genotype-Likelihoods)
 - [Inbreeding Coefficients](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Inbreeding-Coefficients)


## `DO_MAF`
### Function
Calculate allele frequencies
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| 0 | Calculate per-site frequencies |
| 1 | Frequency with fixed major and minor alleles |
| 2 | Frequency, with fixed major alleles and unknown minor alleles |
| 4 | Frequency from genotype probabilities |
| 8 | AlleleCounts-based methods using known major and minor alleles |
| NB | Suppress file dumping if frequency is negative |
### Methods that use this parameter
 - [Fst Estimations](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/FST)
 - [Genotype Likelihoods](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Genotype-Likelihoods)
 - [Inbreeding Coefficients](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Inbreeding-Coefficients)
 - [Principle Component Analysis](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Principle-Component-Analysis)
 - [Site Frequency Spectrum](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Site-Frequency-Spectrum)
 - [Thetas Estimation](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Thetas)


## `DO_MAJORMINOR`
### Function
Determine major and minor alleles
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| 1 | Infer major and minor from genotype likelihoods |
| 2 | Infer major and minor from allele counts |
| 4 | Use reference allele as major |
| 5 | Use ancestral allele as major |
### Methods that use this parameter
 - [Genotype Likelihoods](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Genotype-Likelihoods)
 - [Inbreeding Coefficients](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Inbreeding-Coefficients)
 - [Principle Component Analysis](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Principle-Component-Analysis)
 - [Site Frequency Spectrum](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Site-Frequency-Spectrum)
 - [Thetas Estimation](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Thetas)


## `DO_POST`
### Function
Calculate the posterior probability
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| 0 | Calculate posterior probability from genotype probabilities |
| 1 | Use the per-site frequency as a prior |
| 2 | Use a uniform prior |
### Methods that use this parameter
 - [Fst Estimations](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/FST)
 - [Genotype Likelihoods](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Genotype-Likelihoods)
 - [Principle Component Analysis](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Principle-Component-Analysis)
 - [Site Frequency Spectrum](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Site-Frequency-Spectrum)


## `DO_SAF`
### Function
Generate site allele frequencies
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| 1 | Calculate site allele frequencies assuming Hardy–Weinberg Equilibrium |
| 2 | Take inbreeding coefficients into account |
| 3 | Use site frequency spectrum as prior distribution |
| 4 | Use genotype probabilities as prior information |
### Methods that use this parameter
 - [Fst Estimations](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/FST)
 - [Site Frequency Spectrum](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Site-Frequency-Spectrum)
 - [Thetas Estimation](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Thetas)


## `GT_LIKELIHOOD`
### Function
Calculate genotype likelihoods
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| 1 | Use SAMTools model for genotype likelihoods |
| 2 | Use GATK model |
| 3 | Use SOAPsnp model |
| 4 | Use SYK model |
### Methods that use this parameter
 - [Genotype Likelihoods](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Genotype-Likelihoods)
 - [Inbreeding Coefficients](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Inbreeding-Coefficients)
 - [Principle Component Analysis](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Principle-Component-Analysis)
 - [Site Frequency Spectrum](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Site-Frequency-Spectrum)
 - [Thetas Estimation](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Thetas)


## `GLOBAL`
### Function
Calculate global Fst values
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| `true` | Calculate global Fst values |
| `false` | Do **not** calculate global Fst values |
### Methods that use this parameter
 - [Fst Estimations](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/FST)


## `K`
### Function
Set the number of assumed populations to estimate Admixture under
### Legal Values
Any integer greater than or equal to 2
### Methods that use this parameter
 - [Admixture Analysis](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Admixture-Analysis)


## `MIN_BASEQUAL`
### Function
Set the minimum base quality
### Legal Values
Any positive integer
### Methods that use this parameter
 - [Abbababa](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Abbababa)
 - [Genotype Likelihoods](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Genotype-Likelihoods)
 - [Inbreeding Coefficients](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Inbreeding-Coefficients)
 - [Site Frequency Spectrum](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Site-Frequency-Spectrum)
 - [Thetas Estimation](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Thetas)


## `MIN_EPSILON`
### Function
Set the minimum root-mean-square deviation between to assume convergence
### Legal Values
Any positive floating point value
### Methods that use this parameter
 - [Inbreeding Coefficients](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Inbreeding-Coefficients)


## `MIN_IND`
### Function
Set the minimum number of individuals required
### Legal Values
Any positive integer
### Methods that use this parameter
 - [Abbababa](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Abbababa)
 - [Fst Estimations](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/FST)\*
 - [Genotype Likelihoods](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Genotype-Likelihoods)
 - [Site Frequency Spectrum](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Site-Frequency-Spectrum)
 - [Thetas Estimation](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Thetas)

*__Note:__ [Fst Estimations](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/FST) have two `MIN_IND` fields, one for each population*


## `MIN_MAF`
### Function
Set the minimum minor allele frequency
### Legal Values
Any positive floating point value
### Methods that use this parameter
 - [Admixture Analysis](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Admixture-Analysis)


## `MIN_MAPQ`
### Function
Set the minimum mapping quality for a base to be used
### Legal Values
Any positive integer
### Methods that use this parameter
 - [Abbababa](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Abbababa)
 - [Genotype Likelihoods](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Genotype-Likelihoods)
 - [Inbreeding Coefficients](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Inbreeding-Coefficients)
 - [Site Frequency Spectrum](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Site-Frequency-Spectrum)
 - [Thetas Estimation](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Thetas)


## `N_CORES`
### Function
Set the number of threads and cores to be used by ANGSD-wrapper
### Legal Values
Any positive integer less than or equal to the number of CPU cores on your system
### Methods that use this parameter
 - [Abbababa](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Abbababa)
 - [Admixture Analysis](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Admixture-Analysis)
 - [Genotype Likelihoods](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Genotype-Likelihoods)
 - [Inbreeding Coefficients](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Inbreeding-Coefficients)
 - [Principle Component Analysis](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Principle-Component-Analysis)
 - [Site Frequency Spectrum](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Site-Frequency-Spectrum)
 - [Thetas Estimation](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Thetas)


## `N_SITES`
### Function
Set the maximum number of sites to use for Principal Component Analysis
### Values
Any positive integer
### Methods that use this parameter
 - [Principle Component Analysis](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Principle-Component-Analysis)


## `NORM`
### Function
Normalize by allele frequency
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| 0 | Do **not** normalize by allele frequency |
| 1 | Normalize by allele frequency |
### Methods that use this parameter
 - [Principle Component Analysis](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Principle-Component-Analysis)


## `OVERRIDE`
### Function
Overwrite any previously generated results
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| `true` | Overwrite previous results |
| `false` | Do **not** overwrite previous results |
### Methods that use this parameter
 - [Fst Estimations](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/FST)
 - [Inbreeding Coefficients](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Inbreeding-Coefficients)
 - [Site Frequency Spectrum](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Site-Frequency-Spectrum)
 - [Thetas Estimation](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Thetas)


## `POST_CUTOFF`
### Function
Set the minimum posterior value for calling genotypes
### Legal Values
Any positive floating point value
### Methods that use this parameter
 - [Genotype Likelihoods](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Genotype-Likelihoods)


## `REMOVE_TRANS`
### Function
Remove transitions from sample
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| 0 | Use all reads |
| 1 | Remove transitions |
### Methods that use this parameter
 - [Abbababa](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Abbababa)


## `SEED`
### Function
Set a seed value for creating approximate inbreeding coefficients
### Legal Values
Any positive integer or `$RANDOM`
### Methods that use this parameter
 - [Inbreeding Coefficients](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Inbreeding-Coefficients)


## `SLIDING_WINDOW`
### Function
Perform sliding window Thetas calculations
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| `true` | Use a sliding window |
| `false` | Do **not** use a sliding window |
### Methods that use this parameter
 - [Thetas Estimation](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Thetas)


## `SNP_PVAL`
### Function
Set the maximum *p*-value for polymorphic sites
### Legal Values
Any positive floating point value
### Methods that use this parameter
 - [Genotype Likelihoods](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Genotype-Likelihoods)
 - [Inbreeding Coefficients](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Inbreeding-Coefficients)


## `STEP`
### Function
Set the step size for sliding window analysis
### Legal Values
Any positive integer
### Methods that use this parameter
 - [Fst Estimations](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/FST)
 - [Thetas Estimation](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Thetas)


## `UNIQUE_ONLY`
### Function
Use only uniquely-mapped reads
### Legal Values
| Possible value | Meaning |
| -------------- | ------- |
| 0 | Do **not** restrict to uniquely-mapped reads |
| 1 | Restrict analysis to uniquely-mapped reads |
### Methods that use this parameter
 - [Abbababa](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Abbababa)
 - [Genotype Likelihoods](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Genotype-Likelihoods)
 - [Site Frequency Spectrum](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Site-Frequency-Spectrum)
 - [Thetas Estimation](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Thetas)


## `WIN`
### Function
Set the sliding window size
### Legal Values
Any positive integer
### Methods that use this parameter
 - [Fst Estimations](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/FST)
 - [Thetas Estimation](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Thetas)
