Documentation pipeline

# DIPLOTOPIA Pipeline

The development of this pipeline started out to be able to analyze _Saprolegnia Parasitica_ genetic data.
The pipeline will (we hope) be further developped as other needs to study diploid organisms arise.

The purpose of the current track implemented in the pipeline is to help and guide the steps leading to variant calling on a poplation of diploid organism  

- do and determine what is the best assembly possible for a (diploid) organism you never worked with, previously (or not well studied). This means testing different assembly methods, to obtain the best possible assembly given the data at hand.
- Choosing, cleaning and then using the best haploid assembly to detect variants within a population of genomes from the same species.

To do so we have developped several tracks (workflows), some of which might have different options (sub-workflows) that can be activated or deactivated.

## Available Tracks (and status)

- Track ? subworflows to detect and remove eventual contaminants from the data:
  - from raw reads: for short and long reads, **PURELY_RAW (TODO)**
  - from assemblies: TRACK XX (TODO) **FILTER_CONTIGS**
- Track where you can launch different assemblies from the same raw data : **TRYSSEMBLY** (Not functional generally yet: to finish assemble)
- Assembly comparison : evaluation to guide choice of which assembly to use for further analyses: **COMPASS** which includes coverage, contiguity and missassemblies and completness evaluation <!-- could further add after syntheny or other stuff, and better summaries-->
- Retaining the haploid part of an assembly: **HAPLOPURGE** allows to ensure that only one haploid genome is retained for variant calling (recommended to run COMPASS after if your purpose is done for variant calling)
- variant calling on an haploid genome, Variants At Regions Where Reference Reads Uniquely Map, approach developped for Saprolegnia : **VARWRRUM** (Not functional generally yet: to finish variant calling)

See also:

- General recommended workflow of the pipeline ![DIPLOTOPIA overview](./DIPLOTOPIA_overview.drawio) <!-- set link to file --
- Details workflow, subworkflow and modules ![pipeline_workflows.drawio](saprogit/pipeline_workflows.drawio) <!-- set link to file -->

### 1. PURELY_RAW: Cleaning raw reads from eventual contaminants (STATUS: DEV)
Pre-assembly. Detection and filtering out (optional) of contaminated reads, prior to assembly. 
<!-- Description 

#### Tools used in this track and references

References
Repositories
Manuals and other resources

-->

### 2. TRYSSEMBLY: Testing different assembly methods (STATUS: DEV)

As per today, assemblies are a model of an organisms' genome, not the truth! 
Testing different assemblies methods (or assemblers) might serve your purpose. Indeed, some assemblers will perform better with some organisms, while some better is other organisms. Moreover, depending on what is the ultimate goal for you to do an assembly (eg. syntheny comparison of organisms belonging to the same species, copy number variation, variant calling ....) then some methods might serve your ultimate goal better than others. 

As it is difficult to predict what will work best (at least for me), then it might be usefull to try different methods rapidely. Here is a track that aims to give you some assembly options. 

(Note that this track is expected to growth .... when the need arise). 

Currently the methods we are using here are: 


