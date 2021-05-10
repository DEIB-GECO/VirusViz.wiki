# ViruSurf

[ViruSurf](http://geco.deib.polimi.it/virusurf/) is an integrated database search server for virus sequences and their variants (on the nucleotide and amino acid level). 
Complete documentation  is provided [HERE](https://github.com/DEIB-GECO/vue-metadata/wiki).

The web interface allows expressing complex search queries in a simple way, freely combining conditions on drop-down menus, expressing metadata attributes and their values.

As an example, in the figure below we filled the field of Country with multiple values (accepted as disjunctive conditions).

<p align="center">
<img src="images/virusurf_input.png" width="650">
</p>

In the figure below, we filled the collection date field, using a calendar mask, to select starting and ending dates of the time period to be considered.

<p align="center">
<img src="images/virusurf_date.png" width="650">
</p>

The user may also choose particular filters on amino acid variants or nucleotide variants.

<p align="center">
<img src="images/virusurf2.png" width="650">
</p>


The result table is computed and automatically shown after each change in the filters.

At the bottom of the page, the user will see the table of results, containing the information on the selected results (plus the number of matched cases in the bottom bar).

**To open VirusViz, sending all the sequences selected in ViruSurf, the user should click on the green VirusViz button on the top right corner of the results table.**


<p align="center">
<img src="images/virusurf4b.png" width="650">
</p>

Note that large numbers of sequences may not open smoothly in VirusViz, due to the performances of the user's machine. 
For this reason, we offer users the possibility to import only amino acid variants (as opposed to full sequences, with also nucleotide variants). The choice can be made from this tab.

<p align="center">
<img src="images/virusurf5.png" width="350">
</p>


```diff
- Suggested limit of sequences from ViruSurf - 
The number of sequences that can be transferred from ViruSurf to VirusViz depends on the performance of the machine. 
As a rule of thumb, we suggest limiting the size of imported datasets: 
**ViruSurf (with sequences and nucleotide)**: 
user uploaded sequences at one time = 5000 (on Firefox/Safari), 3000 (on Chrome/Edge)
**ViruSurf (only with amino acid variants)**: 
user uploaded sequences at one time = 50,000 (on Firefox/Safari), 20,000 (on Chrome/Edge)
Larger sizes may be tried at user's choice.
```





When a user selects a dataset from ViruSurf, it may be that very short (or low-quality) sequences are included. VirusViz provides a mechanism to exclude sequences that are shorter than some user-defined threshold (see [Filter short sequences](Filter-short-sequences) for more details).



# EpiSurf

[EpiSurf](http://geco.deib.polimi.it/episurf/)  is   a   Web   application   for   selecting   viral populations  of  interest  and  then  analyzing  how  their amino  acid  changes  are  distributed  along  epitopes.

The web interface allows expressing complex search queries in a simple way, freely combining conditions on drop-down menus, expressing metadata attributes and their values.

In the figure below, showing the result table of EpiSurf (after selecting 10699 sequences and 24 epitopes), we
highlight the three buttons that allow opening VirusViz in three different modes:
* VirusViz Mutated Seq: for visualizing all sequences that exhibit mutations on the epitope range (i.e., the specific epitope in that row)
* VirusViz All Population: for visualizing all sequences of the selected population (10699 in this example), by highlighting the specific epitope of the row
* VirusViz All Epitopes: for visualizing all sequences of the selected population and all selected epitopes (24 in this example)


<p align="center">
<img src="images/episurf.png" width="800">
</p>



