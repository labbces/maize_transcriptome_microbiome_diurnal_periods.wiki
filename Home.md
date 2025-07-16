# Welcome to the maize_transcriptome_microbiome_networks wiki!

## Transcriptome analysis



## Microbiome analysis

### Taxonomic Assignment (GTDB)

Following [this tutorial](https://forum.qiime2.org/t/how-to-train-a-gtdb-ssu-classifier-using-rescript/25725) to train a classifier with the GTDB SSU sequences. Currently, I (RACS) am using `qiime2-amplicon-2024.5` for this (which comes with rescript).

```bash
wget https://data.qiime2.org/distro/amplicon/qiime2-amplicon-2024.5-py38-linux-conda.yml
conda env create -n qiime2-amplicon-2024.5 --file qiime2-amplicon-2024.5-py38-linux-conda.yml
```

Since the most recent GTDB version was not available on rescript from qiime2-amplicon-2024.5 (GTDB 220), I (RACS) used v.214 (previous release):

```bash
qiime rescript get-gtdb-data --p-version '214.1' --p-db-type 'SpeciesReps' --p-domain 'Both' --o-gtdb-taxonomy gtdb-214-both-tax.qza --o-gtdb-sequences gtdb-214-both-seqs.qza --verbose
```

Training the classifier:

```bash
qiime feature-classifier fit-classifier-naive-bayes --i-reference-reads gtdb-214-both-seqs.qza --i-reference-taxonomy gtdb-214-both-tax.qza --o-classifier gtdb-214-both-classifier.qza
```

OTU representative sequences were shared by Prof. Wallace and were used in classification with the GTDB classifier created above. First, sequences were imported to qiime2 artifact:

```bash
qiime tools import --input-path /media/rsantos/4TB_drive/Projects/UGA_RACS/16S/Wallace_et_al_2018_1/Workflow/2_QiimeOtus/rep_set.fna --output-path rep_set.qza --type 'FeatureData[Sequence]'
```

Running the classifier:

```bash
qiime feature-classifier classify-sklearn --i-reads rep_set.qza --i-classifier /media/rsantos/4TB_drive/Projects/UGA_RACS/16S/GTDB/gtdb-214-both-classifier.qza --o-classification gtdb-214_rep_set_taxonomy.qza
```

## Integration of microbiome and transcriptome