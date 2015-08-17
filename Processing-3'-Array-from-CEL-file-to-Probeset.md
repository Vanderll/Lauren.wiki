###Steps needed process the 3' array (using a custom mask for normalization)

Note: Important to use a custom mask as genomes get updated all the time and array was designed on whatever reference genome was available at the time.  For our BXD panel, we want 1. probes with perfect matches to the genome, 2. uniquely aligns to the genome and 3. doesn't contain a SNP between the parentals (C57/BL6 & DBA)

1. BLAT probe sequences
  1. Want perfect matches to the reference genome
  1. Want uniquely aligned sequences

1. Find SNPs within probes
  1. Sanger sequenced many inbreds, including the C57/BL6 and DBA/2J.  C57/bL6 is the reference, so just need the DBA/2J SNPs.  As of Aug 17, 2015 this is all aligned to the mm10 genome.  http://www.sanger.ac.uk/resources/mouse/genomes/

1. Update Masks
  1. Download sequence information for the UCSC genome browser.  It is easiest to download the files that are separated by chromosome  
  1. Download probe sequence information from Affymetrix  
  1. Download and install BLAT  
  1. Align probes to new genome