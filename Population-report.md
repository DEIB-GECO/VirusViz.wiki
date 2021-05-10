The `Population report` provides a general overview of a given sequence group by providing the following elements:
1. Group selector (either the default 'ALL' group or a user-defined group): via a drop-down menu, the user can choose one group of interest and the whole content of the page is correspondingly updated.
1. Pie-charts for categorical metadata (with values and corresponding percentage within the selected group) and bar-plots for numerical or dates metadata.
1. Heterogeneity score indication, considering both nucleotides and amino acids;
    scores reflect the distance among variants of the sequences of the group, small values indicate that sequences have similar variants.
1. Two tables with observed nucleotide and amino acid variants in the group, ordered by descending order of count.
1. One table with interesting amino acid variants present in the group; these are retrieved from the [Knowledge Base](Knowledge-base), including their effects and pointers to the descriptive literature resources.

 <p align="center">
<img src="images/population-new.png" width="600">
</p>

Tables can be searched using a practical free text search box 
that navigates the full table in search of positions, type of mutations, or particular letters 
denoting nucleotides/amino acids. In the case of the last table, containing variants with associated effects, 
the user may also search using descriptions of the effect: for example, “higher” or “lower”, denoting the 
level of the effect, or “fatality_rate”, “viral transmission”, denoting the type of effect.


At the top right corner of the page, we provide a <img src="images/print-report.png" width="100"> button, which allows the user to render the current page for printing. After adding optional notes to the report and clicking on "Print", the user access the custom browser Print tab, where a Destination can be chosen:
* Printer
* Save as PDF (to be saved in the local file system)