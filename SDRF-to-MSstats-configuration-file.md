Installing SDRF-pipelines

## Convert to MSstats annotation file: Usage

```bash
parse_sdrf convert-msstats -s ./testdata/PXD000288.sdrf.tsv -o ./test1.csv
```

- -s  : SDRF file
- -c  : Create conditions from provided (e.g., factor) columns as used by MSstats
- -o  : annotation out file path
- -swath  : from openswathtomsstats output to msstats default false
- -mq  : from maxquant output to msstats default false