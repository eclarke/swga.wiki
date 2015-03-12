# Parameters Overview

Some of the default parameters will need to be altered to find the best primer sets to selectively amplify a species, depending on the target and the background species. Below are descriptions of parameters that are likely to  impact primer selection and those that are less likely to impact primer selection. Parameters are placed in High Impact or Low Impact categories based on our current experience and are likely to change as this protocol is applied to more systems.  Parameters that do not impact primer selection but rather are involved in data organization are termed Organizational.

## PARAMETERS TABLE

Below is a table of all parameters, a short definition, and their category. Complete descriptions of the parameters can be found after the table.

|Command | Parameter     | Definition| Category |
|--------|---------------|-----------|----------|
|count, summary, filter, find_sets, export   |[primer_db](#organizational-parameters)|Primer database name|Organizational|
|count, filter, find_sets, export   |[fg_genome_fp](#organizational-parameters)|Path to foreground genome (Specified during `swga init`|Organizational|
|count, filter   |[bg_genome_fp](#high-impact-parameters)|Path to background genome. (Specified during `swga init`)|Organizational|
|count   |[min_size](#high-impact-parameters) |Minimum primer size|High Impact|
|count |[max_size](#high-impact-parameters)|Maximum primer size|High Impact|
|count |[min_fg_bind](#high-impact-parameters)|Minimum binding sites for a primer in the foreground genome|High Impact|
|count |[max_bg_bind](#high-impact-parameters)|Maximum binding sites for a primer in the background genome|High Impact|
|count, find_sets|[max_dimer_bp](#high-impact-parameters)|Maximum consecutive complementary bases allowed between a primer and itself or another primer|High Impact|
|count|[exclude_fp](#high-impact-parameters)|Path to a fasta file of primer sequences to exclude. (Can be specified during `swga init` step)|High Impact|
|count|[exclude_threshold](#high-impact-parameters)|# of binding sites threshold to use for excluding exclude_fp primers|High Impact|
|summary, filter|[bg_length](#organizational-parameters-1)|Length of background genome (autofilled by program)|Organizational|
|summary, filter|[fg_length](#organizational-parameters-1)|Length of foreground genome (autofilled by program)|Organizational|
|filter|[skip_filtering](#high-impact-parameters-1)|Skip the filtering step||
|filter|[max_primers](#high-impact-parameters-1)|Maximum number of primers to keep after filtering||
|filter|fg_min_avg_rate |**should not be user accessible?**||
|filter| bg_max_avg_rate |**should not be user accessible?**||
|filter|[min_tm](#high-impact-parameters-1)|Minimum primer melting temperature||
|filter|[max_tm](#high-impact-parameters-1)|Maximum primer melting temperature||
|find_sets|[min_size](#high-impact-parameters-2)|Minimum set size||
|find_sets|[max_size](#high-impact-parameters-2)|Maximum set size||
| find_sets |[min_bg_bind_dist](#high-impact-parameters-2)|Minimum average distance between primers in a set in the background genome||
| find_sets |[max_fg_bind_dist](#high-impact-parameters-2)|Maximum distance between any two primer binding sites in a set in the foreground genome||
| find_sets |[max_sets](#high-impact-parameters-2)|Maximum number of primer sets to produce||
| find_sets |[workers](#high-impact-parameters-2)|Maximum number of primer sets to produce||
| score |[score_expression](#high-impact-parameters-3)|Expression used to calculate the score for a primer set||
| score |[plugin_score_fun](#organizational-parameters-3)|||
|export|[window_size](#high-impact-parameters-4)|Size of sliding window used to calculate the number of primer binding sites in the bedgraph||


## count

Parameters utilized by the `count` command impact the identification of selective primers.

#### HIGH IMPACT PARAMETERS

**min_size; max_size**: This is the size (number of bases) in the primers to be searched. The defaults `min_size = 5; max_size = 12` were chosen for computational efficiency. Generally, very small primers (<5bp) are not specific and very large primers (>12bp) will have annealing temperatures that are too high and will bind everywhere during the run.

**min_fg_bind**: minimum number of sites in the target (foreground - fg) dataset that a primer binds. If a k-mer binds in FEWER locations in the target than is specified by this parameter, that sequence is excluded as a potential primer.

**max_bg_bind**: maximum number of sites in the background (bg) dataset that a primer binds. If a k-mer binds in MORE locations in the background than is specified by this parameter, that sequence is excluded as a potential primer.

**max_dimer_bp**: maximum number of consecutive complimentary bases between two primers in a primer set. 
Sesh, can you comment why this is important

**exclude_fp**: path to an *exclude* FASTA file of one or more sequences to exclude from the primer search. This file is treated as a third "genome": the program finds all possible primers between the minimum and maximum size and excludes these primers. The stringency of exclusion can be tuned using the `exclude_threshold` parameter.
Excluding primers can be important for decreasing amplification of problematic DNA. Examples include short circular DNA molecules (i.e. mitochondrial genomes) which are preferentially amplified by phi29 or telomeric repeats.

**exclude_threshold**: maximum number of instances of a given primer allowed in the *exclude* FASTA file. Primers that are found more frequently than this threshold will be excluded from further analysis.

#### LOW IMPACT PARAMETERS

#### ORGANIZATIONAL PARAMETERS

**primer_db**: name of the primer database.  By default this will be primers.db and should only need to be changed if you are attempting to store multiple primer databases in the same folder.

**fg_genome_fp**: path to the foreground genome. This is typically filled when running the swga init command.

**bg_genome_fp**: path to the background genome. This is typically filled when running the swga init command.

## filter

Parameters utilized by the `filter` command impact the identification of selective primers

#### HIGH IMPACT PARAMETERS

**skip_filtering**:

**max_primers**:

**min_tm**: the minimum allowable melting temperature of a primer. k-mer sequences with calculated melting temperatures below this parameter value will be excluded as a potential primer. k-mers with very low calculated melting temperatures will rarely or never bind at 30C (the temperature at which the phi29 reaction runs) and thus are not useful to prime the enzyme.  

**max_tm**: the maximum allowable melting temperature of a primer. k-mer sequences with calculated melting temperatures below this parameter value will be excluded as a potential primer. k-mers with very high calculated melting temperatures will bind inaccurately at 30C (the temperature at which the phi29 reaction runs) and thus may prime background locations.

#### LOW IMPACT PARAMETERS

#### ORGANIZATIONAL PARAMETERS

**bg_length**:

**fg_length**:

## find_sets

Parameters utilized by the `find_sets` command  impact the identification of selective sets from the selective primers.

#### HIGH IMPACT PARAMETERS

**min_size**: minimum number of primers in a set. While increasing this value will remove smaller primer sets from the final output, it will not have a significant effect on search time as the algorithm still searches smaller sets to identify larger candidate sets.  
Steph has some comments about this

**max_size**: maximum number of primers in a set. Theoretically, selective sets may be of any size. However, it is unclear if increasing the maximum set size after a point yields better sets. The size of the best set may also depend on the specific foreground and background genomes that are used.  
It is important to note that changing the maximum set size will change the size of the search space and may change the order in which the algorithm searches the space.  
Steph has some comments about this

**min_bg_bind_dist**: minimum allowable AVERAGE distance between primers in the background dataset. Larger distances between priming sites result in lower levels of amplification by the phi29 enzyme. However, this enzyme has high processivity (~70kb), so the primers may need to be quite far apart.  
Note that this is an AVERAGE distance, thus some areas of the background may be amplified despite a large values for this parameter.

**max_fg_bind_dist**: The maximum allowable distance between any two primer binding sites in the target (foreground=fg) genome. The expectation is that amplification is negatively correlated with distance between primer binding sites. Therefore, the goal of this parameter is to ensure that the foreground genome has no large gaps in primer coverage.  
*Importantly*, primer coverage will vary across the genome and this parameter should be *much larger* than the desired average distance between foreground primer binding sites.

**max_sets**:

**workers**:

#### LOW IMPACT PARAMETERS

#### ORGANIZATIONAL PARAMETERS

## score

Parameters utilized by the `score` command impact how the *selectivity* of sets is scored.

## export

Parameters utilized by the `export` command impact how sets are processed for visualization.