==Split Whole Genome FASTA File into Chromosome Specific FASTA Files ==

Problem: Trying to BLAT some unannotated RNAseq reads to whole genome.  However, it is taking forever.
Goal: Split up the reference file into multiple reference files and run BLAT for each file.

Found perl script online (http://seqanswers.com/forums/archive/index.php/t-32162.html) named split.pl

::
cd /data2/kiemele/forLaura/rn5_BLAT_20141014/rn5_referenceByChr
perl split.pl /data2/saba/BNLx.SHR/RNA-Seq/index/rn5_No_Random.fa