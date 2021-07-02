As suggested in the guidelines, to convert from [SDRF to MaxQuant](https://github.com/bigbio/proteomics-metadata-standard/wiki/SDRF-to-MaxQuant-analysis) is to install the [sdrf-pipelines](https://github.com/bigbio/sdrf-pipelines) tool. 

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