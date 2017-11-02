This page describes how to pre-process the data behind the [[minimal example|minimal-example]].

## For summary statistics

(Note: this section requires that you have a [pre-processed reference panel](#for-reference-panels).)

Summary statistics are pre-processed using the `preprocesspheno` tool from the `sldp` package. This tool filters down to only the SNPs that are also in the reference panel, harmonizes allele codings to the reference panel, and multiplies the summary statistics by the `sldp` regression weights. The tool requires as input one file, either plain-text or `gzip`-ed, that is tab-delimited and looks like the following.

    SNP        A1      A2      Z       N
    rs7526076  A       G       -1.302  20883
    rs4075116  T       C       1.455   20883
    rs3934834  T       C       0.243   20883
    ...

If your summary statistics aren't in this format, one way to get them there is by using the [munge_sumstats](https://github.com/bulik/ldsc/blob/master/munge_sumstats.py) script from the `ldsc` project.

Once you've got a file in this format, download the list of regression SNPs, along with LD scores (see the [LD score wiki](https://github.com/bulik/ldsc/wiki)) for your reference panel. You can download all of this for 1000 Genomes Phase 3 Europeans as follows.

    wget https://data.broadinstitute.org/alkesgroup/SLDP/1000G_hm3_noMHC.rsid &&
    wget https://data.broadinstitute.org/alkesgroup/SLDP/LDscore.tar.gz &&
    tar -zxvf LDscore.tar.gz &&
    rm LDscore.tar.gz

You can now preprocess your summary statistics with `sldp` by running the following command.

    preprocesspheno --sumstats-stem CD \
        --refpanel-name KG3.95 \
        --svd-stem svds_95percent/ \
        --print-snps 1000G_hm3_noMHC.rsid \
        --ldscores-chr LDscore/LDscore. \
        --ld-blocks pickrell_ldblocks.hg19.eur.bed \
        --bfile-chr plink_files/1000G.EUR.QC.

You can save yourself some typing by creating the config file described in the [[minimal example|minimal-example#creating-a-config-file-to-store-defaults]] tutorial) and then just running

    preprocesspheno --sumstats-stem CD \
        --refpanel-name KG3.95 \
        --config sldp.config.json

Note: if you want to parallelize this over chromosomes, you can have the `preprocesspheno` command just look at the i-th chromosome by adding the flag `--chroms i`.

## For signed functional annotations

The `preprocessannot` tool from the `sldp` package turns signed functional annotations into signed LD profiles. To get started, you need a reference panel with genotype information at the same set of SNPs that you'll have a signed functional annotation for. The match doesn't have to be perfect, but the better it is, the better powered you'll be. You can download a reference panel with information on approximately 10 million SNPs created from 1000 Genomes Phase 3 Europeans using the following code.

    wget https://data.broadinstitute.org/alkesgroup/SLDP/KG3.tar.gz &&
    tar -xzf KG3.tar.gz &&
    rm KG3.tar.gz

(Note that this is different from the download of `KG3.hm3.tar.gz` that you carried out in the [[minimal example|minimal-example]]; that reference panel only has information on the approximately 1 million SNPs that are used in the actual regression performed by `sldp`.)The input format for signed functional annotations has two options

Next, you'll need a signed functional annotation. The input format for this is to have one file per chromosome, with filenames in the format name.i.sannot.gz, where i represents chromosome number and runs from 1 to 22. Each of these files should be tab-delimited, should contain one line per SNP, and should look like this

    SNP        A1      A2      annotname
    rs7526076  A       G       0.3
    rs4075116  T       C       0
    rs3934834  T       C       -0.9
    ...

where `A1` denotes the effect allele and `annotname` denotes the name of the annotation. To save space, you can also omit the first three columns; in this case, the software will read the SNP names and allele codings from the reference panel. However, if you do this, you must ensure that the annotation contains the same SNPs in the same order and with the same allele coding as the reference panel! If not, you will find nothing in your data.

Let's pre-process the IRF1 annotation used in the [[minimal example|minimal-example]]. To do this, first download the signed functional annotation

    wget https://data.broadinstitute.org/alkesgroup/SLDP/annots/SydhK562Irf1Ifng6h.tar &&
    tar -xf SydhK562Irf1Ifng6h.tar &&
    rm SydhK562Irf1Ifng6h.tar &&
    # Delete the signed LD profiles, because we'll re-generate them
    rm SydhK562Irf1Ifng6h/*.{RV,info}.gz  

You can then run the `preprocessannot` tool as follows.

    preprocessannot --sannot-chr SydhK562Irf1Ifng6h/ \
        --bfile-chr plink_files/1000G.EUR.QC. \
        --print-snps 1000G_hm3_noMHC.rsid \
        --ld-blocks pickrell_ldblocks.hg19.eur.bed

As above, if you've created a [[config file|minimal-example#creating-a-config-file-to-store-defaults]] then you can just run

    preprocessannot --sannot-chr SydhK562Irf1Ifng6h/ \
        --config sldp.config.json

If you've correctly pre-processed your annotation, you should see the files `SydhK562Irf1Ifng6h/{1..22}.RV.gz`, which are the signed LD profiles of the annotation, along with the files `SydhK562Irf1Ifng6h/{1..22}.info`, which contain basic information about the annotation.

Note: if you want to parallelize this procedure over chromosomes, you can have the `preprocessannot` command just look at the i-th chromosome by adding the flag `--chroms i`.

## For reference panels

The `preprocessrefpanel` tool from the `sldp` package computes a truncated singular value decomposition (SVD) for each LD block in the reference panel. These SVDs are later used to weight the regression conducted by `sldp`.

You'll need to have your reference panel in plink format. To see as an example how to process our 1000 Genomes Phase 3 European reference panel, first download the genotype data.

    wget https://data.broadinstitute.org/alkesgroup/SLDP/annots/KG3.tar.gz &&
    tar -xzf KG3.tar.gz &&
    rm KG3.tar.gz

Then run

    preprocessrefpanel --svd-stem svds_95percent \
        --bfile-chr plink_files/1000G.EUR.QC. \
        --print-snps 1000G_hm3_noMHC.rsid \
        --ld-blocks pickrell_ldblocks.hg19.eur.bed

or, if you've created a [[config file|minimal-example#creating-a-config-file-to-store-defaults]], you can just run

    preprocessrefpanel --config sldp.config.json

Note: pre-processing the reference panel can take a while. If you want to parallelize the procedure over chromosomes, you can have the `preprocessrefpanel` command just look at the i-th chromosome by adding the flag `--chroms i`.