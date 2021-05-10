The `Region definition` page  is used for collecting the definition of named regions of interest, to be highlighted within VirusViz plots; some of them can be read from a predefined list, others can be added by users by specifying either:
* a set of ranges of nucleotide positions, or 
* a set of ranges of amino acid positions within a specific protein. 

Added regions are displayed within two tables.
In the image below we can observe that two region on nucleotides have been selected (3'UTR and s2m) and two regions on amino acids have been selected (Receptor Binding Domain and B.1.351 N (South African)). The latter is the only amino acid variant present in the N protein of the 9 belonging to the South African variant (see its [definition](https://cov-lineages.org/global_report_B.1.351.html)).
Below, the user may define other regions in the appropriate mask or select them from the list below. 

 <p align="center">
<img src="images/region-definition.png" width="850">
</p>


Once the regions have been selected in the upper table, they can be used for highlighting areas of interest in the  [Variant distribution](Variant-distribution) and [Group comparison](Group-comparison) pages. For example, below we show the Variant distribution of a population, where we have highlighted the nucleotide region 3'UTR (see filter on the left and the region highlighted with a blue band at the right-most border of the figure).


 <p align="center">
<img src="images/region-use.png" width="850">
</p>
