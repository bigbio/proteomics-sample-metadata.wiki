The [SDRF-Proteomics](https://github.com/bigbio/proteomics-metadata-standard/tree/master/sdrf-proteomics) file format describes the sample characteristics and the relationships between samples and data files. The file format is a tab-delimited one where each ROW corresponds to a relationship between a Sample and a Data file (and channel in the context of labelled samples), each column corresponds to an attribute/property of the Sample and the value in each cell is the specific value of the property for a given Sample.

![SDRF for proteomics](https://github.com/bigbio/proteomics-metadata-standard/raw/master/sdrf-proteomics/images/sdrf-nutshell.png)

The SDRF-Proteomics is divided into three main blocks: 

- __characteristics[...]__: These are properties of the sample of origin. 
- __comment[...]__: These are the data properties. 
- __factor value[...]__: These are the variables under study. 

The SDRF columns MUST starts with the __source name__ which is the sample accession. After the sample accession all the columns correspond to the sample characteristics, for example (__characteristics[organism]__), until the __assay name__ column which starts the Data file section.

The [Data properties section](https://github.com/bigbio/proteomics-metadata-standard/tree/master/sdrf-proteomics#from-sample-data) (__comment__) starts with the __assay name__ which is the Data file accession. After the __assay name__ the following properties (__comment__) are mandatory for SDRF-Proteomics: 

- __comment[label]__: The label is the channel used in multiplexed experiments (e.g, TMT126 - check the documentation for the [labelled methods](https://github.com/bigbio/proteomics-metadata-standard/tree/master/sdrf-proteomics#label-data)). If the sample is not label free or the experiments haven't used any multiplex analytical method, the value MUST BE `label free sample`. 
- __comment[fraction identifier]__: The fraction identifier is a __unique__ identifier for each Data file. Fraction identifiers help to identify any type of Fractionation method including: High-performance liquid chromatography, Isoelectric focusing or Off-gel electrophoresis.      

The values properties within the main three blocks __chracteristics__, __comment__ and __factor value__, MUST be ontology terms that can be found in the [OLS ontology service](https://github.com/bigbio/proteomics-metadata-standard/wiki/OLS:-finding-the-proper-ontology-terms). The SDRF-Proteomics file format allows researchers and submitters to go from a simple file format like: 

| source name | characteristics[organism] | characteristics[organism part] | characteristics[biological replicate] | assay name | comment[technical replicate] | comment[fraction identifier] |   comment[label]  | factor value[organism part] |
|:-----------:|:-------------------------:|--------------------------------|:-------------------------------------:|:----------:|:----------------------------:|:----------------------------:|:-----------------:|:---------------------------:|
| Sample-1    | homo sapiens              | heart                          | 1                                     | ms_run 1   | 1                            | 1                            | label free sample | heart                       |
| Sample-2    | homo sapiens              | liver                          | 1                                     | ms_run 2   | 1                            | 1                            | label free sample | liver                       |
   
The previous example, only contains the minimum information a researcher needs to understand the Sample and Data file relationship. The [__factor value__](https://github.com/bigbio/proteomics-metadata-standard/tree/master/sdrf-proteomics#11-sdrf-proteomics-study-variables) is used to define which characteristic from the sample is under study (e.g. organism part). The example can be read as:  __Two different label-free samples (one from the liver and one from the heart in human) with no fractionation are compared__. 

With the following properties __source name__, __characteristics[biological replicate]__, __assay name__, __comment[technical replicate]__, __comment[label]__, __comment[fraction identifier]__, __factor value[sample property]__, the submitter can annotate the relation between the sample and the data file (and label channel in the context of multiplexed experiment). However, more metadata is needed in order to understand the Sample source, the data acquisition protocol etc. 

## SDRF-Proteomics Sample templates. 

ProteomeXchange partners have defined the [SDRF-Proteomics templates](https://github.com/bigbio/proteomics-metadata-standard/blob/master/templates/README.adoc); a group of guidelines and checklists of minimum sample metadata requested for different types of experiment. For example, for Human datasets the following metadata _MUST_ be provided: 

- source name: Sample identifier
- characteristics[organism]: [Organism](https://www.ebi.ac.uk/ols/ontologies/efo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FOBI_0100026&viewMode=All&siblings=false) 
- characteristics[ancestry category]: [Ancestry category](https://www.ebi.ac.uk/ols/ontologies/efo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FHANCESTRO_0004&viewMode=All&siblings=false)
- characteristics[age]: Age of the individual, the [age should be formatted](https://github.com/bigbio/proteomics-metadata-standard/tree/master/sdrf-proteomics#121-how-to-encode-age) as the specification recommends 
- characteristics[sex]: [Sex](https://www.ebi.ac.uk/ols/ontologies/efo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FPATO_0000047)
- characteristics[disease]: [Disease under study](https://www.ebi.ac.uk/ols/ontologies/efo/terms?iri=http%3A%2F%2Fwww.ebi.ac.uk%2Fefo%2FEFO_0000408&viewMode=All&siblings=false)
- characteristics[organism part]: [Organism part](https://www.ebi.ac.uk/ols/ontologies/efo/terms?iri=http%3A%2F%2Fwww.ebi.ac.uk%2Fefo%2FEFO_0000635&viewMode=All&siblings=false)
- characteristics[cell type]: Cell type
- characteristics[individual]: Unique identifier for the individual or patient
- characteristics[biological replicate]: Biological replicate accession. These variable is related with the __factor value__.  

### Data files metadata

As mentioned before, for each Data file the following metadata is required:

- assay name: Identifier of the file 
- comment[label]: The labelled used in the experiment. Some tools recognise it as channel.   
- comment[fraction identifier]: Fraction identifier accession. If no fractionation is used, all the values should be `1`. 
- comment[technical replicate]: Technical replicate accession. 
- comment[data file]: Data file name, including the extension. 

Additionally, the ProteomeXchange request for every dataset to provides the following properties: 

- comment[cleavage agent details]: [Enzymes and cleavage](https://www.ebi.ac.uk/ols/ontologies/ms/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FMS_1001044&viewMode=All&siblings=false) agents use in the experiment
- comment[instrument]: [MS instrument](https://www.ebi.ac.uk/ols/ontologies/ms/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FMS_1000463&viewMode=All&siblings=false) used to acquire the data. 

Templates are designed to capture the minimum metadata at sample and data level, depending on the type of the experiment. For example for cell line datasets, the __characteristics[cell line]__ MUST be provided.   

### Annotating MS-based metadata 

The ProteomeXchange consortium RECOMMEND providing [additional information to each RAW file](https://github.com/bigbio/proteomics-metadata-standard/tree/master/sdrf-proteomics#102-additional-data-files-technical-properties). These additional information include: 

- comment[modification parameters]: [Post-translational modifications](https://github.com/bigbio/proteomics-metadata-standard/tree/master/sdrf-proteomics#1021-protein-modifications) searched in the experiment. 
- comment[fragment mass tolerance]: [Fragment tolerances](https://github.com/bigbio/proteomics-metadata-standard/tree/master/sdrf-proteomics#1023-precursor-and-fragment-mass-tolerances)
- comment[precursor mass tolerance]: [Precursor tolerance](https://github.com/bigbio/proteomics-metadata-standard/tree/master/sdrf-proteomics#1023-precursor-and-fragment-mass-tolerances)

### 30 minutes introduction to the File format 

[![MAGE-TAB for proteomics Introduction](https://img.youtube.com/vi/TMDu_yTzYQM/0.jpg)](https://www.youtube.com/watch?v=TMDu_yTzYQM "MAGE-TAB for proteomics Introduction, OxO")