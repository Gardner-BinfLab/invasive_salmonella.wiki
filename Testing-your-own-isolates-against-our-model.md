All of the code you will need to run this analysis is located in the salmonella_invasiveness_index directory. 

To test your own isolates against our model, you will first need to find the orthologous genes to our indicator genes in your isolates. We have included the file topgenes.fasta, with an example sequence for each of the genes in the model. Find the top match in each of your isolates, pull out these sequences, and then run them against the profile HMM database to get bitscores for each gene:

```
phmmer --tblout phmmer/<strainID.phmmer> topgenes.fasta <proteome file.fasta>
./orthlist_from_phmmer.pl
```

We have included the eggNOG HMMs for the genes in our model in the file models.hmm.zip. You will need to download this file, unzip it, then prepare it for use with HMMER by using the command:
```
hmmpress models.hmm
```
Following this, you can score your query sequences against the model database, putting each output file in a folder called "search":
```
mkdir search
# for each isolate:
hmmsearch --domtblout search/<strain_id>.search models.hmm <FASTA_file>
./parse_hmmsearch.pl search/<strain_id>.search
```
Now you're ready to use the invasiveness_index.Rmd R notebook to score each of your isolates using our models. Further instructions are provided in the notebook. 

We've included some test data to demonstrate how the analysis should work. Files are recognised by the folders they are in, so adding your own sample files and removing the test data will work, provided your file names are in the appropriate format (i.e. sample_name.search.parse).