# **RNA Sequencing Analysis**

## **HISAT PIPELINE**
 
### gff_to_gtf.sh 
Converts gff to gtf. Create a Genome folder and give the path to Genome folder that contains the genome.gff file. Then in the command specify the name of gtf file that gffread will write the result in it(genome.gtf).

`./gff_to_gtf.sh path/to/genome.gff path/to/genome.gff`

###  hisat2_splice_site.sh
Generates splice sites from gtf annotation file and store the output in **genome.ss** file. 

`./hisat2_splice_site.sh path/to/genome.gtf path/to/output_dir`

### hisat2_exon.sh
Extracts exons from gtf annotation file and store the output in **genome.exon** file  

`./hisat2_exon.sh path/to/genome.gtf path/to/output_dir`

### hisat2_build_index.sh
Builds a HISAT2 index from a set of DNA sequences. The output directory should be path to the /Genome/genome_name.
#### Inputs: 

    1.IN_SS (splice sites file)

    2.IN_EX (exon file)

    3.IN_FA (genome fasta file)

#### Output:

    1. hisat2 indices

`hisat2_build_index.sh  IN_SS   IN_EX  IN_FA   /path/to/output_dir/basename `

### run_hisat2.sh
Aligns the sample reads against the reference genome. It generates and stores"sam" files for each sample in the output directory. 
#### Inputs: path to the followings files:
    1. trimmed files
    2. Indexing Basename
    3. GTF file 
    4. splice_sites
#### Output
    1. path/to/output_dir

### run_sam_view.sh 
Converts sam files to bam files. 

`run_sam_view.sh path/to/sam_dir /path/to/output_dir`

### run_sam_sort.sh
Sorts the sam files based on their position in the reference genome. 

`run_sam_sort.sh /path/to/bam_dir /path/to/sorted_dir`

### run_feature_counts.sh

Returns gene counts of reads. 

`run_feature_counts.sh /path/to/sorted_dir  genome.gtf  /path/to/output_dir` 
 


