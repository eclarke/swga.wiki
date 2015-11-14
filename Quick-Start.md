## A note on updating
Updates and bug fixes are released all the time. To update

1. Enter the virtual environment `cd ~/swga_workspace; source bin/activate`.
1. Uninstall swga `pip uninstall swga`
1. Follow steps 3-5 in the [[Installation]] instructions.

# Quick Start

First, follow the [[installation|Installation]] instructions (which bring you to step 1 here). If you followed the instructions outlined, you should be working in a virtual environment you set up. To return to the virtual environment, remember you can type `cd ~/swga_workspace; source bin/activate` (where 'swga_workspace' is whatever you named it).


1. **Init**: Create a project folder inside the virtual environment you set up before. I'll reference this project folder as as SWGA_FOLDER going forward (but you can, and should, name it something appropriate for your project!). 
  ```sh
  $ mkdir SWGA_FOLDER
  $ cd SWGA_FOLDER
  $ swga init
  ```
  The `init` command asks you for the location of your foreground and background genomes. You can drag and drop the FASTA files to the prompts if you're working on a desktop, or type the full path if you're working on a server. If the file doesn't exist at the path, or if it's not a valid FASTA file, `init` will exit.

  `init` makes a file called 'parameters.cfg' in your SWGA_FOLDER. Take the time to read through it and visit the [Parameters Overview](https://github.com/eclarke/swga/wiki/ParametersOverview) Page for an explanation of the purpose of each parameter. Each option is broken down by command. You can also specify each of these options when you actually call the command by using 
  ```
  $ swga <command> [--option_name]
  ```
  For example, `swga count --max_size 12` will set the max_size parameter to 12bp while running the `count` command. This does NOT permanently change the max_size parameter during future calls of the `count` command or any other command.

  Finally, you can also change the option in the parameters.cfg file by either editing the file, or calling 
  ```
  $swga setopt <command> <option> <new_value>
  ```
  For example, `swga setopt count max_size 12` will set the max_size parameter to 12bp in the parameter.cfg file.
This parameter value will be used during future command calls. The default parameter values are currently reasonable guesses that **should be changed** to fit your particular set of genomes. 

  *Note:* parameters like the path to your foreground and background genome and those genomes' lengths are filled in for you by `init` and don't need to be altered unless you really want to.

2. **Count**: Count the kmers in the foreground and background genomes. The default kmer size range is 5-12bp. You can change this using the --min_size or --max_size parameters. This step will take a while depending on how big your background genome is, but be patient- if you re-run this it will remember the sizes you've already counted. In addition, it only keeps kmers that bind at least a few times to the foreground genome and not too many times to the background genome. This prevents us from spending time storing kmers that we'll never use. You can change these cutoffs in the 'parameters.cfg' file or as command options.
  ```
  $ swga count
  ```

  *Note:* you can break out of this or any process using `Ctrl-C`.

3. **Filter**: Choose primers based on various criteria, such as minimum foreground binding frequency, maximum background binding frequency, and min and max melt temp. All these criteria can be found by looking in the [filter] section of the parameters.cfg file in your SWGA_FOLDER, or by typing `--help` after the `filter` command. As with all commands, if you don't specify anything, it will use the options in 'parameters.cfg'.
  ```
  $ swga filter
  ```
  By default, the command will select at most 200 primers with the lowest background binding frequency from those that pass the filter. You can try different parameters to this function to select primers with good foreground and background binding rates, and reasonable melting temperatures. When you're happy with the primers you've selected (remember, you can check the statistics with `swga summary`) you can move on to the main part. The command gives you information on how restrictive or permissive your filters are, so you can modify them as necessary and re-run the command.

4. **Find sets**: Now we'll actually find sets of compatible primers using the primers we identified in `swga filter`. For a non-trivial number of primers, there are exponentially many possible sets, so this command takes a long time. Fortunately, you don't have to wait for it to complete to start using its results. We recommend using a terminal with `screen` or `tmux` so that you can leave it running in the background. 
  ```
  $ swga find_sets
  ```
  The `find_sets` command filters possible sets based on their average total binding to the background genome and the maximum distance between primer binding sites in the foreground genome. It then scores sets that pass those thresholds using a variety of metrics. If no sets appear to be passing these thresholds, try setting the `--max_fg_bind_dist` to something just slightly higher than the 'Smallest max binding distance' value found so far.

  Once a set passes these thresholds it is scored using a variety of criteria, including the evenness and distance between binding sites in the foreground genome. You can see the default scoring function in the parameters that are printed when you call the command. By default, lower scores are better.
  
  You can specify all these thresholds, including the "score" function, as options in your parameters.cfg or as command-line options. By default, the process will stop after it finds 500 valid sets or runs out of sets to find; this may or may not occur quickly based on how restrictive your filters are.

  If you leave `find_sets` running in a separate terminal window, you can open a new window, move to your SWGA_FOLDER, then run `swga summary` to get the best set found so far. The window in which `find_sets` is running will give you a count of how many sets passed your filters, and what the average foreground binding distance is so far. Once you've accumulated some sets, and you want to work with them, move on to the next step.

5. **Export**: You can export info about primers and sets using the `export` command. For instance, to get the top 50 highest ranked sets:
  ```
  $ swga export sets --order_by score --limit 50
  ```
  By default, `export` prints the data to your screen. To save this to a file:
  ```
  $ swga export sets --order_by score --limit 50 > best_sets.txt
  ```
  If you wanted to get a set by ID (for instance, the best set as shown by `swga summary`), use `--id` instead. More examples:
  ```sh
  # Top 100 primers with highest foreground/background binding ratios:
  $ swga export primers --order_by ratio --descending --limit 100
  # Get sets by ids:
  $ swga export sets --id 5, 10, 15
  # Get top 10 sets ordered by most even foreground binding site distribution:
  $ swga export sets --order_by fg_gini_index --limit 10
  ```

###Output example
The output for the `export` command will have the form:
 
|score|set_size|bg_ratio|fg_max_dist|fg_dist_mean|fg_dist_std|fg_dist_gini|scoring_fn|primers|
|---|---|-----|------|-------|-----|-----|------------|-----|
|0.0375|2|76092.7|28119|5913.8|5517.3|0.4822|(fg_dist_mean * fg_dist_gini)) / (bg_ratio)|TCTTTTGAA,TTTCAAAAAA|
|0.0391|3|49379.3|27778|3826.6|3987.5|0.5042|(fg_dist_mean * fg_dist_gini) / (bg_ratio)|ATTTTGAAAA,TCTTTTGAA,TTTCAAAAAA|
|0.0391|3|51573.9|23242|3977.0|4028.3|0.5071|(fg_dist_mean * fg_dist_gini) / (bg_ratio)|AAAAATTAAT,TCTTTTGAA,TTTCAAAAAA|


