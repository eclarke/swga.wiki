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
`swga export sets --limit 10 --order_by score` will export the top 10 sets by score *(for the default scoring function smaller scores are better)*

```sh
$ swga export sets --limit 10 --order_by score
Command: export
- fg_genome_fp: /Users/def/swga_workspace/swga-master/Bb_v_Ec/borrelia.fasta
- what: sets
- window_size: 10000.0
- order_by: score
- opts_str: None
- limit: 10
- no_header: False
- ids: None
- step_size: None
- descending: True
- output: <open file '<stdout>', mode 'w' at 0x102562150>
- output_folder: None
- primer_db: primers.db
score	set_size	bg_ratio	fg_max_dist	fg_dist_mean	fg_dist_std	fg_dist_gini	scoring_fn	primers
0.06201441646769777	3	37432.677419	28999	4120.918552036199	5065.415616320476	0.563312673533874	(fg_dist_mean * fg_dist_gini) / (bg_ratio)	AATAAAATAA,ATACTAAT,TAGAATCA
0.059497721573214604	2	56605.512195	31120	5875.6322580645165	6806.094807796823	0.5731977183331635	(fg_dist_mean * fg_dist_gini) / (bg_ratio)	AAATCAAAAA,ACAATAGA
0.05938850803889913	3	37133.216	28917	3613.9801587301586	4662.12048300032	0.6102098517610699	(fg_dist_mean * fg_dist_gini) / (bg_ratio)	AAATAAAATA,AATAAAATAA,TAGAATCA
0.05898558729163285	3	37133.216	31917	4120.918552036199	4848.792720655476	0.5315136725293418	(fg_dist_mean * fg_dist_gini) / (bg_ratio)	AAGCTTGA,CTTTTGAAA,TAGAATCA
0.05892723961601627	3	36548.440945	33441	3810.5564853556484	5003.522543617153	0.5651927075309645	(fg_dist_mean * fg_dist_gini) / (bg_ratio)	ATACTAAT,TAGAATCA,TCAAGAGA
0.05793492561204582	3	42196.836364	23093	4120.918552036199	4974.705449724425	0.5932343832915763	(fg_dist_mean * fg_dist_gini) / (bg_ratio)	AAAAATAAAAA,AAATCAAAAA,ACAATAGA
0.057898101325671567	3	38046.327869	34740	4275.694835680752	4615.444631560594	0.5151934903414044	(fg_dist_mean * fg_dist_gini) / (bg_ratio)	AATAAAATAA,AATAATAGA,TCAAGAGA
0.057742765008561986	3	36262.90625	29868	3129.632302405498	4834.501132362577	0.6690627753656028	(fg_dist_mean * fg_dist_gini) / (bg_ratio)	AAAAACAAAA,AAATCAAAAA,ACAATAGA
0.05726493184606401	3	41076.566372	31917	4295.86320754717	5011.19847412532	0.547560911537027	(fg_dist_mean * fg_dist_gini) / (bg_ratio)	CTTTTGAAA,TAGAATCA,TCAAAAGAA
0.05723583405534926	3	41076.566372	34740	4420.985436893204	4957.15426968391	0.5317935491964674	(fg_dist_mean * fg_dist_gini) / (bg_ratio)	AATAAAATAA,AATAATAGA,ATTAATAAAA
```