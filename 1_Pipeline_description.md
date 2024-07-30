Documentation pipeline

# DIPLOTOPIA Pipeline

The development of this pipeline started out to be able to analyze Saprolegnia Parasitica data.
And it will be continued as other needs arise.

The principle of the pipeline is to help obtaining

- the best assembly possible of an (diploid) organism you never worked on before. This means testing different assembly methods, to obtain the best possible assembly given the data at hand.
- Using the best assembly to detect variants within a population of genomes from the same species.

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

Optional track. **Filters out contigs/scaffolds from assemblies, when those are not detected as belonging to a "positive" filtering criteria (eg. organism of interest. Employed for removal of contaminated contigs from assemblies).**

![FILTER_CONTIGS track overview](./files/FILTER_CONTIGS.drawio.svg)

This track uses [seqkit](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0163962) software to split assemblies into the set of contigs for each sample, allowing high parallelization of the [blastn] taxonomical comparison of each contig. 
Blastn is used to detect a maximum of 5 matches and to provide the taxonomical identification of those matches.

The blastn taxonomical results are then collated and used to filter out likely contaminant contig using the R-quarto script `diplotopia/bin/contigs_taxo_overview_filter.qmd`. 

A "positive filter" expression (rlang) is provided by the user. Any taxonomy that is not reflected within the positive filter will be considered as contaminant. We aimed to make the choice of this expression as flexible as possible. It is eg. possible to use an expression composed of several taxonomic ranks, ensuring that we can fine tune the filtering step to obtain a "decontaminated" assembly.

<!-- TODO check how the expression is build -->
See [Filtering_contigs.md](./Filtering_contigs.md) for more details about the filtering process strategy.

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

The tracks provide statistical information about: 
- coverage (base coverage : deeph) (QUALIMAP) with results summarized with (MULITQC)
- contiguity and coverage genome (relative to a given reference genome, which can be either one assembly you select or an external assembly, or both) (QUAST)
- completeness (BUSCO): it is possible to use one or several sets of markers. 
> Eg. if no specific marker are developed for the lineage that is your object of interest, you can chose to use markers from several lineages for the comparison, and see which will provide the most informative completness informaiton. 

A summary table for completness (BUSCO) is generated using a R-quarto script (see diplotopia/bin/busco_summary.qmd) at the end of the track. 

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
- [KRAKEN2]()
Repositories

- [QUAST repository](https://github.com/ablab/quast)
- [QUALIMAP repository](https://bitbucket.org/kokonech/qualimap/commits/branch/master)
- [BUSCO repository](https://gitlab.com/ezlab/busco)
- [MULTIQC repository](https://github.com/MultiQC/MultiQC)
- [SAMTOOLS repository](https://github.com/samtools/samtools)
- [MINIMAP repository](https://github.com/lh3/minimap2)
- [BWA repository](https://github.com/lh3/bwa)
- [KRAKEN2]()

Manuals and other resources

- [BUSCO manual](https://busco.ezlab.org/busco_userguide.html#installation-with-docker)

-------------------------------------------------------------------

### 5. HAPLOPURGE (STATUS: FUNCTIONAL)

Getting an "HaploSSembly", aka. an haploid assembly that is supposed to represent the haploid part of the genome of a diploid organism, better the assembly given as input. The purpose of this is an attempt to optain the best reference possible to call variants of a diploid organism. 
<!-- Ensuring that an assembly correspond to an haploid version of the genome (STATUS: DEV) -->
The process uses ... purge haplotigs (ref)



This track is developed to transform or ensure that an newly assembled genome from a diploid organism (or an organism with an highly repetitive genome) is represented by an haploid assembly of the genome. This is a step to prepare and ensure
that only an haploid representation of a genome will be retained and used as reference for variant calling.

We employ the software [purge haplotigs article](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-018-2485-7) , [purge haplotigs repository](https://bitbucket.org/mroachawri/purge_haplotigs/src/master/) for this purpose. First, reads are mapped to the (decontaminated) assembly, to identify regions that are likely to be haploid, vs diploid and/or repetitive. Non haploid regions are then discarded from the original assembly.

NB: it also allow, by examining the difference to the completeness and size of the assembly previously obtained, to evaluate how many alleles were assembled separately <!-- cam provide an idea of polymorphism ?  THINK -->

![HAPLOPURGE track overview](./files/HAPLOPURGE.drawio.svg)

#### Tools used in this track and references

References
Repositories
Manuals and other resources

-------------------------------------------------------------------

### 6. VARWRRUM: Variants At Regions Where Reference Reads Uniquely Map (STATUS: FUNCTIONAL)

This track prepares the samples for and does statistical variant calling (FreeBayes), and post calling filtering and normalisation of called variants; this for each sample individually but also for all samples as a population. 

<-- need to give some explanations --> 
- option : using a reference from HAPOPURGE track -> aim : Variant calling on an haploid genome (STATUS: DEV)

The variant calling is done by the program FREEBAYES, this posterior to a read mapping mapping step
(reads mapping uniquely and ... ) with XX. Reads are mapped and sorted according to the reference that is also used for variant calling. **The options are adapted for diploid genomes only**.
Output filtering. <!-- to be completed -->

Freebayes output VCF 4.1:  
> "probabilistic description of allelic variants within a population of samples, but it is equally suited to describing the probability of variation in a single sample."
> "Users are encouraged to examine their output and both variants which are retained and those they filter out".
> citat from [FREEBAYES repository](https://github.com/freebayes/freebayes)
 
- phred and probability of not being polymorphic (or formula)
![insert graph here]()




#### Tools used in this track and references

References
- [FREEBAYES article](https://arxiv.org/abs/1207.3907)


Repositories
- [FREEBAYES repository](https://github.com/freebayes/freebayes)


Manuals and other resources

-------------------------------------------------------------------