# Filtering out contaminant contigs 

subworflow : `FILTERING_CONTIGS.nf`

output directory : `results/TXX_TOADD`

files: 
- **<assembly_ID>_flye_taxo_info.xlsx : all results of taxonomical classification for each contig, positive and negative. "trust criteria are give as indication"** 
    - sheet: "positive_filter" : best classification for each contig positive to the filter expression
    - sheet: "negative_filter" : best classification for each contig negative to the filter expression
    - sheet : "filter_info" : reminder of what filtering expression was used 
    - sheet : "all_taxon_contig : concatenated results for the classification of all contigs (complete)
- **<assembly_ID>_alluvial_plot_possible_contaminants.png : control plot for contigs that did not match the postive filter** 
- **<assembly_ID>_filtered_positive.fasta : decontaminated assembly**
- <assembly_ID>_filtered_negative.fasta : contaminant contigs - can be used for further investivation

- <assembly_ID>_evalue_perc_identity.png : scatterplot - investigate eventual quality pattern associated to contig classification (evalue and percent identity on all results of classification provided by blast)
- <assembly_ID>_contig_size_check.png : plot - investigate eventual quality pattern associated to contig size

##  Why to do so ? 

Contaminant contigs issues from assemblies, must be removed prior to evaluate assembly quality (completness) 
Indeed, contigs that assembled from contaminant organsism might artificially increase the completeness evaluation with BUSCO, and thus we might not choose the best assembly. 

Definition of contaminant contigs: any contig that does not belong to the target organism of the study. 
> this include eg. host, or other organism eg. bacterial contaminants from the lab. 

**The user must be able to take an informed decision** and judge what taxon are likely be detected as real vs artifactual according to database (Aka what the user believe to be true contaminants contigs vs artifacts due to classification database composition and classification process ).
> @Thomas ! warning - using database to detect contaminant contigs
> balance of not removing data that could be missclassified 

## Filtering out strategy

1. **Taxonomic classification of each contig in each assembly** is done using blastn taxonomical identification.
A maximum of 5 taxon are reported for each contig. 
- [  ]**sometimes do more why ? because equivalent evalue ? ** During blast search we keep a maximum of 5 matches to each contig. 

2.  An `R script: contigs_taxo_overview_filter.qmd` is used to sort and keep the best classification match per contig. Then contigs that do belong to a filtering expression, which is provided by the user, is used to filter contigs that correspond to the filter criteria (positive filtering). Contigs that do not match the filter criteria are removed from decontaminated assemblies. 
We provide assessment of the classification of contigs (eg. alluvial plots and tables), and report contigs that correspond to negative match, to allow eventual needs of improving filtering expression and rerun of the pipeline.


### Details of the filtering strategy
- R script: contigs_taxo_overview_filter.qmd 

The script does: 
1. collates the taxonomical results for each contig in each assembly
2. reads and join the collated results with the `rankedlineage.dmp` file that provides the taxonomical rank of each taxon ID number.

