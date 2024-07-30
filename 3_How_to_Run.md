# How to run

```bash

```


## Introduction

This pipeline is written using [nextflow](https://www.nextflow.io/) DSL2. 

## Requirements & prerequisites

Nextflow >= 23.04.4

You will need to download some databases manually and provide the path of where they are located
([see pipleline installation](./2_Installation.md##Obtain_necessary_external_databases) ) 

## Information : Running the pipeline

### with containers

It is currently only possible to use the pipeline with containers. 
Tested using apptainer. 

### with conda 

NOT IMPLEMENTED YET

### SAGA users only 
Please use apptainer as container

### Which options can I choose

please have a look at `diplotopia/nextflow.config` file. 

It provides the options that are currently implemented and the default options are indicated. 

You do not need to change this file to change options, desired options can be given when launching the pipeline (see belowr) due to the priority order that is used by nextflow 


## Running each track

General running structure 


General nextflow synthax 
```bash

```


For saga users: 
```bash

```


### 1. PURELY_RAW (under dev)

Pre-assembly. Detection and filtering out (optional) of contaminated reads, prior to assembly. 

### 2. TRYASSEMBLY (under dev)
 
- multiple assemblies test 

### 3. FILTER_CONTIGS 


### 4. COMPASS 

Purpose: Evaluation of assembly quality and compleness, for comparison of assemblies with different methods/assemblers. This in order to guide the choice of which assembly to use for downstream analyses.

input: input.csv -> example input_compare.csv

A comma delimited file containing the following fields in the same and exact order
`ID,assembly,longreads,R1,R2,type,comments`

> `comments` are not used, its just a reminder for you, you do not have to write anything, but the column must be present. You can write several comments but you should not use `,` in the comments. Use eg. `|` instead.

If you only have long reads :

- Set `NA` in "R1" and "R2" fields
- Set `long`in "type" fields

If you only have short reads :

- Set `NA` in "longreads" field
- Set `short`in "type" field

If you have both long and short reads :

- Set `hybrid`in "type" field

Example of command for SAGA users:

```bash
module purge
module load Java/17.0.4

MAIN="/cluster/projects/nn9305k/active/evezeyl/projects/Saprolegnia/git/2023_Saprolegnia_pilot/code/nf/main.nf"
NF="/cluster/projects/nn9305k/bin/nextflow_23.04.4"
CONFIG="/cluster/projects/nn9305k/active/evezeyl/projects/Saprolegnia/git/2023_Saprolegnia_pilot/code/nf/conf/saga_sapro.config"

# Synthax
<nextflow> run -c saga_slurm.config --outdir <outputdir>  -work-dir <$USERWORK/something> [--<optional params> ]
$NF run $MAIN -c $CONFIG --out_dir . -work-dir $USERWORK/SAPRO  --track coverage --input input.csv  -profile apptainer -resume
```

> - resume can be ommited but good for relaunch
>   You can have a look at the parameters you can adjust in `.nextflow/config` file.
>   All the parameters in the params{} section can be modified with the command line using `--<name_param value_param>` option. (Note double dash).

### 5. HAPLOPURGE

First trial - allows to determine params

--purge_phase : hist | cov | purge | all

This parameters allows you to make the pipeline stop when you need to take a decision, adjust parameters phase by phase. First using : `hist`, then `cov`, followed by `purge` until you are satistified with the results.
`all` will run everything, allowing you to get a clean run with all the parameters set (eg. prior to publication)

```bash
module purge 
module load Java/17.0.4

MAIN="/cluster/projects/nn9305k/active/evezeyl/projects/Saprolegnia/git/2023_Saprolegnia_pilot/code/nf/main.nf" 
NF="/cluster/projects/nn9305k/bin/nextflow_23.04.4"
CONFIG="/cluster/projects/nn9305k/active/evezeyl/projects/Saprolegnia/git/2023_Saprolegnia_pilot/code/nf/conf/saga_sapro.config"

$NF run $MAIN -c $CONFIG --out_dir . -work-dir $USERWORK/haplopurge  --track haplopurge --input happlopurge_input.csv  -profile apptainer --purge_phase all -resume 2>&1 | tee nf.runlog
```

When having chosen the options for junk eg.
The following parameters will allows to adjust how the haploits and haploid assembly are recovered. 
The pipeline defaults are dicated bellow
- `haplo_junk` = 80
- `haplo_suspect` = 80
- `haplo_align_cov` = 70
- `haplo_max_match` = 250

eg. 
```bash
$NF run $MAIN -c $CONFIG --out_dir . -work-dir $USERWORK/haplopurge  --track haplopurge --input happlopurge_input.csv  --haplo_junk 105 -profile apptainer --purge_phase all -resume 2>&1 | tee nf.runlog
```
    // Those need to go into csv file as input and if NA .. only do the hist
    //haplo_low = 30 // low coverage threshold for haplotigs - integer
    //haplo_mid = 82 // mid coverage threshold for haplotigs - integer
    //haplo_high  = 175 // high coverage threshold for haplotigs - integer

### 6. VARWRRUM: 


This track is separated in different phases, that will allow you to run only a portion of the pipeline, until you fell confident that all the parameters are adjusted correctly 
You need to provide which phase you want to run (no phase selected by default)
- `phase` == null // "prep_ref" | "prep_samples" | "call_variants"



```bash
module purge 
module load Java/17.0.4


MAIN="/cluster/projects/nn9305k/active/evezeyl/projects/Saprolegnia/git/2023_Saprolegnia_pilot/code/nf/main.nf" 
NF="/cluster/projects/nn9305k/bin/nextflow_23.04.4"
CONFIG="/cluster/projects/nn9305k/active/evezeyl/projects/Saprolegnia/git/2023_Saprolegnia_pilot/code/nf/conf/saga_sapro.config"


$NF run $MAIN -c $CONFIG --out_dir . -work-dir $USERWORK/haplopurge  --track haplopurge --input happlopurge_input.csv  -profile apptainer --purge_phase all -resume 2>&1 | tee nf.runlog


```
