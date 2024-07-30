# Installation

## Pipeline installation

- nextflow
- running ...
- from github ? <!-- MAYBE ONE DAY -->

## Obtain necessary external databases

- download of required external databases
  - ncbi for blastn 


### Blastn database (FILTER_CONTIGS track / option in COMPASS track)

 - A local blastn database must have been pre-downloaded before using this track (no internet query). For more information, please see [NCBI here for download](https://ftp.ncbi.nlm.nih.gov/blast/db/)

### NCBI taxonomic rank file (FILTER_CONTIGS track / option in COMPASS track)
 - The taxonomic rank file `rankedlineage.dmp` from [NCBI new taxonomy](https://ncbiinsights.ncbi.nlm.nih.gov/2018/02/22/new-taxonomy-files-available-with-lineage-type-and-host-information/) is used to link the taxon_id (number) to the scientific name. This file must therefore be downloaded and its path must be provided to the pipeline as parameter: "ranked_taxo_file" in `nextflow.config` file at installation. 


## KRAKEN2 (COMPASS track)

If you are working with organism that is not (or very poorly) represented in the database, you might still get matches that are attributed to other taxonomic groups. If you decide to download an already made database, please ensure that the organism you are interested in is included in the database. You can also build your own database. Note that Kraken mini database is likely to be too restrictive and this will lead to spurious results. 

<!-- TODO check - advise ? adjust kmer size longer for more specificity, because its assemblies ? -->

- [] Here 

## Busco (COMPASS track)

<!-- quast busco - I think removed that part only do quast as busco is separate
check
quast-download-gridss
quast-download-silva
quast-download-busco
```

-->
