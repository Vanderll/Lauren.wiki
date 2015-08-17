###Steps needed process the 3' array (using a custom mask for normalization)

Note: Important to use a custom mask as genomes get updated all the time and array was designed on whatever reference genome was available at the time.  For our BXD panel, we want 1. probes with perfect matches to the genome, 2. uniquely aligns to the genome and 3. doesn't contain a SNP between the parentals (C57/BL6 & DBA)

1. Get probe sequences for BLATing
  1. Want perfect matches to the reference genome
  1. Want uniquely aligned sequences



1. Update Masks
  1. Download sequence information for the UCSC genome browser.  It is easiest to download the files that are separated by chromosome  
  1. Download probe sequence information from Affymetrix  
  1. Download and install BLAT  
  1. Align probes to new genome