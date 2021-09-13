This tutorial will show you how to run a minimal example of `sldp`. The tutorial will take you through installation, data download, and running of the tool. We will use `sldp` to ask whether alleles that are predicted to increase the binding of the transcription factor IRF1 have a genome-wide tendency to increase Crohn's disease risk.

(If you want to quickly run `sldp` on new summary statistics or a new signed functional annotation rather than on annotations/phenotypes that we've already pre-processed, check out the [[quick-and-dirty section of our preprocessing instructions page|Preprocessing-instructions#wait-you-may-not-need-all-this]].)

## In brief...

Copy and paste into your terminal each of the code snippets, in order, up to and including the section entitled "Run `sldp`".

## Install `sldp`

Before beginning, make sure you've installed `sldp` by following the instructions in the [README](https://github.com/yakirr/sldp).

## Download required data

### Signed LD profiles
First, let's download the signed LD profile for IRF1 binding. If you'd like to create your own signed LD profiles, either because you have a new annotation or would like to use a different reference panel, take a look at our [[preprocessing instructions|preprocessing-instructions]].

    wget https://data.broadinstitute.org/alkesgroup/SLDP/annots/basset/SydhK562Irf1Ifng6h.tar.gz &&
    mkdir -p SydhK562Irf1Ifng6h && 
    tar -xf SydhK562Irf1Ifng6h.tar.gz -C SydhK562Irf1Ifng6h &&
    rm SydhK562Irf1Ifng6h.tar.gz

You can browse a set of 382 signed LD profiles by navigating to the `annots/basset` folder on our [data page](https://data.broadinstitute.org/alkesgroup/SLDP/), or [download all of them at once](https://data.broadinstitute.org/alkesgroup/SLDP/annots/basset.tar).

Next, let's download the signed background model that we'll want to control for. This set of signed LD profiles allows us to control for systematic signed effects of minor alleles, which could arise from either population stratification or negative selection.

    wget https://data.broadinstitute.org/alkesgroup/SLDP/background/maf5.tar.gz &&
    tar -xzf maf5.tar.gz &&
    rm maf5.tar.gz

### Reference panel information
Next, let's download the reference panel information that we'll need. This has two parts: singular value decompositions of LD blocks, and SNP metadata. As before, if you'd like to create your own versions of these, see our [[preprocessing instructions|preprocessing-instructions]].

    wget https://data.broadinstitute.org/alkesgroup/SLDP/refpanel/pickrell_ldblocks.hg19.eur.bed && #LD block boundaries
    wget https://data.broadinstitute.org/alkesgroup/SLDP/refpanel/svds_95percent.tar &&             #SVDs of LD blocks
    tar -xf svds_95percent.tar &&
    rm svds_95percent.tar &&
    wget https://data.broadinstitute.org/alkesgroup/SLDP/refpanel/KG3.hm3.tar.gz &&                 #SNP metadata
    tar -xzf KG3.hm3.tar.gz &&
    rm KG3.hm3.tar.gz

(The above downloads will take about five minutes to complete.)

### GWAS summary statistics for Crohn's disease
Next, let's download the GWAS summary statistics we'll be analyzing. This code snippet downloads a version of the summary statistics that is preprocessed so that, e.g., its SNPs and allele codings match those of our reference panel. If you'd like to process your own summary statistics, see our [[preprocessing instructions|preprocessing-instructions]].

    wget https://data.broadinstitute.org/alkesgroup/SLDP/sumstats/complex/CD.tar.gz &&
    tar -zxf CD.tar.gz &&
    rm CD.tar.gz

(This download also includes the original, unprocessed summary statistics in the file `CD.sumstats.gz`.)

All of the preprocessed summary statistics analyzed in Reshef et al. 2018 are available for download in the [summary statistics](https://data.broadinstitute.org/alkesgroup/SLDP/sumstats/) portion of our data page.

## Run `sldp`

We're now ready to run `sldp` on our data. The following command will do so.

    sldp --pss-chr CD.KG3.95/ \
        --sannot-chr SydhK562Irf1Ifng6h/ \
        --background-sannot-chr maf5/ \
        --outfile-stem CD.Irf1 \
        --ld-blocks pickrell_ldblocks.hg19.eur.bed \
        --svd-stem svds_95percent/ \
        --bfile-reg-chr plink_files/1000G.EUR.QC.hm3_noMHC. \
        --seed 0

(The option `--seed 0` is not necessary for a real analysis; it seeds the python random number generator to ensure that the empirical p-value you get will be exactly the same as ours here.)

If all went well, you should see an estimated functional correlation (`rf`) of `4.7%`, with a z-score of roughly `3.3052` and a p-value of `0.000949`.

Experimental feature: if you want to see specific loci where a) there is at least one genome-wide significant SNP for Crohn's, and b) the local relationship between IRF1 binding and Crohn's risk is strong and agrees in direction with the genome-wide trend, try running the above command but adding the flag `--tell-me-stories 0.05`. This flag will cause the software to create plots of genomic regions that meet these criterion, for every annotation whose p-value for directional association to the phenotype is less than `0.05` (and hence for the IRF1 annotation, whose p-value with Crohn's meets this criterion).

## Creating a config file to store defaults

To make your life easier, you can store some of the uninteresting options for `sldp` and its associated utilities in a config file so that you don't have to re-type them as command-line options many times. To do this, create a file called `sldp.config.json` in the working directory, and try copying the following contents into the file. (The example below includes settings for other `sldp`-associated utilities as well, so you may not recognize all the entries.)

    {
        "print-snps":"1000G_hm3_noMHC.rsid",
        "bfile-chr":"plink_files/1000G.EUR.QC.",
        "bfile-reg-chr":"plink_files/1000G.EUR.QC.hm3_noMHC.",
        "ldscores-chr":"LDscore/LDscore.",
        "svd-stem":"svds_95percent/",
        "ld-blocks":"pickrell_ldblocks.hg19.eur.bed",
        "refpanel-name":"KG3.95",
        "background-sannot-chr":["maf5/"]
    }

Once you've done this, you can run the same analysis as above by typing

    sldp --pss-chr CD.KG3.95/ \            # sumstats to analyze
        --sannot-chr SydhK562Irf1Ifng6h/ \ # signed LD profile to use
        --outfile-stem CD.Irf1 \           # desired output file stem
        --config sldp.config.json          # path to config file