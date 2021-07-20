All of the code you will need to run this analysis is located in the fastq_pipeline directory. The pipeline requires the following to run:

HMMER3  
bowtie2  
bcftools  
samtools  
BBMap (can be installed with Bioconda)  
R package randomForest  
R package DMwR, can be installed using:
`install_version("DMwR", version = "0.9.1", repos = "http://cran.us.r-project.org")`

The pipeline assumes a suffix of _1.fastq and _2.fastq for paired-end reads for each sample. To run the pipeline on multiple samples, create a file with the path to your read files, excluding the suffixes. 

`cat samples.txt | while read i; do ./run_invasiveness_index.sh $i; done`

Where samples.txt may contain:

path_to_fastqs/sampleID1   
path_to_fastqs/sampleID2  
path_to_fastqs/sampleID3  

