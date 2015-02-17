By default, SWGA finds all valid k-mers in the foreground and background genomes and works with those. However, there may be times when you want to work with a specific list of primers during any part of the pipeline. This shows you how to do that.

First, all the primers you want to use should be in the database. If they weren't counted already by `swga count`, you can do it manually. Assuming your list of primers is named `my_primers.txt`, the command is:
```
$ swga count --input my_primers.txt
```
It will automatically skip any primers that already exist, and count the incidences of the primers that do not yet exist in both genomes. _Note_: you cannot add a primer that does not bind at least once to the foreground genome.

Next, you need to find the foreground binding locations and melting temps of these primers (used in the scoring process). They should also be marked as active so that the `find_sets` command uses them. To do this, type:
```
$ swga activate --input my_primers.txt
```

Even if you just want to score a set individually, the set must be passed through this process so that we have the metrics we need to score the set properly. To score a set of primers manually (i.e. without finding it through `find_sets`, use the following command:
```
$ swga score --input my_primers.txt
```
Again, all primers must exist in the database and been activated as shown above. 

