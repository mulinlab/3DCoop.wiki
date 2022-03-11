### `bedpe2bed.pl`

This script can break chromatin loops into genomic intervals as described previously, that is, transform the `BEDPE` format to unique `BED` format. It can be used by:

```shell
# perl bedpe2bed.pl <DIR (containing one or more BEDPE files)>
perl DIR_TO_3DCoop/bin/bedpe2bed.pl DIR_TO_BEDPE
```

### `extract_jaccard_glasso.pl`

This script can extract pair-wise results of Jaccard or Glasso for multiple TRs from the intermediate results. It can be used by:

```shell
# perl extract_jaccard_glasso.pl <FILE> <TRS (no matter numbers and cases of TR name)>
perl DIR_TO_3DCoop/bin/extract_jaccard_glasso.pl DIR_TO_OUPTUT/03_jaccard/jaccard_CELLID.txt CTCF RAD21 SMC3
perl DIR_TO_3DCoop/bin/extract_jaccard_glasso.pl DIR_TO_OUPTUT/04_glasso/glasso_CELLID.txt ctcf Rad21 SMC3 YY1
```

### `make_genome_bins.pl`

This script can make genome bins required for 1D mode. The bins will be saved into `DIR_TO_3DCoop/resource` folder as `GENOMEBUILD_bins_BINNAME.bed` file, such as `DIR_TO_3DCoop/resource/hg19_bins_5kb.bed`. It can be used by:

```shell
# perl make_genome_bins.pl <GENOME_BUILD> <BINNAME>
perl DIR_TO_3DCoop/bin/make_genome_bins.pl hg19 1kb
perl DIR_TO_3DCoop/bin/make_genome_bins.pl mm10 1Mb
```

### `map_variant2TRpair.pl`

This script can get the variants-associated TRs and TR pairs based on the coordinate of variants. It can be used by:

```shell
# perl map_variant2TRpair.pl <FILE_OF_CFG> <CELL_NAME> <FILE_OF_VARIANTS>
perl DIR_TO_3DCoop/bin/map_variant2TRpair.pl 3DCoop_K562.cfg K562 GWAS_variants.bed
```

* The input file for variants should be in **BED format**. Only the **first 3 columns** (chromosome, start and end position) will be used for processing, while all columns will be copied into the final output file.
* The outputs will be saved in a subdirectory named `07_variants2TRs` in the main output directory.
  * `variants2TRpairs.txt` is the final output. Columns `1~N` are identical to the columns of variants, columns `N+1` and `N+2` are the associated TR and TR pairs. The last column `N+3` indicates the detection method for TR pairs, while `loop` means that it can *only* be detected by chromatin interactions but *not* reported by 3DCoop, and `3DCoop` means that it can be detected by chromatin interactions and also reported by 3DCoop.
  * `snp2peak2bin2loop.txt` contains the mapping relationship between variants, TR peaks, genome bins, and chromatin loops. The first row is a header for columns interpretation. It may be used for checking results.
  * `tmp_*.txt` are intermediate files. Users can ignore and delete them.

### `extract_motif_TR_list.pl`

This script extracts the motif-TR pairs list from the motif file, either the file provided by integrating several resources or the file converted from public databases.

```shell
# perl DIR_TO_3DCoop/bin/extract_motif_TR_list.pl DIR_TO_MOTIF/MOTIF_FILE.txt DIR_TO_OUTPUT/OUTPUT_FILE.txt
perl ./bin/extract_motif_TR_list.pl ./resource/human_TR_motif.txt ./resource/human_TR_motif_list.txt
```