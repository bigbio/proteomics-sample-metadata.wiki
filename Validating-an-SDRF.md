Before submitting to ProteomeXchange, researchers and submitters should validate their [SDRF-Proteomics file format](https://github.com/bigbio/proteomics-metadata-standard/tree/master/sdrf-proteomics). While the PX submission tool allows users to validate their SDRF-Proteomics files, we recommend users to validate locally their files before submission. How can this be done? 

### sdrf-pipelines validator 

The [sdrf-pipelines Python tool](https://github.com/bigbio/sdrf-pipelines) can be used to locally validate SDRF-Proteomics files.  

#### Installing with pip: 

```bash 
pip install sdrf-pipelines
``` 

#### Installing with conda: 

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

#### Validating and SDRF-Proteomics file 

`parse_sdrf validate-sdrf --sdrf_file {here_the_path_to_sdrf_file}`

The validation will run two levels of validation: __schema validation__ and __semantic validation__. The __schema validation__ checks that the structure of the file is valid: the columns, the spaces, etc... The semantic validation checks that the values in the properties can be found in [OLS ontology service](https://github.com/bigbio/proteomics-metadata-standard/wiki/OLS:-finding-the-proper-ontology-terms) and they are valid for the corresponding property. For example, the values in __characteristics[organism]__ should be present in the OLS ontology service under the [following term in EFO ontology](https://www.ebi.ac.uk/ols/ontologies/efo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FOBI_0100026)