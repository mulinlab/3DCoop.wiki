Make sure the conda environment (`3DCoop` as example) has been activated before running the pipeline.

The 3DCoop pipeline runs in sequential steps:

```shell
# STEP1: prepare data for Jaccard calculation
perl DIR_TO_BIN/01_02_prepare4jaccard.pl FILE_OF_CFG
# STEP2: Calculate the Jaccard for TR pairs
perl DIR_TO_BIN/03_jaccard.pl FILE_OF_CFG
# STEP3: Run Glasso based on Jaccard values to estimate the precision matrix 
Rscript DIR_TO_BIN/04_glasso.R FILE_OF_CFG
# STEP4: Run ClusterONE based on GALSSO results to identify TR clusters
perl DIR_TO_BIN/05_clusterone.pl FILE_OF_CFG
# STEP55: Visualize the TR cooperation network
perl DIR_TO_BIN/06_network.pl FILE_OF_CFG
```

Here, the `DIR_TO_BIN` is the path to the `bin` directory of the pipeline. The `FILE_OF_CFG` is the path to the configuration file, such as `3DCoop_test.cfg`.