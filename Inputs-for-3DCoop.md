Two types of input datasets (`interactions` and `peaks` for 3D mode while only `peaks` for 1D mode) are needed for 3DCoop, so we organize them in one folder named `inputs`:

```shell
mkdir inputs
cd inputs
mkdir interactions peaks
```

###  Data of peaks

The peaks or TR binding events are organized for each tissue/cell type. Please make directory for each tissue or cell type, and put all files of peaks in this directory. Here we call the tissue/cell type as `CELLID` for short.

The peaks are stored in files, one file per TR. The peak file is in BED format with at least 3 columns (chromosome, start and end position) and must be named as ` CELLID_TRID.bed`, such as `K562_CTCF.bed`. The `CELLID` and `TRID` should be changed to real tissue/cell type name and TR name, respectively.

### Data of interactions

The chromatin interactions or chromatin loops should be prepared in two formats, `BEDPE` and `BED` format. 

#### BEDPE file

This file stores the chromatin loops. The `BEDPE` file should contain 8 columns: `chr1`, `start1`, `end1`, `chr2`, `start2`, `end2`, `interaction ID/name`, and `interaction score`. The last column, that is `interaction score`, can be set to 1 when no interaction score is available. The `BEDPE` file should be named as `CELLID.bedpe`, such `K562.bedpe`.

#### BED file

This file stores the genomic intervals from chromatin loops. The `BED` file can be got from `BEDPE` file using the `bedpe2bed.pl` in the `bin` folder. A file named `CELLID.bed` will be generated besides `CELLID.bedpe`, such as `K562.bed` besides `K562.bedpe`.

```shell
perl DIR_TO_3DCoop/bin/bedpe2bed.pl DIR_TO_BEDPE
```