Each row of the table corresponds to a primer set.

**score**: the result of the scoring function (**scoring_fn**). There is currently only one scoring function. 

**set_size**: the number of primers in the set.

**bg_ratio**: the length of the background dataset divided by the number of primer binding sites in the background dataset. This is a computationally easy way to approximate mean distance between primer binding sites in the background dataset.

**fg_max_dist**: the maximum distance between any two primer binding sites in the target dataset.

**fg_dist_mean**: the mean distance between primer binding sites in the target dataset.

**fg_dist_std**: the standard deviation of the distances between primer binding sites in the target dataset.

**fg_dist_gini**: the Gini coefficient of the distances between primer binding sites in the target dataset. The Gini coefficient measures the evenness in a dataset where **0** is perfectly even (all values are the same) and **1** is as uneven as possible. Maximizing evenness of primer coverage should maximize evenness of amplification.

**scoring_fn**: the primers that result in the minimum score from the current scoring function `(fg_dist_mean * fg_dist_gini)) / (bg_ratio)` are most optimal given our current thinking. These primer sets minimize the distance between primer binding sites in the target genome (*fg_dist_mean*), minimize the Gini coefficient (*fg_dist_gini*: Gini coefficient values near 0 are the most evenly distributed throughout the target genome), and maximize the distance between primer binding sites in the background dataset (*bg_ratio*)

**primers**: The sequence of the primers in the primer set.


## Summarizing the current results

  At any point in the workflow, you can get a sense the primers that have been collected, those that have passed filters, and the sets that have been identified.
  ```
  $ swga summary
  ```

The output will look like this

```
PRIMER SUMMARY 
  --------------- 
  There are 379124 primers in the database. 
  
  0 are marked as active (i.e., they passed filter steps and 
  will be used to find sets of compatible primers.) Run `swga filter` 
  to identify primers to use. 
  
  The average number of foreground genome binding sites is 51. 
  (avg binding / genome_length = 0.000011) 
  The average number of background genome binding sites is 2800. 
  (avg binding / genome_length = 0.000001) 
  
  No melting temps have been calculated yet. 
  
  
  SETS SUMMARY 
  --------------- 
  There are 0 sets in the database. 
  Run `swga find_sets` after identifying valid primers to begin 
  collecting sets. 
  --------------- 
  
  Report generated from /Users/LAPT0011/swga_workspace/SWGA_FOLDER/primers.db 
```
