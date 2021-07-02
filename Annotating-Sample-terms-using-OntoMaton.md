The current [IDF](https://github.com/bigbio/proteomics-metadata-standard/wiki/Investigation-Description-Format) is generated from the submission.px file format in ProteomeXchange. The submitters will be annotating it at the moment of submission using the [ProteomeXchange Submission Tool](https://www.ebi.ac.uk/pride/markdownpage/submitdatapage). __However__, the new [SDRF for proteomics](https://github.com/bigbio/proteomics-metadata-standard/wiki/Sample-and-Data-Relationship-Format-for-Proteomics) (the file format that contains the metadata about the samples and the RAW files) __MUST__ be annotated manually by the PX submitters. 

By July 2021, the ProteomeXchange consortiums still haven't developed an annotation tool for SDRF proteomics files. However, some existing tools that have been used in the past to annotate SDRFs in transcriptomics can be used to annotate SDRF-proteomics files. 

#### OntoMaton

[OntoMaton](https://github.com/ISA-tools/OntoMaton) facilitates ontology search and tagging functionalities within Google Spreadsheets. Because SDRF-Proteomics is in a nutshell a spreadsheet where the first line (name of the column) is the name of each property of each sample (__characteristics__) or data file (__comment__), the OntoMaton tool can be used to annotate the samples. 

OntoMaton has the following advantages: 

- All the functionalities of [Google Spreadsheets](https://docs.google.com/spreadsheets/u/0/) including copy-paste values, move values from one column to another, delete values, etc. 
- OntoMaton enables to search and find terms in the OLS without leaving the Google Spreadsheet. This facilitates to find the proper term for the property of the sample. 

### Installation

With the new add on infrastructure, installation is very easy. 

1. Click on the 'Add-ons' menu item in your Google Spreadsheet:

<div align="center">
<img src="https://github.com/ISA-tools/OntoMaton/blob/master/figures/ontomaton-fig1.png" width="500">
</div>

2.  Click on 'Get add-ons...' and then search for 'OntoMaton': 

<div align="center">
<img src="https://github.com/ISA-tools/OntoMaton/blob/master/figures/ontomaton-fig2.png?" height="200">
</div>

You should get the following result:

<div align="center">
<img src="https://github.com/ISA-tools/OntoMaton/blob/master/figures/ontomaton-fig3.png" width="500">
</div>

Here you can click on the image and read more about OntoMaton:

<div align="center">
<img src="https://github.com/ISA-tools/OntoMaton/blob/master/figures/ontomaton-fig4.png" width="500">
</div>

3. To install, click on '+FREE'. You will need to authorise OntoMaton Add-on to access your spreadsheets and to connect to external services (the ontology search services we support):

<div align="center">
<img src="https://github.com/ISA-tools/OntoMaton/blob/master/figures/ontomaton-fig5.png" width="500">
</div>


4. You'll then have the OntoMaton app installed. 

<div align="center">
<img src="https://github.com/ISA-tools/OntoMaton/blob/master/figures/ontomaton-fig6.png" width="500">
</div>

You can access it through the 'Add On' menu option.

<div align="center">
<img src="https://github.com/ISA-tools/OntoMaton/blob/master/figures/ontomaton-fig7.png" width="500">
</div>

### Ontology Search

From OntoMaton, you can search three different services within one tool: the [NCBO Bioportal](http://bioportal.bioontology.org/), [Linked Open Vocabularies](http://lov.okfn.org) and [EBI Ontology Lookup Service](https://www.ebi.ac.uk/ols/), and insert the terms in your Google Spreadsheet directly. Full term provenance is recorded for you and later downstream analysis.

<div align="center">
<img src="https://github.com/ISA-tools/OntoMaton/blob/master/figures/ontomaton-fig8.png" width="700">
</div>

### Ontology Tagging

With OntoMaton, you can select a number of spreadsheet cells and then 'tag' them. This means that OntoMaton will take the terms in the cells and send them to BioPortal's Annotator service. The results will come back as a list of the free text terms, showing for each all matches in BioPortal. 

<div align="center">
<img src="https://isatools.files.wordpress.com/2014/04/screen-shot-2014-04-16-at-18-55-27.png?h=500"/>
</div>

### Configuring OntoMaton - Settings


<div align="center">
<img src="https://github.com/ISA-tools/OntoMaton/blob/master/figures/ontomaton-fig9.png" width="500">
</div>

From the settings screen, you can configure:

* How terms should be inserted in to the spreadsheet when not in 'ISA mode' (where the next columns aren't named 'Term Source REF' or 'Term Source Accession'). The two options are as either as a hyperlink to the term in Bioportal/OLS/LOV or as a term name with the hyperlink in parentheses.  
* Restrictions, which specify for zero or more columns (with a name in the first cell), restrictions that should be placed on the search space per each of the ontology lookup services we use (Bioportal/OLS/LOV) E.g. the column 'Label' is restricted to terms from the Chemincal Entities of Biomedical Interest ontology (ChEBI). Please, note that for instance if a column has a restriction over the BioPortal service, the restiction will not have an effect if searching terms with OLS. 


### Restricting OntoMaton's search space

<div align="center">
<img src="https://github.com/ISA-tools/OntoMaton/blob/master/figures/ontomaton-fig10.png" width="600">
</div>

<div align="center">
<img src="https://github.com/ISA-tools/OntoMaton/blob/master/figures/ontomaton-fig13.png" width="600">
</div>


When you add a restriction using the 'Settings' panel for the first time, a 'Restrictions' sheet will be added automatically. This sheet will have the following column headers:
```Column Name | Ontology |	 Branch | Version | Ontology Name | Service```. Then you may define for a particular column header in your spreadsheet what ontology should be searched (or list of ontologies) over what service (BioPortal, OLS or LOV). A restriction will only apply if using the corresponding service for search. 

Additionally, within one ontology restriction, for BioPortal searches, you can restrict to a particular branch of an ontology, providing a way to further restrict the search space.

An example of a google spreadsheet with such functionality can be viewed here: https://docs.google.com/spreadsheet/ccc?key=0Al5WvYyk0zzmdDNLeEcxWHZJX042dS0taXJPNXpJMHc

 
### Video Tutorial

Access the video tutorial showing how to install and use OntoMaton (version 1) [here](http://www.youtube.com/watch?v=Qs0nxGBfQac&feature=player_embedded).
 
### Templates

Templates can be found through accessing them on the google templates site. OntoMaton templates are [here](https://drive.google.com/templates?type=spreadsheets&q=ontomaton).

### Questions

If you have any queries, please email us at [link](mailto:isatools@googlegroups.com). For bug reports, please [use the issue page here](https://github.com/ISA-tools/OntoMaton/issues).

### License

This work is licensed through a [CPAL license](http://isatab.sf.net/licenses/OntoMaton-license.html), meaning that any derivitives should carry a powered by OntoMaton logo, shown here.

![image](http://isatab.sf.net/assets/img/tools/ontomaton-part-of-isatools.png)

### Merchandise

Fancy an OntoMaton t-shirt? We haven't got any to give away...yet! But...you can buy one of these rather snazzy t-shirts from [Spreadshirts](http://antarctic-design.spreadshirt.co.uk/men-s-classic-t-shirt-A22910590/customize/color/2) for just £15!
 
   