# Quick Start

First, follow the installation instructions (which bring you to step 1 here).

Choose a folder to work in (we'll call it SWGA_FOLDER as a placeholder here) and type the following commands in your terminal:

1. **Init**: Tell SWGA where your foreground and background genomes are. They don't need to be in SWGA_FOLDER.
  ```
  $ swga init
  ```

  This makes a file called 'parameters.cfg' in your SWGA_FOLDER. Take the time to read through it. Each option is broken down by command. You can also specify each of these options when you actually call the command by using 
  ```
  $ swga <command> [--option_name]
  ```
  Finally, you can also change the option in the parameters.cfg file by either editing the file, or calling `swga setopts <command> <option> <new_value>`.
2. **Count**: Count the kmers in the foreground and background genomes. The default kmer size range is 5-12bp. You can change this using the --min_size or --max_size parameters. This step will take a while depending on how big your background genome is, but be patient- if you re-run this it will remember the sizes you've already counted.
  ```
  $ swga count
  ```

  At this point, you can get a sense the primers you've collected:
  ```
  $ swga summary
  ```
  You can type this command at any time to get some statistics about your workflow so far.

4. **Filter**: Choose primers based on various criteria, which can be found by looking in the [filter] section of the parameters.cfg file in your SWGA_FOLDER, or by typing `--help` after the command.
  ```
  $ swga filter
  ```
  By default, the command will select at most 200 primers with the lowest background binding frequency from those that pass the filter. You can try different parameters to this function to select primers with good foreground and background binding rates, and reasonable melting temperatures. When you're happy with the primers you've selected (remember, you can check the statistics with `swga summary`) you can move on to the main part. The command gives you information on how restrictive or permissive your filters are, so you can modify them as necessary and re-run the command.

5. **Find sets**: Now we'll actually find sets of compatible primers using the primers we identified in `swga filter`. For a non-trivial number of primers, there are exponentially many possible sets, so this command takes a long time. Fortunately, you don't have to wait for it to complete to start using its results. We recommend using a terminal with `screen` or `tmux` so that you can leave it running in the background. 
  ```
  $ swga find_sets
  ```
  The `find_sets` command filters possible sets based on their average total binding to the background genome, the maximum distance between primer binding sites in the foreground genome, and a variety of other metrics, including the evenness of binding site distributions. You can specify all these criteria, including a "score" function, as options in your parameters.cfg or as command-line options. By default, the process will stop after it finds 500 valid sets or runs out of sets to find; this may or may not occur quickly based on how restrictive your filters are.

  If you leave `find_sets` running in a separate terminal window, you can open a new window, move to your SWGA_FOLDER, then run `swga summary` to get the best set found so far. The window in which `find_sets` is running will give you a count of how many sets passed your filters, and what the average foreground binding distance is so far. Once you've accumulated some sets, and you want to work with them, move on to the next step.

6. **Export**: You can export info about primers and sets using the `export` command. For instance, to get the top 50 highest ranked sets:
  ```
  $ swga export sets --order_by score --descending --limit 50
  ```
  By default, `export` prints the data to your screen. To save this to a file:
  ```
  $ swga export sets --order_by score --descending --limit 50 > best_sets.txt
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