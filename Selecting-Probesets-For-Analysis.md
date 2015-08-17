==Selecting Probesets for Analysis==

====Steps for Prepping Affymetrix Defined Probesets or Transcript Clusters====
#Filter out non-expressed probesets (or transcript clusters) based on detection above background (DABG) levels:

#* Use a DABG p-value <math> < 0.0001 </math> to determine those detected above background

#* Set out some sort of threshold to filter on the number of arrays detected above background.  In the past, I have used a very liberal setting of only 1% of the arrays need to be expressed above background to keep the probeset in the dataset, but have also used as much as 50% of the arrays must be expressed above background (most conservative setting I've used so far).   

#Remove outlier arrays:

#*Create a dendrogram with height = 1 = correlation.  Examine manually.  In the LXS DID paper, used cut-offs distance greater than 0.0025.

#Filter out low heritability probesets (or transcript clusters):

#*Heritability <math> < 0.33 </math> removed from dataset

#Calculate Strain Means

```R
#dataset with rows = probesets and columns = array
means = t(apply(cleanedExprs, 1, function(a) lm(a~as.factor(strain) -1)$coefficients))
colnames(means) = sapply(strsplit(colnames(means), split=")", fixed=TRUE), "[[", 2)
```

#Remove outlier strains:

#*Same method as finding outlier arrays.  Create a dendrogram with height = 1 - correlation.  Examine manually.  

'''Code''': One R file, called preparingExprsData_LVupdated.R has all these steps

====Steps for Prepping RNAseq Derived Transcript Clusters====
#Filter out non-expressed probesets (or transcript clusters) based on detection above background (DABG) levels (so far only done in LXS panel):

#*Use a DABG p-value <math> < 0.0001 </math> to determine those detected above background

#*More than 50% of the RI samples need to be DABG

#Determine Which Probesets Hit the Same Gene/Isofrom

#*Genes/Isoforms are determined on the reconstructed transcriptome based on the parental RNAseq data.  You can make dataset based on those that represent genes or those that represent unique isoforms.  

#Collapse Common Gene/Isoform Probesets

#*For those probesets within a gene/isoform, collapse down into 1 representative value (the 1st principal component) IF the correlation <math> > 0.25 </math>.  Think about creating a dendrogram for each gene/isofrom and just cutting the tree at a correlation = 0.25.  

#Remove outlier arrays

#Filter out low heritability probesets (or transcript clusters):

#*Heritability <math> < 0.33 </math> removed from dataset

#Remove outlier strains

'''Code''': Multiple files.  Laura performed steps 1-3.  I performed steps 4-6 in R, file name is getExprDataset.R

  