# Introduction
In this workflow we'll be selecting primer sets that amplify the primary chromosome of [_Borrelia burgdorferi_](http://www.ncbi.nlm.nih.gov/nuccore/15594346) against the [_Escherichia coli_](http://www.ncbi.nlm.nih.gov/nuccore/NC_000913) genome using SWGA. 

## Step 1: Initialize your virtualenv (set up in the [[Installation]] instructions) and create a new project folder:
```sh
$ cd ~/swga_workspace
$ source bin/activate
$ mkdir Bb_v_Ec
$ cd Bb_v_Ec
```

## Step 2: Obtain the genomes in FASTA format
```sh
# Download the B. burgdorferi chromosome (GI:15594346)
$ curl "http://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?\
db=nuccore&id=15594346&rettype=fasta&retmode=text" -o borrelia.fasta
# Download the E. coli genome (GI:556503834)
$ curl "http://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?\
db=nuccore&id=556503834&rettype=fasta&retmode=text" -o ecoli.fasta
```

## Step 3: Initialize the directory for SWGA
```sh
$ swga init --fg_genome_fp borrelia.fasta --bg_genome_fp ecoli.fasta
```
The output from this command should give you an overview of your two genomes