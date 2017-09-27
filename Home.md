# Using DeltaBS and random forests to detect niche adaptation

Here, we outline an approach to identifying patterns of increased mutational burden in genes associated with a phenotype. 

This repository should allow you to do two things:
* Build you own model for learning which genes are involved in adaptation to the niche or phenotype you are studying
* Use our model of Salmonella invasiveness to determine the invasiveness index of your own Salmonella isolates. 

## Requirements
To run these analyses, you need to have Perl, R, [R Studio](https://www.rstudio.com/) and [HMMER3.0](http://hmmer.org/) installed, and will need to install some R packages, outlined in each of the R notebooks provided for analysis. 

## Building your own model

All of the code you will need to achieve this is located in the build_random_forest directory. 

To build a model, you need FASTA files of protein coding genes for each of your isolates of interest, and orthology relationships between the proteins from your isolates of interest (we have designed the model building script to take output from Roary). 

To generate the FASTA files for a large number of isolates, we have provided a script (vcfandgff_to_fasta.pl) which can take a VCF file for each isolate and the GFF file for the reference genome it was mapped to for SNP calling, and produce edited protein sequences for analysis. Usage below:
```
vcfandgff_to_fasta <vcf file> <gff file> <prefix for FASTA files>
```

It is important to make sure that any sequences with internal stop codons are trimmed, because HMMER will ignore the stop codon and keep scoring residues past this point as if they are translated. We have included a script to do this:
```
trimtruncations.pl <FASTA file>
```

You will need to run an hmmsearch over each of your proteome files and put each output file in a folder called "search":
```
mkdir search
# for each isolate:
hmmearch --domtblout search/<strain_id>.search eggNOG.hmm <FASTA file>.trim
```
Next, you will need to use your hmmsearch output and Roary ortholog calls to put together a table of bitscores for each of your orthologous groups:
```
parse_bitscores <Roary gene_presence_absence.csv fie path> search
```
Once you have your table of bitscores, you're ready to run the build_rf.Rmd R notebook. It has instructions about how to run each step. 

There is some test data already provided in the build_random_forest directory to help you check that your analysis is running as expected. This dataset is similar to that used in our original analysis, but uses Roary to call orthologs rather than the curated ortholog list we used. 

Note: in our model building workflow we set missing values in our dataset (corresponding to orthologous genes that weren't identified for a given genome in the training dataset) as zeroes, corresponding to a complete absence of that gene. If your genomes are of low quality, this is not advisable. Instead, we suggest you impute missing values instead (the na.roughfix() function from the caret package is a fast option for this). If there are a large number of genuine gene deletions in your dataset that are ignored, this will impact the ability of your model to identify the most severely degraded genes in your dataset, so impute with caution.

## Testing your own isolates against our model

All of the code you will need to run this analysis is located in the salmonella_invasiveness_index directory. 

To test your own isolates against our model, you will first need to find the orthologous genes to our idicator genes in your isolates. We have included the file topgenes.fasta, with an example sequence for each of the genes in the model. Find the top match in each of your isolates, pull out these sequences, and then run them against the profile HMM database to get bitscores for each gene.

We have included the eggNOG HMMs for the genes in our model in the file models.hmm.zip. You will need to download this file, unzip it, then prepare it for use with HMMER by using the command:
```
hmmpress models.hmm
```
Following this, you can score your query sequences against the model database, putting each output file in a folder called "search":
```
mkdir search
# for each isolate:
hmmsearch --domtblout search/<strain_id>.search models.hmm <FASTA_file>
parse_hmmsearch.pl search/<strain_id>.search
```
Now you're ready to use the invasiveness_index.Rmd R notebook to score each of your isolates using our models. Further instructions are provided in the notebook. 

We've included some test data to demonstrate how the analysis should work. Files are recognised by the folders they are in, so adding your own sample files and removing the test data will work, provided your file names are in the appropriate format (i.e. sample_name.search.parse).