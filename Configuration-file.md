A configuration file to tune the whole pipeline is needed. This configuration file can be renamed as users want, and the given name will be passed as a parameter to the pipeline scripts . Here the name `3DCoop_test.cfg` is used for example.

The configuration file is a text file with 2 columns and several rows using the `TAB` as the separator. Multiple values should be separated by `,`.  Here is an example:

```
key	value
species	human
mode	3D
build	hg19
binsize	5kb
dir_in	inputs
dir_out	outputs
cells	K562
fraction	1
cpus	20
cutoffs	0.05
extract_clique	no
pie	true
```
The table view shows as:
|      key       |  value  |
| :------------: | :-----: |
|    species     |  human  |
|      mode      |   3D    |
|     build      |  hg19   |
|    binsize     |   5kb   |
|     dir_in     | inputs  |
|    dir_out     | outputs |
|     cells      |  K562   |
|    fraction    |    1    |
|      cpus      |   20    |
|    cutoffs     |  0.05   |
| extract_clique |   no    |
|      pie       |  true   |

The keys in the first column and corresponding values in the second column are explained:

* `species`: `human` or `mouse`.
* `mode`: `3D` for 3D mode and `1D` for 1D mode.
* `build`: genome build name. *Only* required for 1D mode, such as `hg19`, `hg38`, `mm10`.
* `binsize`: genome bin size name. *Only* required for 1D mode, such as `5kb`, `1Mb`.
* `dir_in`: folder for inputs. It should include peaks and interactions for 3D mode, and only peaks or 1D mode.
* `dir_out`: the results will be stored here.
* `cells`:  ID of tissues or cell types. Multiple IDs can be specified by separating using `,`, such as `K562,GM12878,KBM7`.
* `fraction`: a minimal overlap fraction of peak to assign it to a certain interaction. Multiple values can be specified by separating using `,`. *Make sure* the length is same to the length of `cells`.
* `cpus`: number of threads. `cells` can use different `cpus`, but *make sure* they have the same length.
* `cutoffs`: the cutoff used in ClusterONE for clusters extraction. `auto` can be used to define the cutoff automatically. `cells` can use different `cutoffs`, but *make sure* they have the same length.
* `extract_clique`: extract cliques (subsets of TRs, all adjacent to each other) from clusters. The values are `yes` or `no`, and `no` is recommended because it will use huge memory and days to extract cliques from large clusters.
* `pie`: display pie chart for each TR to indicate TR categories. The values are `true` or `false`. Make sure use `false` for `mouse`, and `true` or `false` for `human` as users want.
