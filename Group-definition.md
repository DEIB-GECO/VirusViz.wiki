The `Group definition` page is used for
defining sub-populations by means of three kinds of filters, respectively on: 
1. metadata attributes (selecting for a given 'Attribute' a subset of  its 'Values')
1. nucleotide variants (selecting the position, mutation type, and original/alternative base, according to the  [IUPAC code](https://www.bioinformatics.org/sms/iupac.html))
1. amino acid variants (selecting a protein and then the position, change type, and original/alternative amino acid letter).
    * from a list of all possible available changes that can occur in the virus species proteins
    * from a list of interesting variants, with effects documented in the literature (e.g., about virulence and disease severity)
 
Here we show the 'Groups' page of VirusViz, for the definition of sub-population of interest of the user.

 <p align="center">
<img src="images/group-definition.png" width="850">
</p>


Here we show the menu for filtering the global population using its describing metadata; for example, we start by selecting the attribute 'collection_date'.
 
 
  <p align="center">
<img src="images/group-definition-attribute.png" width="350">
</p>

Then, we select possible values for this attribute. Note that, to save time, the user may input in the text field a part of the value (e.g., "2020-12") so that only dates containing that string are shown. Then, by clicking on 'check all', only dates of December 2020 will be included. To proceed with the selection of another month, the process can be repeated. In the end, the '+' button should be pressed in order to build the filter (all the values selected up to here are intended in disjunction, i.e., in OR).
 
<p align="center">
<img src="images/group-definition-dates.png" width="350">
</p>

The user may combine the first filter with other ones, e.g., in the following figure we add a filter on the attribute 'isolation_source'. Subsequent filters are intended in conjunction (i.e., in AND). To finally approve the choice, the user will press the green button 'Apply selection'.

<p align="center">
<img src="images/group-definition-attribute-more.png" width="350">
</p>


Then, we show the menu for selecting amino acid variants. This is a complex tab with several options. 

In the top red box, we show the list of variants already selected by the user. These are used to express a filter on the initial population. The different variants may be requested as:
- optional (presence of ANY of the variants in the list allows the selection of a sequence)
- compulsory (presence of ALL the variants in the list allows the selection of a sequence)
- forbidden (presence of NONE of the variants in the list allows the selection of a sequence)

In the bottom red box, we show the masks where the user can define the variants of interest:
- a custom variant, by inserting the protein, position, original and alternative nucleotide/amino acid (e.g., in the example we are selecting N501Y in the Spike)
- a variant from our [Knowledge base](Knowledge-base), denoting variants known for their effects, as reported from publications linked in the table.

 <p align="center">
<img src="images/group-definition-variants.png" width="600">
</p>


Groups should be named, reflecting their selection criteria; the default group 'ALL' includes all the sequences. 
A table summarizes the properties of groups, including the number of sequences within the group and the filtering conditions used in their definition, that can be copied for creating a new group (by pressing the dedicated button 'Copy meta filter'). By pressing the eye-button, one can inspect the filters in the already defined group, see the below image. 

 <p align="center">
<img src="images/group-definition-copy-filters.png" width="550">
</p>


The full group content can be downloaded in suitable formats:
- a multi-FASTA file, 
- a VCF (also compressed) of nucleotide variants
- a CSV metadata file
- a CSV with amino acid variants
Groups can be dropped and recreated when necessary.
