This page is part of the MG-RAST help system, please consider a glance at [the manual](ftp://ftp.metagenomics.anl.gov/manual.pdf) if this glossary does not answer your questions.


###Accession numbers and linking to MG-RAST (see also Identifiers)
MG-RAST IDs also serve as accession numbers to be used in publications, they are created after successful submission of the jobs. MG-RAST accession numbers exist for projects and for individual metagenomes. The format for projects is `mgp<INT>` (e.g. [mgp128](http://metagenomics.anl.gov/linkin.cgi?project=mgp128)), the format for shotgun and amplicong metagenomes as well as metatranscriptomes is `mgm<INT>.<INT>`(e.g. [mgm4440283.3](http://metagenomics.anl.gov/linkin.cgi?metagenome=mgm4440283.3) ). 
These unique identifiers are assigned at data publication time.

In your publications you can provide a stable link to an MG-RAST job or project using the following URLs:
* http://metagenomics.anl.gov/linkin.cgi?metagenome=
* http://metagenomics.anl.gov/linkin.cgi?project=

For example, for the metagenome ID 4440283.3 the URL is: http://metagenomics.anl.gov/linkin.cgi?metagenome=mgm4440283.3

Any other identifiers are not permanent identifiers and/or supported by MG-RAST.

###Alpha diversity
A term used in (microbial) ecology to describe the number of distinct species in a given sample.


###Alignment
MG-RAST uses BLAT to find sequences in the metagenomic dataset which are homologous to sequences in the M5NR database. The alignments are the comparison of the two sequences showing the degree of similarity. MG-RAST amino acid alignments are the result of comparing features observed in submitted sequences against sequence databases in M5NR.

###Analysis container
``<<TO BE WRITTEN>>'

###Annotation
For MG-RAST we define an annotation as an automatically assigned of a putative gene function. We attempt to define a function for every sequence submitted to MG-RAST by running BLAT (note not BLAST). Instead of assigning putative functions from just one source we search a large number of databases to provide the user with the option of selecting the source for the functions assigned to their sequences. Users can select to see their functions displayed as e.g. SEED functional assignments or GenBank functions. The user interface offers a selection of annotations that are also used for all comparisons and downstream analyses.


###Data set
A user uploaded set of sequences that was analyzed as a single job in MG-RAST.


###Distance metric
`to be added`


###DRISEE
DRISEE, or Duplicate read inferred sequencing error estimation, is a method described by Keegan et al. PLoS CB 2012 to provide a novel measure for sequencing error for whole genome shotgun metagenomic sequence data.


###Data visibility
Data in MG-RAST can be private to the owner (submitting user), shared (see sharing) with a limited number of people or publicly visible to everyone who uses MG-RAST.


###Features
Features are extracted from nucleic acid sequence data submitted to MG-RAST. Features are also referred to as "genes". Protein coding and ribosomal genes are identified by using FragGeneScan and similarity searches respectively.

#### Filter
TBA


###Functional Hierarchy
Comparing sets of sequences is facilitated by grouping sets of annotations into higher level functional groups. A number of projects curate those functional hierarchies (e.g. SEED SubSystems, COGs, NOGs, KEGG Orthologs). The basis for the assignment to any functional hierarchy is the annotation of the sequences.


###Gene prediction
see Features

###Identifiers
The system provides a number of identifiers, each data set overview page lists the data set identifier, (note that it may be temporary if the data set has not been released to the public yet).

The sample and library identifiers can NOT be used to identify data sets as there might be multiple data sets per sample and/or library. We note that job numbers can be used to identify data sets when communicating with the help desk.

###Inbox
The Inbox is a temporary storage location where you can assemble all of the data required for submission of your metagenomic dataset. The location is private and the contents and can only be viewed by the account owner. Uploaded files in your inbox can be manipulated, e.g. compressed and/or archived files can be unpacked and sequence files can be demultiplexed. Once all the necessary files are present in your inbox you can proceed to submit your dataset(s) to MG-RAST to start the analysis. Files in the inbox will be retained for 4 days before being automatically removed.


### LOG 10
`to be added`


###M5NR
The non-redundant database (Wilke et al, BMC Bioinformatics 2011) contains sequences and annotations from multiple sources. The database is based on the use of MD5 checksums of the sequences, separating sequence data from the annotation data (sequence identifiers, potential species identifiers, and annotations) from multiple publicly available databases. Two databases are maintained for protein and ribosomal sequence data. The protein database sources are GO, IMG, KEGG, NCBI (RefSeq & GenBank), SEED, UniProt, eggNOG and PATRIC, ribosomal sources are RDP, Silva and greengenes.


###Metadata
In its most general form, data describing data. In the way we use it here it generally describes data in addition to the sequence data, e.g. biome, pH, geographical location. Note that accurate metadata in machine readable formats enables a lot of the analysis via MG-RAST or QIIME. We use [Genomics Standards Consortium](http://www.gensc.org).


### Normalisation
`to be added`


###Nucleotide position profile
The nucleotide position profiles shows the relative abundance of all four bases in all reads. It is computed for all shotgun metagenome and metatranscriptome data sets of sufficient size. If the relative base abundance is showing changes across the read length or spikes this might indicate problems with the sequencing run. The display shown also includes the number of un-called bases (Ns).


###Owner
The person who controls access to a data set, this is usually the person who submitted the data set. Ownership can be assigned to another MG-RAST user at upload time if this is not the case, e.g. if a data set is uploaded by a student for a PI.

### PCoA
`to be added`


###Private data
By default a data set in MG-RAST is private and is visible to the submitting user only or shared with other MG-RAST users (see sharing). We reserve the right to delete private data sets after 120 days.


###Project
see [Study](MG-RAST-glossary#study)


###Public data
By default a data set in MG-RAST is only visible to the submitting user. Users can share (see sharing) data sets with other users or decide to make a data set public, in which case it will be visible to all registered users of MG-RAST as well as anonymous unregistered users without a login. Once a dataset has been made public we will maintain it on our servers for the lifetime of the project.


### Recipe
`to be added`


###Sharing
Allow other users to see data stored in MG-RAST. The submitting user can share data sets with other users by entering a valid email address and sending them an invitation.


### Study 
(formerly known as Project)
A study is a group of data sets. A data set can be member of many studies, the primary study (previously primary project) indicates data provenance.
The inclusion of a data set in a study is controlled by the [owner](MG-RAST-glossary#owner) of said study. The web interface provides a study editor.

