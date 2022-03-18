Six folders corresponding to each step will be generated in the output folder which is specified in the configuration file.

* `01_intersection_bed`: corresponding to STEP1, the results in `BED` format by intersecting peaks and chromatin interactions.
* `02_intersection_bedpe`: corresponding to STEP1, the results in `BEDPE` format by intersecting peaks and chromatin interactions. This folder is not avaliable for 1D mode.
* `03_jaccard`: corresponding to STEP2, the Jaccard results (TR pair-wise correlation matrix based on the generalized Jaccard similarity) for TR pairs.
* `04_glasso`: corresponding to STEP3, the Glasso results (precision matrix) for TR cooperation.
* `05_clusterone`: corresponding to STEP4, the results from ClusterONE and modularity analysis of TR cooperation. There are several folders in this folder, while the folder named `08_results` is the final results that users will need.
* `06_network`: corresponding to STEP5, TR cooperation networks in `PDF` and `PNG` format.

As mentioned, the files in `05_clusterone/08_results` are the key results for users. There are 4 files which all use the tissue/cell type name as the prefix:

* `CELLID_clusters_list.txt`: list of TR clusters, one cluster per row, *without* header. The TRs in a cluster are separated by `TAB` and sorted in alphabetical order.
* `CELLID_clusters_score.txt`: scores for each cluster including cluster size, mean density, Glasso score, and so on, with the first line as the header.
* `CELLID_max_cliques.txt`: TR maximum cliques extracted from clusters and related scores including Jaccard and Glasso, with the first line as the header.
* `CELLID_pairs.txt`: TR pairs extracted from clusters and related scores including Jaccard and Glasso, with the first line as the header.
