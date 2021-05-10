The `Variant distribution` page provides the bar plot of the variants of a given group, selected from the existing groups. 
The horizontal axis represents positions in the nucleotide or amino acid sequences; each bar's height represents the number of sequences with a mutated nucleotide/amino acid in that position. 
Two working modes are available:
* for nucleotide variants 
* for amino acids variants: in this case, the user should also select a specific protein. After selection, a click on the “Plot” button produces the graph.

The specific structure of the virus sequence is shown with a colored image at the bottom of the bar plot, 
adapted to the specific choice of virus species. 
A slider can be used for zooming to a preferred coordinate range and can add one of the available regions, shown in the plot as a blue named area.
By hovering on the plot, the user may visualize the specific position represented by each bar and the precise sequence changes with its corresponding counts.

From the 'Highliight bars' menu, the user can select different elements to be highlighted in red in the plot:
1. `Selected sequence`: to highlight only the variants belonging to a specific sequence (possibly cliked from the [Sequence report](Sequence-report) table);
1. `Selected variants`: this opens a mask to choose specific variants (e.g., all C to T nucleotide substitutions, as shown in the first figure below) or notable variants (e.g., the 203/204 substitutions in the N protein, as shown in the second figure below).  

The plot can be adjusted by excluding the most popular variants; this adjustment is advised to enhance bar visibility of less frequent variants when mixed with frequent but not relevant variants. One region, selected by means of a region filter, can be added to the plot (e.g., the 3' UTR region, as shown in the first figure below). 

 <p align="center">
<img src="images/variant-distribution-1.png" width="850">
</p>


 <p align="center">
<img src="images/variant-distribution-2.png" width="850">
</p>

Note that it is possible to exclude from the plot the variants whose present is above a given user-defined percentage. For example, from the last picture, here we have excluded variants that are represented in more than the 30% of the group's sequences.

 <p align="center">
<img src="images/variant-distribution-3.png" width="850">
</p>


On the left menu of the page, below the button "Plot", we provide a <img src="images/print-report.png" width="100"> button, which allows the user to render the current page for printing. After adding optional notes to the report and clicking on "Print", the user access the custom browser Print tab, where a Destination can be chosen:
* Printer
* Save as PDF (to be saved in the local file system)
