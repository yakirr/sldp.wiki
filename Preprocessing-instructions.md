This page describes how to pre-process the data behind the [[minimal example|min-example]].

## For summary statistics

(Note: this section requires that you have a [pre-processed reference panel](#For-reference-panels).)

Summary statistics are pre-processed using the `preprocesspheno` tool from the `sldp` package. This tool does things like retaining only the SNPs that are also in the reference panel, harmonizing allele codings to the reference panel, and multiplying the summary statistics by the `sldp` regression weights. The tool requires as input one file, either plain-text or `gzip`-ed, that is tab-delimited and looks like the following:

    SNP     A1      A2      Z       N
    rs7526076       A       G       -1.302  20883.000
    rs4075116       T       C       1.455   20883.000
    rs3934834       T       C       0.243   20883.000
    ...

If your summary statistics aren't in this format, one way to get them there is by using the [munge_sumstats](https://github.com/bulik/ldsc/blob/master/munge_sumstats.py) script from the `ldsc` project.

Once you've got a file in this format, download the list of regression SNPs, along with LD scores (see the [LD score wiki](https://github.com/bulik/ldsc/wiki)) for your reference panel. You can download all of this for 1000 Genomes Phase 3 Europeans as follows.

    wget https://data.broadinstitute.org/alkesgroup/SLDP/1000G_hm3_noMHC.rsid &&
    wget https://data.broadinstitute.org/alkesgroup/SLDP/LDscore.tar.gz &&
    tar -zxvf LDscore.tar.gz &&
    rm LDscore.tar.gz

You can now preprocess your summary statistics with `sldp` by running the following command.

    preprocesspheno --sumstats-stem CD \
        --svd-stem svds_95percent \
        --print-snps 1000G_hm3_noMHC.rsid \
        --ldscores-chr LDscore/LDscore. \
        --refpanel-name KG3.95 \
        --ld-blocks pickrell_ldblocks.hg19.eur.bed

## For signed functional annotations

## For reference panels