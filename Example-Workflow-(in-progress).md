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
A progress bar is shown while `swga count` is running.

```sh
$ swga count
In .swga_tmp:
> /Users/def/swga_workspace/lib/python2.7/site-packages/swga/bin/dsk /Users/def/swga_workspace/swga-master/Bb_v_Ec/ecoli.fasta 8 -o ecoli.fasta-8mers -t 1
Available disk space in /Users/def/swga_workspace/swga-master/Bb_v_Ec/.swga_tmp: 20872052 MB
Sequentially counting ~35 MB of kmers with 4 partition(s) and 9 passes using 1 thread(s), ~4096 MB of memory and ~4 MB of disk space
| Counting kmers                                                                                     |
99.1   %     elapsed:      1 min 10    sec      estimated remaining:      0 min 1     sec 
```

## Step 4: Filter individual primers
```sh
$ swga filter
```

The program will filter the primers based on melting temp and frequency of binding to foreground and background genome. Primers are then sorted by *frequency of foreground binding / frequency of background binding* and the top N primers are chosen.
The the parameters used and progress bar are shown while `swga filter` is running.

```sh
$ swga filter
Command: filter
- fg_genome_fp: /Users/def/swga_workspace/swga-master/Bb_v_Ec/borrelia.fasta
- bg_length: 4641652
- min_tm: 15.0
- max_primers: 200
- bg_genome_fp: /Users/def/swga_workspace/swga-master/Bb_v_Ec/ecoli.fasta
- max_tm: 45.0
- fg_min_avg_rate: 0.000109802750339
- bg_max_avg_rate: 0.00215440537119
- input: None
- skip_filtering: None
- fg_length: 910724
- primer_db: primers.db
5840 primers bind foreground genome with avg rate >= 0.000109802750339 sites/bp
5840 primers bind background genome with avg rate <= 0.00215440537119 sites/bp
Finding melting temps...[================================] 5840/5840 - 00:00:00
Updating database...[================================] 59/58 - 00:00:00
5055 of those primers have a melting temp within given range
Finding binding sites for 200 primers: 
[====================] 100%

Updating database... [================================] 2/2 - 00:00:00
Marked 200 primers as active.
```

## Step 4: Find selective primer sets
```sh
$ swga find_sets
```

The program will identify primer sets that pass the defined thresholds and parameters.
The parameters used and progress bar are shown while `swga find_sets` is running.
The progress bar can be interpreted as follows
`Sets: number of sets searched | Passed: number of sets passing filters | Smallest max binding distance: smallest max_fg_bind_dist found in any set that has been searched`

```sh
$ swga find_sets
Command: find_sets
- fg_genome_fp: /Users/sesh/swga_workspace/swga-master/Bb_v_Ec/borrelia.fasta
- max_fg_bind_dist: 36000
- bg_genome_len: 4641652
- max_dimer_bp: 3
- workers: 4
- reset: False
- min_size: 2
- max_sets: 50000
- min_bg_bind_dist: 30000
- max_size: 15
- primer_db: primers.db
Command: score
- fg_genome_fp: /Users/sesh/swga_workspace/swga-master/Bb_v_Ec/borrelia.fasta
- bg_genome_len: 4641652
- score_expression: (fg_dist_mean * fg_dist_gini) / (bg_ratio)
- bg_genome_fp: /Users/sesh/swga_workspace/swga-master/Bb_v_Ec/ecoli.fasta
- input: None
- primer_db: primers.db
Composing primer compatibility graph...
Now finding sets. If nothing appears, try relaxing your parameters.
Sets: 1,172 | Passed: 1,126 | Smallest max binding distance:   8,424
```

## Step 4: Export top sets or analyses of top sets
A number of different files can be produced by the swga export command

###Export sets
```sh
$ swga export sets
```
The program will export the sets identified by `swga find_sets`.  By default, all sets are exported, in the order that they were identified, to the terminal window.

A more relevant output can be obtained by setting `--limit` and `--order_by`.

`swga export sets --limit 2 --order_by score` will export the top 2 sets by score *(for the default scoring function smaller scores are better)*

The actual set data is exported in tab separated format with a header line. The primers of a set, separated by commas, are shown in the last column.

```sh
$ swga export sets --limit 2 --order_by score
Command: export
- fg_genome_fp: /Users/sesh/swga_workspace/swga-master/Bb_v_Ec/borrelia.fasta
- what: sets
- window_size: 10000.0
- order_by: score
- opts_str: None
- limit: 2
- no_header: False
- ids: None
- step_size: None
- descending: False
- output: <open file '<stdout>', mode 'w' at 0x10245b150>
- output_folder: None
- primer_db: primers.db
score	set_size	bg_ratio	fg_max_dist	fg_dist_mean	fg_dist_std	fg_dist_gini	scoring_fn	primers
0.007548279685464906	2	193402.166667	16830	2837.143302180685	2899.00613972277	0.5145505497220889	(fg_dist_mean * fg_dist_gini) / (bg_ratio)	AAATTTTTTA,AATTTAGAA
0.007912158675353683	2	125450.054054	16815	1897.3395833333334	2041.5075141599243	0.5231434278955658	(fg_dist_mean * fg_dist_gini) / (bg_ratio)	AAAATTTTTA,TCTAGAA
```
The output can also be sent to a tab separated file by specifying `--output output_file_name`

###Export primer binding bedgraph
```sh
$ swga export bedgraph
```

Information on the Integrative Genomics viewer can be found [here](http://www.broadinstitute.org/igv/)