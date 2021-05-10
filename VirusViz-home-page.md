Once the user has selected a population of interest, she accesses the home page, composed of 6 pages: 
1. [Group definition](Group-definition), for creating named sub-populations of interest; information about groups can be downloaded in FASTA format for sequences, CSV for metadata/amino acid variants, and VCF for nucleotide variants;
1. [Region definition](Region-definition), for creating named regions of interest as (possibly discontinuous) intervals on the nucleotide sequence or on the amino acid sequence of a given protein;
1. [Population report](Population-report), describing for a given group the metadata about sequences as well as aggregate information about their variants;
1. [Sequence report](Sequence-report), describing the properties of each individual sequence, with a download option; 
1. [Variant distribution](Variant-distribution), for showing bar plots of nucleotide and amino acid variants, also supporting the download of an image in PNG format;
1. [Group comparison](Group-comparison), for comparatively showing bar plots of selected groups, also supporting an image download.

<p align="center">
<img src="images/home.png" width="550">
</p>




The most relevant possible interactions among different pages are displayed in the following figure 
(which describes the flow connecting various pages offered to users for controlling the 
interaction and producing reports.
Note that the JSON project,
 as produced after interacting with the system, 
can be downloaded, thereby saving the state for possible continuation if/when the user decides to restart the data analysis at a later time. 

 <p align="center">
<img src="images/interaction_methods.png" width="850">
</p>