- NECAT : from NECAT assembler specialized for long reads (nanopore), [NECAT ARTICLE](https://www.nature.com/articles/s41467-020-20236-7) and [NECAT TOOL repository](https://github.com/xiaochuanle/NECAT)
- MASURCA : from MASURCA genome assembler, an hybrid assembler, [MASURCA FIRST ARTICLE](https://academic.oup.com/bioinformatics/article/29/21/2669/195975), [MASURCA HYBRID ARTICLE](https://genome.cshlp.org/content/27/5/787) and [MASURCA TOOL repository](https://github.com/alekseyzimin/masurca)

<!-- Description 

#### Tools used in this track and references

References
Repositories
Manuals and other resources

-->

-------------------------------------------------------------------

### 3. FILTER_CONTIGS (STATUS: FUNCTIONAL)

Optional track. **Filters out contigs/scaffolds from assemblies, when those are not detected as belonging to a "positive" filtering criteria (eg. organism of interest). Employed for removal of contaminated contigs from assemblies.**
Main output: decontaminated asembly sequence

![FILTER_CONTIGS track overview](./files/FILTER_CONTIGS.drawio.svg)

This track uses [seqkit](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0163962) software to split assemblies into the set of contigs for each sample, allowing high parallelization of the [blastn] taxonomical comparison of each contig. 
Blastn is used to detect a maximum of 5 matches and to provide the taxonomical identification of those matches.

The blastn taxonomical results are then collated and used to filter out likely contaminant contig using the R-quarto script `diplotopia/bin/contigs_taxo_overview_filter.qmd`. 

A "positive filter" expression (rlang) is provided by the user. Any taxonomy that is not reflected within the positive filter will be considered as contaminant. We aimed to make the choice of this expression as flexible as possible. It is eg. possible to use an expression composed of several taxonomic ranks, ensuring that we can fine tune the filtering step to obtain a "decontaminated" assembly.

<!-- TODO check how the expression is build -->
See [Filtering contigs explanations](./Filtering_contigs.md) for more details about the filtering process strategy.

See also [Installation##Obtain_necessary_external databases], as this track require database/files to be pre-downloaded.

References
- [SEQKIT article](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0163962)
- [BLAST article](https://pubmed.ncbi.nlm.nih.gov/20003500/) <!-- this is the tool, where is the science ? -->
- [R](https://cran.r-project.org/)
- [Quarto](https://quarto.org/)

 <!-- TODO session info / packages used in R script -->

Repositories
- [SEQKIT repository](https://github.com/shenwei356/seqkit/releases)

Manuals and other resources
- [NCBI Blast help](https://blast.ncbi.nlm.nih.gov/doc/blast-help/)

-------------------------------------------------------------------

### 4. COMPASS: Comparing assemblies (STATUS: FUNCTIONAL) 

This track aims to provide statistical information allowing to compare assemblies, in order to be able to make informed choice about which assembly you will use for the rest of your analyses, this depending of your purpose / criteria. 

![COMPASS track overview](./files/COMPASS.drawio.svg)

The tracks provide statistical information (main output) about: 
- coverage (base coverage : deeph) (QUALIMAP) with results summarized with (MULITQC)
- contiguity and coverage genome (relative to a given reference genome, which can be either one assembly you select or an external assembly, or both) (QUAST)
- completeness (BUSCO): it is possible to use one or several sets of markers. 
> Eg. if no specific marker are developed for the lineage that is your object of interest, you can chose to use markers from several lineages for the comparison, and see which will provide the most informative completness informaiton. 

A summary table for completness (BUSCO) is generated using a R-quarto script (see diplotopia/bin/busco_summary.qmd) at the end of the track. 

Note that it is also possible to run FILTER_CONTIGS track in COMPASS, this is for convenience during rerun, and when you are sure you have defined your filtering expression correctly. 

<!-- TODO put this part as optional ! in the pipeline-->
Eventual contamination of the assemblies is checked using a kmer approach (KRAKKEN2). Note that this information is purly indicative (and a deviation of normal KRAKEN2 usage). Moreover if the organism that you are interested in in NOT included in the kraken database that is used, this will most certainly report errorneous taxon content. 

See also [Installation##Obtain_necessary_external databases], as this track require a kraken database to be either downloaded or created specifically for your analysis. 
<!-- TODO check that the infor is available and correct here -->

References

- [BUSCO article](https://academic.oup.com/bioinformatics/article/31/19/3210/211866)
- [QUAST article](https://academic.oup.com/bioinformatics/article/29/8/1072/228832)
- [QUALIMAP article](https://academic.oup.com/bioinformatics/article/28/20/2678/206551)
- [MULTIQC article](https://academic.oup.com/bioinformatics/article/32/19/3047/2196507)
- [SAMTOOLS article](https://academic.oup.com/gigascience/article/10/2/giab008/6137722?login=false)
- [MINIMAP article](https://academic.oup.com/bioinformatics/article/34/18/3094/4994778)
- [BWA-MEM article](https://arxiv.org/abs/1303.3997)
- [KRAKEN2 article](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1891-0)

Repositories

- [QUAST repository](https://github.com/ablab/quast)
- [QUALIMAP repository](https://bitbucket.org/kokonech/qualimap/commits/branch/master)
- [BUSCO repository](https://gitlab.com/ezlab/busco)
- [MULTIQC repository](https://github.com/MultiQC/MultiQC)
- [SAMTOOLS repository](https://github.com/samtools/samtools)
- [MINIMAP repository](https://github.com/lh3/minimap2)
- [BWA repository](https://github.com/lh3/bwa)
- [KRAKEN2 repository](https://github.com/DerrickWood/kraken2)

<!-- TODO need to add pavian ? make a pavian like output -->

Manuals and other resources

- [BUSCO manual](https://busco.ezlab.org/busco_userguide.html#installation-with-docker)

-------------------------------------------------------------------

### 5. HAPLOPURGE (STATUS: FUNCTIONAL) 

**! Currently only for long reads**

<!-- TODO  make it available for short reads (prioritized long reads because was was most likely used for obtaining good reference) -->

The purpose of this track is to clean the chosen assembly to optain an haploid representation of the genome of a diploid organism. Ie, we aim to optain an haploid representation of the genome of a diploid organism. 
This haploid representation (HaploSSembly) will then be used to call variants (or any other aim where it fits) of diploid organisms, allow allowing to determine the genotype at each haploid locus. 
Main output: HaploSSembly (Haploid Assembly)

The original assembly, provided as input, is inspected for eventual chimera/missassembly contigs, junk (potential low copy number contaminants), repeats and haplotigs using [purge haplotigs]((https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-018-2485-7)) software. 
<!-- TODO re-read paper: define better  --> 


![HAPLOPURGE track overview](./files/HAPLOPURGE.drawio.svg)

First, reads are mapped (using MINIMAP) to the (decontaminated) assembly <!-- if you provide it as input - should be -->. Purge Haplotigs software allows to draw an histogram that allows to evaluate the coverage of the haploid and diploid parts of the genome, which allows to determine three coverage thresholds low, mid (between the haploid and diploid pics) and high that Purge Haploitigs software will further used to attemps to classify contigs as haploid VS diploid, poliploid (eg. small repeats) or chimeric/artificial contigs, this on the basis of the proportion of haploid and diploid coverage for each contig. 
<!-- TODO understand better and recheck info, and reformulate -->

Based on this classification, haplotigs and other ambiguous contigs are discared from the original input assembly.

<!-- TODO  : THINK 
NB: it also allow, by examining the difference to the completeness and size of the assembly previously obtained, to evaluate how many alleles were assembled separately 
- would be an estimate
- eg can have chimeaa / remove the complete version instead of incomplete version of a gene ? 
? could it be used to provide a general idea of polymorphism at the level it was given before for sapro ? hein ... brrr 
-->

See also [HAPLOPURGE choices](./explanations/Haplopurge_choices.md)

References

- [purge haplotigs article](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-018-2485-7) 
- [MINIMAP article](https://academic.oup.com/bioinformatics/article/34/18/3094/4994778)

Repositories
- [purge haplotigs repository](https://bitbucket.org/mroachawri/purge_haplotigs/src/master/) 
- [MINIMAP repository](https://github.com/lh3/minimap2)
 
Manuals and other resources

-------------------------------------------------------------------

### 6. VARWRRUM: Variants At Regions Where Reference Reads Uniquely Map (STATUS: FUNCTIONAL)

This track prepares the reference (an HaploSSembly / haploid genome assembly) and samples for variant calling. Then it does statistical variant calling (using FreeBayes software), does variant filtering and variant normalisation of called variants; this for each sample individually but also for all samples considered as a single population.  
Main output: normalised vcf file

![VARWRRUM track overview](./files/VARWRRUM.drawio.svg)


The detailed track descriptions is provided [here](./explanations/VARWRRUM_choices.md). 
In short, the reference is softmasked, at least for low complexity regions, 
<!-- TODO implement rest ? --> 
the reads of each sample (diploid) <!-- TODO remove the polyploid option or keep as is ? --> 
are mapped to it, and variants are called for each sample and globaly as a population, using solely reads that are uniquely mapped, this with [Freebayes software](). Variants are filtered, ensuring that solely variants of good quality are retained, and 
normalised, which allow to compare position of the call between samples. 
<!-- TODO read more about normalisation variants, should also maybe add phasing here? -->

We implemented different statistics calculation (coverage, presence of mapping tags) at the different stages (pre, during, and after)
variant calling and filtering. 

As mentioned in [FREEBAYES repository](https://github.com/freebayes/freebayes), 
> "Users are encouraged to examine their output and both variants which are retained and those they filter out".

We certainly encorage this practice, as this will allow to adjust filtering criteria, and might also hint about improvement to be gained at the reads mapping filtering and/or assembly masking stages. 


References
- [Trim Galore citat](https://doi.org/10.5281/zenodo.5127899)
- [BWA-MEM article](https://arxiv.org/abs/1303.3997)
- [SAMTOOLS article](https://academic.oup.com/gigascience/article/10/2/giab008/6137722?login=false)
- [SEQKIT article](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0163962)
- [BBTools/BBmask article](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0185056)
- [VT article](https://academic.oup.com/bioinformatics/article/31/13/2202/196142)
- [FREEBAYES article](https://arxiv.org/abs/1207.3907)
- [purge haplotigs article](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-018-2485-7)
- [BCFtools article](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3198575/)

Repositories
- [Trim Galore repository](https://github.com/FelixKrueger/TrimGalore)
- [BWA repository](https://github.com/lh3/bwa)
- [SAMTOOLS website](https://www.htslib.org/)
- [SEQKIT repository](https://github.com/shenwei356/seqkit/releases)
- [BBTools/BBmask website](https://jgi.doe.gov/data-and-tools/software-tools/bbtools/)
- [VT repository](https://github.com/atks/vt)
- [FREEBAYES repository](https://github.com/freebayes/freebayes)
- [purge haplotigs repository](https://bitbucket.org/mroachawri/purge_haplotigs/src/master/)
- [BCFTools repository](https://github.com/samtools/bcftools)

Manuals and other resources
- [SAMTOOLS manual](https://www.htslib.org/doc/#manual-pages)
- [BCFTools manual](https://samtools.github.io/bcftools/bcftools.html)
- [VT documentation](https://genome.sph.umich.edu/wiki/Vt)

-------------------------------------------------------------------


<!-- 
VISUALISATION 

- jbrowse - manage to open files 

TRY (need X11)
- https://github.com/kcleal/gw
-->

<!-- TODO 
## Formated references

biblio format 
-->