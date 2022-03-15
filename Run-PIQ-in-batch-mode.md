1. Generate the PWM hits for motifs in batch mode

   ```shell
   # bash DIR_TO_3DCoop/bin/PIQ_hit_PWM.sh DIR_TO_PIQ FILE_MOTIF DIR_TO_OUTPUT
   bash ./bin/PIQ_hit_PWM.sh ./PIQ ./resource/human_TR_motif.txt ./output/PIQ/PWM
   ```

   This script will count the total number of motifs in the motif file, and generate the PWM hits for motifs one-by-one.

2. Make calls by combining PWM and BAM for motifs in batch mode

   ```shell
   # bash DIR_TO_3DCoop/bin/PIQ_make_calls.sh DIR_TO_PIQ FILE_MOTIF DIR_TO_PWM FILE_BAM_RDATA DIR_TO_OUTPUT
   bash ./bin/PIQ_make_calls.sh ./PIQ ./resource/human_TR_motif.txt ./output/PIQ/PWM ./output/PIQ/BAM ./output/PIQ
   ```

   This script will count the total number of motifs in the motif file, and make calls for motifs one-by-one.
