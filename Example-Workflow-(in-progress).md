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
The output from this command should give you an overview of your two genomes as shown below

**At this point, the FASTA parser used by SWGA cannot handle blank lines in a FASTA file like those present at the end of the files downloaded from NCBI, this will be fixed in a future release.  Until then, please ensure there are no blank lines in the FASTA files**

```sh
$ swga init --fg_genome_fp borrelia.fasta --bg_genome_fp ecoli.fasta

## SWGA Initialization ---------------------------

This will set up a workspace for SWGA in the current directory (/Users/def/swga_workspace/swga-master/Bb_v_Ec).

As part of this process, a default parameters file will be created that contains
some reasonable options for each part of the pipeline. This will be
named "parameters.cfg" and should be modified as appropriate for your
particular project. Please note that you should only with edit this file with a
plain-text editor like Notepad, TextEdit, or gedit; or with command-line tools
such as nano, vim, or emacs. 

The values specified in parameters.cfg will be used if the
corresponding values are not specified on the command line, or if the
"swga autopilot" command is used.


Foreground genome: /Users/def/swga_workspace/swga-master/Bb_v_Ec/borrelia.fasta
  Length:  910724 bp
  Records: 1


Background genome: /Users/def/swga_workspace/swga-master/Bb_v_Ec/ecoli.fasta
  Length:  4641652 bp
  Records: 1

Done!
```

## Step 4: Count the frequency of primers (kmers) in the foreground and background genomes

```sh
$ swga count
```

The program will count the frequency of primers from the `min_size` to `max_size` as defined in the parameters.cfg file.
A progress bar is shown during this process.

```sh
$ swga count
In .swga_tmp:
> /Users/def/swga_workspace/lib/python2.7/site-packages/swga/bin/dsk /Users/def/swga_workspace/swga-master/Bb_v_Ec/ecoli.fasta 8 -o ecoli.fasta-8mers -t 1
Available disk space in /Users/def/swga_workspace/swga-master/Bb_v_Ec/.swga_tmp: 20872052 MB
Sequentially counting ~35 MB of kmers with 4 partition(s) and 9 passes using 1 thread(s), ~4096 MB of memory and ~4 MB of disk space
| Counting kmers                                                                                     |
99.1   %     elapsed:      1 min 10    sec      estimated remaining:      0 min 1     sec 
```