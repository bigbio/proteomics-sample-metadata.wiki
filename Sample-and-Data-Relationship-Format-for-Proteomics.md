The [SDRF-Proteomics](https://github.com/bigbio/proteomics-metadata-standard/tree/master/sdrf-proteomics) file format describes the sample characteristics and the relationships between samples and data files. The file format is a tab-delimited one where each ROW corresponds to a relationship between a Sample and a Data file, each column corresponds to an attribute/property of the Sample and the value in each cell is the specific value of the property for a given Sample.

![SDRF for proteomics](https://github.com/bigbio/proteomics-metadata-standard/raw/master/sdrf-proteomics/images/sdrf-nutshell.png)

The SDRF-Proteomics is divided into three main blocks: 

- __characteristics[...]__: These are the sample properties. 
- __comment[...]__: These are the data properties. 
- __factor value[...]__: These are the variables under study. 

The SDRF columns MUST starts with the __source name__ which is the sample accession. For best practices, we recommended to use Sample-1, Sample-2, ... . After the sample accession all the columns correspond to the sample characteristics, for example (__characteristics[organism]__), until the __assay name__ column which starts the Data file section.

The [Data properties section](https://github.com/bigbio/proteomics-metadata-standard/tree/master/sdrf-proteomics#from-sample-data) (__comment__) starts with the __assay name__ which is the Data file accession. After the __assay name__ the following properties (__comment__) are mandatory for SDRF-Proteomics: 

- __comment[label]__: The label is the channel used in multiplex experiments (e.g, TMT126 - check the documentation for the [labelled methods](https://github.com/bigbio/proteomics-metadata-standard/tree/master/sdrf-proteomics#label-data)). If the sample is not label free or the experiments haven't used any multiplex analytical method, the value MUST BE `label free sample`. 
- __comment[fraction identifier]__: The fraction identifier is a __unique__ identifier for each Data file. Fraction identifiers help to identify any type of Fractionation method including: High-performance liquid chromatography, Isoelectric focusing or Off-gel electrophoresis.      

The SDRF-Proteomics file format allows researchers and submitters to go from a simple file format like: 

| source name | characteristics[organism] | characteristics[organism part] | characteristics[biological replicate] | assay name | comment[technical replicate] | comment[fraction identifier] |   comment[label]  | factor value[organism part] |
|:-----------:|:-------------------------:|--------------------------------|:-------------------------------------:|:----------:|:----------------------------:|:----------------------------:|:-----------------:|:---------------------------:|
| Sample-1    | homo sapiens              | heart                          | 1                                     | ms_run 1   | 1                            | 1                            | label free sample | heart                       |
| Sample-2    | homo sapiens              | liver                          | 1                                     | ms_run 2   | 1                            | 1                            | label free sample | liver                       |
   
The previous example, only contains the minimum information a researcher needs to understand the Sample and Data file relationship. The [__factor value__](https://github.com/bigbio/proteomics-metadata-standard/tree/master/sdrf-proteomics#11-sdrf-proteomics-study-variables) is used to define which characteristic from the sample is under study (e.g. organism part). The example can be read as:  __Two different label-free samples (one from the liver and one from the heart in human) with no fractionation are compared__. 

 



 
