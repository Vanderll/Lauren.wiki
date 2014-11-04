==Genetical Genomic Analysis==

====Steps for Performing a Genetical Genomic Analysis====

#Correlate phenotype and expression values

#* Based on your data, perform a correlation (normally Pearson, but that is if data is normal) for every combination of phenotype and expression value (probeset).  

#* Perform FDR (on a per phenotype basis).  For example, we have HXB cardiology data on multiple phenotypes such as DBP, SBP, MAP and so on.  FDR performed on each phenotype at a time (i.e. the number of multiple tests are based on the number of probesets/TC you have in expression dataset).    

#* Threshold cut-off would ideally be FDR < 0.05, but might have to pick a nominal p-value to get enough probesets to move onto the next filtering step.  

#Behvioral and Expression QTL Overlap

#* Look for overlapping bQTL/eQTL regions from those probesets/TC that passed the correlation filter.  

#* Normally have a range (80% Bayesian Credible Interval) for the bQTLs and just see of the eQTL falls within that range.

'''Code''': R file for step 1 (example from LXS DID project): PC1DIDexprCorr_v2.R 

'''TO DO: ORGANIZE AND UPLOAD FILES FOR b/eQTL OVERLAP'''   