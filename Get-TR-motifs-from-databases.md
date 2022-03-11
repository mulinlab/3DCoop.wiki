Nearly all databases hvae collected TR motifs for many species. Here we use the data for human (*Homo Sapiens*) as the example. The process for data of other species is similar.

### [JASPAR](https://jaspar.genereg.net/)

1. Download PFM data for [**vertebrates**](https://jaspar2018.genereg.net/download/data/2018/CORE/JASPAR2018_CORE_vertebrates_non-redundant_pfms_jaspar.txt) in [**JASPAR CORE**](https://jaspar2018.genereg.net/downloads/).

   ```shell
   wget -c https://jaspar.genereg.net/download/data/2022/CORE/JASPAR2022_CORE_vertebrates_non-redundant_pfms_jaspar.txt
   ```

2. Covert the format.

   ```shell
   # perl DIR_TO_3DCoop/bin/convert_JASPAR.pl DIR_TO_JASPAR/JASPAR_FILE.txt DIR_TO_OUTPUT/OUTPUT_FILE.txt
   perl ./bin/convert_JASPAR.pl ./resource/JASPAR2022/JASPAR2022_CORE_vertebrates_non-redundant_pfms_jaspar.txt ./resource/human_motif_JASPAR2022.txt
   ```

### [CIS-BP](http://cisbp.ccbr.utoronto.ca/)

1. Download data for human from [Bulk downloads page](http://cisbp.ccbr.utoronto.ca/bulk.php). For the "By Species" line, just select "Homo_sapiens" under the "Selection" column. Other options can be kept as the default. Then click "Download Species Archive!" from the "Action" column. Unzip the downloaded file, and rename the folder if you want.

2. Convert the format.

   ```shell
   # perl DIR_TO_3DCoop/bin/convert_CISBP.pl DIR_TO_CISBP DIR_TO_OUTPUT/OUTPUT_FILE.txt
   perl ./bin/convert_CISBP.pl ./resource/CISBP_v2 ./resource/human_motif_CISBPv2.txt
   ```

### [HOCOMOCO](https://hocomoco11.autosome.ru/)

1. Download matrices from [core collection (primary binding models of ABC quality)](https://hocomoco11.autosome.ru/downloads_v11) in [JASPAR format](https://hocomoco11.autosome.ru/final_bundle/hocomoco11/core/HUMAN/mono/HOCOMOCOv11_core_HUMAN_mono_jaspar_format.txt).

   ```shell
   wget -c https://hocomoco11.autosome.ru/final_bundle/hocomoco11/core/HUMAN/mono/HOCOMOCOv11_core_HUMAN_mono_jaspar_format.txt
   ```

2. Convert the format.

   ```shell
   # perl DIR_TO_3DCoop/bin/convert_HOCOMOCO.pl DIR_TO_HOCOMOCO/HOCOMOCO_FILE.txt DIR_TO_OUTPUT/OUTPUT_FILE.txt
   perl ./bin/convert_HOCOMOCO.pl ./resource/HOCOMOCOv11/HOCOMOCOv11_core_HUMAN_mono_jaspar_format.txt ./resource/human_motif_HOCOMOCOv11.txt
   ```