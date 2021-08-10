As suggested in the guidelines to convert from [SDRF to MaxQuant](https://github.com/bigbio/proteomics-metadata-standard/wiki/SDRF-to-MaxQuant-analysis) the user needs to install the [sdrf-pipelines](https://github.com/bigbio/sdrf-pipelines) tool. 

#### Installing sdrf-pipelines

Installing with pip: 

```bash 
pip install sdrf-pipelines
``` 

Installing with conda: 

```bash 
conda install sdrf-pipelines
```

and update with:

```bash
conda update sdrf-pipelines
```

or use the docker container:

```bash
docker pull quay.io/biocontainers/sdrf-pipelines:<tag>
```

## Convert to MSstats annotation file: Usage

```bash
parse_sdrf convert-msstats -s PXD000288.sdrf.tsv -o msstats.csv 
```

## MSstasts options 

`-s  : SDRF file`

`-c  : Create conditions from provided (e.g., factor) columns as used by MSstats`

`-o  : annotation out file path`

`-swath  : from openswathtomsstats output to msstats default false`

`-mq  : from maxquant output to msstats default false`