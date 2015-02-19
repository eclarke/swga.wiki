# Parameters Overview

Some of the default parameters will need to be altered to find the best primer sets to selectively amplify a species, depending on the target and the background species. Below are descriptions of parameters that are likely to  impact primer selection and those that are less likely to impact primer selection. Parameters are placed in High Impact or Low Impact categories based on our current experience and are likely to change as this protocol is applied to more systems.  

## HIGH IMPACT PARAMETERS
### Selective primers 
Parameters associated with finding selective primers are utilized by the `count` command and the `filter` command.

  **min_size; max_size**: the minimum and maximum size of the k-mers to be searched

  **max_bg_bind**: maximum number of sites in the background (bg) dataset that a primer binds. If a k-mer binds in MORE locations in the background than is specified by this parameter, that sequence is excluded as a potential primer.

**min_fg_bind**: minimum number of sites in the target (foreground - fg) dataset that a primer binds. If a k-mer binds in FEWER locations in the target than is specified by this parameter, that sequence is excluded as a potential primer.

**min_tm**: the minimum allowable melting temperature of a primer. k-mer sequences with calculated melting temperatures below this parameter value will be excluded as a potential primer. k-mers with very low calculated melting temperatures will rarely or never bind at 30C (the temperature at which the phi29 reaction runs) and thus are not useful to prime the enzyme.  

**max_tm**: the maximum allowable melting temperature of a primer. k-mer sequences with calculated melting temperatures below this parameter value will be excluded as a potential primer. k-mers with very high calculated melting temperatures will bind inaccurately at 30C (the temperature at which the phi29 reaction runs) and thus may prime background locations.

### Primer Sets
Parameters associated with assembling primer sets are utilized by the `find_sets` command.

**min_size**: minimum number of primers in a set. Steph has some comments about this

**max_size**: maximum number of primers in a set. Steph has some comments about this

**max_hetdimer_bind**: maximum number of consecutive complimentary bases between two primers in a primer set. Sesh, can you comment why this is important

**min_bg_bind_dist**: minimum allowable AVERAGE distance between primers in the background dataset. Larger distances between priming sites result in lower levels of amplification by the phi29 enzyme. However, this enzyme has high processivity (~70kb), so the primers may need to be quite far apart. Note that this is an AVERAGE distance, thus some areas of the background may be amplified despite a large values for this parameter.

**max_fg_bind_dist**: The maximum allowable distance between any two primer binding sites in the target (foreground=fg) genome. The expectation is that amplification is negatively correlated with distance between primer binding sites.



 

## LOW IMPACT PARAMETERS
**k-mer size**: This is the number of bases in the primers to be searched. The defaults `min_size = 5;
max_size = 12` were chosen for computational efficiency. Generally, very small primers (<5bp) are not specific and very large primers (>12bp) will have annealing temperatures that are too high and will bind everywhere during the run.


 minimum and maximum number of 