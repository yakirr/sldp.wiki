There are three categories of data available for download.

## Annotations

* [Individual tarballs](https://data.broadinstitute.org/alkesgroup/SLDP/annots/basset/) for each of the 382 Basset-based signed functional annotations derived from ENCODE ChIP-seq experiments analyzed in Reshef et al. 2018, along with signed LD profiles for those annotations. Each tarball contains files `{1..22}.sannot.gz` which are the raw annotation split into chromosomes, and `{1..22}.RV.gz` which are the signed LD profiles split into chromosomes.
* [Single tarball](https://data.broadinstitute.org/alkesgroup/SLDP/annots/basset.tar) containing all 382 signed annotations and signed LD profiles.
* [Basic metadata](https://data.broadinstitute.org/alkesgroup/SLDP/annots/basset.metadata.tsv) about the 382 annotations.
* [Additional annotations](https://data.broadinstitute.org/alkesgroup/SLDP/annots/other) created using DeepSEA, GTRD, and HOCOMOCO and analyzed in Reshef et al. 2018.
* [Signed functional annotations describing the 5-MAF-bin signed background model](https://data.broadinstitute.org/alkesgroup/SLDP/background/) introduced in Reshef et al. 2018, along with signed LD profiles.

## Phenotypes

* [Pre-processed summary statistics](https://data.broadinstitute.org/alkesgroup/SLDP/sumstats/complex/) for each of the 46 diseases and complex traits analyzed in Reshef et al. 2018.
* [Pre-processed summary statistics](https://data.broadinstitute.org/alkesgroup/SLDP/sumstats/molecular_bpntr/) for each of the 13 blood molecular QTL from BLUEPRINT and NTR analyzed in Reshef et al. 2018.
* [Pre-processed summary statistics](https://data.broadinstitute.org/alkesgroup/SLDP/sumstats/molecular_gtexv7_tissues/) for eQTLs from each of the 48 GTEx tissues analyzed in Reshef et al. 2018. [Residualized versions](https://data.broadinstitute.org/alkesgroup/SLDP/sumstats/molecular_gtexv7_tissues/) of these summary statistics are also available, in which we condition on average eQTL effects across all 48 tissues.

## 1000 Genomes reference panel information

* [List of European LD blocks](https://data.broadinstitute.org/alkesgroup/SLDP/refpanel/pickrell_ldblocks.hg19.eur.bed) from Berisa and Pickrell 2016.
* [Block-by-block singular value decompositions](https://data.broadinstitute.org/alkesgroup/SLDP/refpanel/svds_95percent.tar) of 1000 Genomes Phase 3 Europeans for every LD block.
* [Plink files](https://data.broadinstitute.org/alkesgroup/SLDP/refpanel/KG3.tar.gz) for 1000 Genomes Phase 3 European reference panel, at the approximately 10 million SNPs with minor allele count greater than 5.
* [LD scores](https://data.broadinstitute.org/alkesgroup/SLDP/refpanel/LDscore.tar.gz) to all SNPs with minor allele count greater than 5 in 1000 Genomes Phase 3 Europeans.
* [Plink files](https://data.broadinstitute.org/alkesgroup/SLDP/refpanel/KG3.hm3.tar.gz) for 1000 Genomes Phase 3 European reference panel, at the approximately 1 million HapMap 3 SNPs with minor allele count greater than 5.
* [List of rsids](https://data.broadinstitute.org/alkesgroup/SLDP/refpanel/1000G_hm3_noMHC.rsid) of the approximately 1 million HapMap 3 SNPs with minor allele count greater than 5 in the reference panel.