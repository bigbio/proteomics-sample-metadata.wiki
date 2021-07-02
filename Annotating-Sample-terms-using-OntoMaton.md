The current [IDF](https://github.com/bigbio/proteomics-metadata-standard/wiki/Investigation-Description-Format) is generated from the submission.px file format in ProteomeXchange. The submitters will be annotating it at the moment of submission using the [ProteomeXchange Submission Tool](https://www.ebi.ac.uk/pride/markdownpage/submitdatapage). __However__, the new [SDRF for proteomics](https://github.com/bigbio/proteomics-metadata-standard/wiki/Sample-and-Data-Relationship-Format-for-Proteomics) (the file format that contains the metadata about the samples and the RAW files) __MUST__ be annotated manually by the PX submitters. 

By July 2021, the ProteomeXchange consortiums still haven't developed an annotation tool for SDRF proteomics files. However, some existing tools that have been used in the past to annotate SDRFs in transcriptomics can be used to annotate SDRF-proteomics files. 

#### OntoMaton

[OntoMaton](https://github.com/ISA-tools/OntoMaton) facilitates ontology search and tagging functionalities within Google Spreadsheets. Because SDRF-Proteomics is in a nutshell a spreadsheet where the first line (name of the column) is the name of each property of each sample (__characteristics__) or data file (__comment__), the OntoMaton tool can be used to annotate the samples. 

OntoMaton has the following advantages: 

- All the functionalities of [Google Spreadsheets](https://docs.google.com/spreadsheets/u/0/) including copy-paste values, move values from one column to another, delete values, etc. 
- OntoMaton enables to search and find terms in the OLS without leaving the Google Spreadsheet. This facilitates to find the proper term for the property of the sample. 
 
   