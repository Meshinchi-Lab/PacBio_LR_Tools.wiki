# VariantVista Example Workflow

The following is an example workflow for running VariantVista meant to be a reproducible example for someone within the Meshinchi Lab.

## Overview

The goal of running this program is to take a collection of called variants from a sequencing project, for which individual viewing of the files is not adequate for interpretation, and simultaneously compile and put them into a format which allows for quick, easy visualization.

#### Note

This program is not so intensive as to be prohibitive for running locally, but it is a good idea to run this on the gizmo cluster for a couple of reasons. First, gizmo is faster and will allow for batching of the job, especially in they case we use a very large amount of files. Also, it is easier to get the appropriate version of the package you want by using `module spider module_of_interest` to make sure we are using the proper version. 

SSH to rhino from your terminal

`ssh username@rhino`

Get an interactive session going on the cluster

`grabnode` - I ask for one node, for one day, with 20GB memory and no GPU service for this job.

At this point, you will want to create a directory / navigate to a directory where you are going to store the VCF files, the output files and run the analysis.  

## File Collection and Preparation

1. Download your VCF files

Primary are the VCF files. The VCF files in this example have been downloaded from Cavatica and are a product of running PBSV (PacBio Structural Variant Caller) on the long read RNAseq from the bone marrow of 60 individual patients. This program has been written to accept either compressed (gzip) or uncompressed VCF text files in VCF File Format v4.2. Until we have time to update, this program is not guaranteed to work on anything other than PBSV generated VCF files of a similar format. I stored my files in the directory, _/fh/fast/meshinchi_s/workingDir/scripts/lwallac2/Python/PacBio_LR_Initial_Investigation/_.



2. Generate a mapping file

To generate the mapping file, I created a manifest at the same time I downloaded the VCF files. I simply opened this file with excel, aligned the columns 'Kids First Biospecimen ID' and the USI and pasted them to a text file titled _file_mapping.txt_. This file doesn't actually link the filename to the USI, it links the biospecimen ID within each of the individual variant records in each line of the VCF file to a USI so that it can be written out. This would allow for this program to work on a VCF file with multiple different samples / patients in a single VCF file. The mapping file is optional (using the -m flag). 
Truncated example below...

BS_HCNAWG28	PAUMGZ

BS_TS62JV47	PAUYHB

BS_R42W49D8	PAVHTL

BS_T08GVKW0	PAXEPC

BS_TTMYAK3H	PAVCNG

BS_PTZVYK4J	PAUYAE

BS_GGTAEPDR	PAUYRR

BS_8QMKWA9M	PAUXRA

BS_0AECPQT6	PAUVEF

BS_0T06RH50	PAUZPD

3. Generate a text file with the filenames to be concatenated using bash commands. 

`find /fh/fast/meshinchi_s/workingDir/scripts/lwallac2/Python/PacBio_LR_Initial_Investigation/VCF_Concat -maxdepth 1 -name "*.vcf" > vcf_filenames.txt
`

4. Get a GTF file for gene annotation.

Disappointingly, the VCF files do not include gene information and this has to be manually added. In the future, I would like to make this an optional argument, but it is especially useful in the case of fusion variants where hovering over the called variant in the genome browser will give the name of the gene at the other end of the fusion, rather than having to lookup the genomic coordinates. To annotate this information, we make use of a GTF file. This file needs to be of the same build as the genome which was used as the reference for the alignment and variant calling for the appropriate gene information to be written to. This example uses GRCh38, ensembl version 100, which can be downloaded from Gencode [here](https://www.gencodegenes.org/human/release_38.html). 

After downloading this file, it needs to be sorted, indexed and compressed for rapid querying. 

- Sort the gtf file 

`sort -k1,1 -k4,4n unsorted.gtf > sorted.gtf`

- Compress the file 

`bgzip sorted.gtf`

- Index the gtf file using tabix

`tabix -p gff sorted.gtf.gz`






