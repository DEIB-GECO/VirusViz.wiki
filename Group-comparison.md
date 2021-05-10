The `Group comparison` page shows the comparison of bar plots of variants of multiple sub-populations, by presenting them in a stack. 
Similar to the [Variant distribution](Variant-distribution) page, it provides two working modes, for nucleotides or amino acids.
In addition, two options are available for building tracks:
* Comparing tracks based on the distinct values of specific metadata, chosen by the user
* Comparing tracks representing groups defined by the user in the [Group definition](Group-definition) page

As in the previous screen, also here the user is given the possibility to highlight a specific sequence or specific variants (possibly selected from the variants available in the [Knowledge base](Knowledge-base)). 

In the figure below we show an example use of this page, employing the amino acid working mode, comparing tracks based on the ‘Country’ metadata attribute, therefore listing European countries such as the United Kingdom, Italy, Malta, etc. 
We have selected the Spike protein and highlighted the mutation A222V which appeared in Spain during Summer 2020.

 <p align="center">
<img src="images/compare-new.png" width="850">
</p>

Several controls allow changing the plots in order to improve their comparative visualization; 
plots can be deleted, their order can be changed, their size can be normalized and scaled. 


In addition to filtering variants, as in the [Variant distribution](Variant-distribution) page, it is also possible to ease the visualization and comparative observations by changing the maximum value represented in the Y-axis of the tracks:
* The default setting is the number of sequences present in that group (comparison based on this option is advised when tracks have unbalanced sample sizes).
* The user may instead set the most present variant count as such maximum value on the track (this option allows to compare bars based on their height representing an absolute value, and is advised when tracks have similar sample sizes)

Finally, it is also possible to expand the vertical dimension of plots, by some coefficient. 


The figure below shows an example for amino acids focused on the Spike protein, comparing tracks representing different user-defined groups. Bars are in correspondence with the variants of the [B.1.1.7 lineage](https://virological.org/t/preliminary-genomic-characterisation-of-an-emergent-sars-cov-2-lineage-in-the-uk-defined-by-a-novel-set-of-spike-mutations/563), collectively named the _UK variant_, which is also a region highlighted in blue.
Here we are only showing bars of variants present in less than 99% of the sample.
In addition, as the maximum value on the Y-axis, we chose the "most present variant" computed "over all" the represented tracks. The coefficient '2X' has been selected to expand the vertical dimension of the tracks.


 <p align="center">
<img src="images/group-comparison-2.png" width="850">
</p>



On the left menu of the page, below the button "Plot", we provide a <img src="images/print-report.png" width="100"> button, which allows the user to render the current page for printing. After adding optional notes to the report and clicking on "Print", the user access the custom browser Print tab, where a Destination can be chosen:
* Printer
* Save as PDF (to be saved in the local file system)



**When using VirusViz Group Comparison feature, please mind our recommendations specified at [Disclaimer](Disclaimer) page!**

