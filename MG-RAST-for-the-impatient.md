### MG-RAST Introduction
The MG-RAST pipeline performs quality control, feature (gene) prediction, clustering and similarity-based annotation on nucleic acid sequence datasets using a number of bioinformatics tools.  MG-RAST was built to analyze large **shotgun metagenomic** data sets ranging in size from megabases to terabases.  We also support **amplicon** (16s, 18s, ITS, ...) sequence  and **metatranscriptome** (RNA-seq) sequence datasets. MG-RAST uses comprehensive reference database ([M5NR](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-13-141)). 
Note: The current MG-RAST pipeline is not capable of predicting coding regions from eukaryotes and thus will be of limited use for eukaryotic shotgun metagenomes and/or the eukaryotic subsets of shotgun metagenomes.

The **main principle** of MG-RAST is to compute as much information up front and have the user make informed decisions.
We delay decision making on e.g. parameters for similarity searches until later in the analysis. As a consequence, MG-RAST provides '**smart data products**' and requires user input for e.g. comparisons via the Analysis page. **This means you cannot simply download "the MG-RAST annotation"**, you have to make a decision which database to use and e.g. which e-value parameter to set for annotation transfer. Note: While the [Overview page](http://metagenomics.anl.gov/mgmain.html?mgpage=overview&metagenome=mgm4447103.3) displays a simplified representation, it is not intended to represent the best analysis of the data, it is merely there to help gain initial insights into the data.

**Data on MG-RAST is private** to the submitting user unless shared with other users or made public **by the user**. We strongly encourage the eventual release of data and require **MIxS compliant metadata** ("data describing data") for data sharing or publication. Data submitted with metadata will be given priority for the computational queue.

### Upload
You need to provide (raw or assembled; note we ask that if you submit assembled constructs you also submit the raw data) nucleotide sequence data and sample descriptions ("metadata"). The system accepts sequence data in FASTA, FASTQ and SFF format and metadata in the form or GSC standard compliant checklists (see [Yilmaz et al, Nature Biotech, 2011](http://www.nature.com/nbt/journal/v29/n5/full/nbt.1823.html)).   

**Data and metadata can be uploaded** to the system via either the web interface or a command line tool both are validated after upload. We use the [Metazen](https://standardsingenomics.biomedcentral.com/articles/10.1186/1944-3277-9-18) framework to verify metadata standard compliance and completeness. Metadata can be edited after submission.

In addition to the graphical upload tool in the web interface we support a command line based uploader. If you are comfortable with the command line, you can try the the [scripts](https://github.com/MG-RAST/MG-RAST-Tools) (note, they require installation!). For advanced programmers we also provide a [RESTful API](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004008).

### Reporting problems
We provide a comprehensive [manual](ftp://ftp.metagenomics.anl.gov/manual.pdf), a google forum and finally a help desk. Please be considerate of our time and read the manual and the google forum before contacting the help desk.

If you are having **technical issues**, please bear in mind they might be related to your machine and note that hundreds of researchers are uploading into MG-RAST every week. So before you send a help-desk request you might want to double-check:

*     the version of Firefox you are using 
*     enable Javascript and Cookies
*     disable any additional add-ons (e.g. add-blocker)
*     restart your browser
*     in some cases restarting Windows has helped
*     ensure sufficient RAM is available for the Analysis page

We have heard from researchers that some computers could not upload while the computer next to them worked fine. So as a final step please try another (recent and updated) computer.

### Options
You must choose **quality control** options at the time you submit your job. MG-RAST provides several options for quality control (QC) filtering for nucleotide sequence data, including  removal of artificial duplicate reads, quality-based read trimming, length-based read trimming, and screening for DNA of model organisms (or humans). These filters are applied before the data are submitted for annotation.

### Download
All data and derived products in MG-RAST can be downloaded (provided you have the correct authorization). We aim to make data available in industry standard formats and encourage data re-use. Data is available in form of files produced by the pipeline and as results obtained form our [RESTful API](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004008). Throughout the MG-RAST UI we aim to make data objects available in JSON format for downstream analysis.

### Identifiers
The MG-RAST pipeline assigns a **job number** and puts the data in a queue for computation.  The similarity search step is computationally expensive. Small jobs can complete as fast as hours, while large jobs can spend a week waiting in line for computational resources. Your jobs requested priority and current system load determine your run time, we cannot predict run times.

MG-RAST accession numbers for individual data sets and studies (multiple data sets linked) are assigned at the time of data publication. Valid IDs are study: "`mgp128`" and data set: "`mgm4447903.3`".

### System Requirements
Any recent browser is supported, we test with Firefox. For larger analyses we recommend 16GB RAM or more. The [R client](https://mg-rast.github.io/matR/) and the [scripts](https://github.com/MG-RAST/MG-RAST-Tools) are tested on Linux systems.

### Further reading
The [MG-RAST manual](ftp://ftp.metagenomics.anl.gov/manual.pdf) and Metagenomics-a guide from sampling to data analysis (PMID [22587947](http://microbialinformaticsj.biomedcentral.com/articles/10.1186/2042-5783-2-3)) in Microbial Informatics and Experimentation, 2012 is a review on best practices for experiment design.

MG-RAST uses [SHOCK](http://ieeexplore.ieee.org/abstract/document/7406331/), [AWE](http://ieeexplore.ieee.org/abstract/document/6691723/) and [SkyPort](http://dl.acm.org/citation.cfm?id=2689680).