NB: see [NCBI new taxonomy](https://ncbiinsights.ncbi.nlm.nih.gov/2018/02/22/new-taxonomy-files-available-with-lineage-type-and-host-information/) for more detailed information about the NCBI taxonomy used.

Note that the fields for rank filtrering are described in [taxdump_readme.txt](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/new_taxdump/taxdump_readme.txt). 

We kept in our table the following fields from `rankedlineage.dmp`

Note: You need to download this file at first installation and when you want update, and you need to provide its path to nextflow (--ranked_taxo_file)

```text
tax_id                  -- node id
tax_name                -- scientific name of the organism
species                 -- name of a species (coincide with organism name for species-level nodes)
genus					-- genus name when available
family					-- family name when available
order					-- order name when available
class					-- class name when available
phylum					-- phylum name when available
kingdom					-- kingdom name when available
superkingdom			-- superkingdom (domain) name when available
```

1. Statistics for evaluation : we provide some statistics for evaluation of the classification of contigs, using all classified contigs - scatterplot : x = e-value y = percentage identity. 

The contigs are classified according to a degree of "confidence" using the following defaults (parameters which can be changed): `evalue_min: 1e-20 and perc_identity_min: 95`

- considered of "high confidence" if: evalue <= evalue_min & perc_identity >= perc_identity_min  
- considered of "medium confidence" if : evalue <= evalue_min & perc_identity <= perc_identity_min
- considered of "low confidence" if : evalue >= evalue_min

> Note: This classification is a test and is not used for filtering, but can help give an indication of what need to be checked in details. This provided in the table giving the classification per contig, positively filtered and negatively filtered

### 1. Extract the best classification match per contig. 

**The best match is defined as the match with lowest evalue and then highest percentage of identity.** 
> this is done by sorting matches per contig by ordering data with ascending evalue, and descending percentage of identity, and by then keeping only the first row value per contig. 

### 2. Filtering the contigs

**The filtering is done according to a user defined filter expression, the user choice.
Any data that match the filter is referred to as "positive" filtering, what does not matches is referred to as "negative".**

The user select a set of keywords that will efficiently be used to remove contigs that are poorly classified (or any other selection by choosing values in fields in one of the following fields).

taxonomical fields: 
"tax_name", "species", "genus", "family", "order", "class", "phylum", 
"kingdom", "superkingdom"

<!-- 
see eg
```{{R}}
glimpse(ordered_row_taxon_contig_df)
```

Note: filtering expression can also be done using those fields, but we do not recommend this at this stage 
```text
blastn taxonomical results are: 
"query_id", "subject_id", "query_length", "subject_length", 
"perc_identity", "alignment_length", "mismatches", "gap_opens", 
"q_start", "q_end", "s_start", "s_end", "evalue", "bit_score", 
"subject_tax_ids", 

- [ ] Those ones need to be removed - they are empty ! or checks "subject_sci_names", "subject_com_names", "row_numbering"
Attempt at quality : "confidence_threshold"
```
-->

> Note: The filtering expression will be transformed in an rlang expression, thus it is important to **quote adequately**, so it is passed correctly to R.

Example of filtering expressions:

**The order of quotes is important - otherwise the arguments wont be passed successfully to the script**

```text
# simple 
"genus == 'Saprolegnia'"
"species == 'Saprolegnia parasitica'"
"phylum != 'Arthropoda'" 

# combined 
"superkingdom == 'Eukaryota', phylum == 'Oomycota'"  # treated as list of filters , AND 
"superkingdom == 'Eukaryota' & phylum == 'Oomycota'" # treated together AND

"superkingdom == 'Eukaryota' | phylum == 'Oomycota'" # treated together OR


"genus == 'Chironomus' & genus == 'Epistrophe'" # will be empty - because it cant be both 
"genus == 'Chironomus', genus == 'Epistrophe'"  # equivalent to line above

"genus == 'Chironomus' | genus == 'Epistrophe'" # OR is working
```

Advises:
- Try to keep your filter as simple as possible. Be warry of many negative choices, and how many choices
are combined together.
- Use branchets to separate complex filters more efficiently 
- using `,` between expression create a list of filters that are treated as `and`
- control in the "negative filtered taxon" that you did not removed taxon you wished to keep. 

Note : that we will run Kraken2 on contigs later on. This also could allow to detect improper contig filtering. 

------------------------------------------

<!-- Previous 

> Thomas: 
I believe eve already did Kraken, and that flagged several contigs as being cyanobacterial, nostoc species. Blast can be used as a confirmation
There is a lot of eukaryotic genomes in the databases that were not properly cleaned, with people making claims about horizontal gene transfer. But if a contig is only assigned to a specific non-target clade, and the genes on the contig also match with that non-target clade than in my eyes it is a contaminant.
-->

