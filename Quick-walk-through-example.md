In this page we provide a quick walk-through example to make users confident with the simple interaction of VirusViz. 

The used example JSON project can be downloaded <a id="raw-url" href="https://github.com/DEIB-GECO/VirusViz/blob/main/demonstrative_example.json.gz?raw=true">HERE</a> (this link will download the file to your local machine, in the default folder of downloads).

Once [http://genomic.deib.polimi.it/virusviz/](http://genomic.deib.polimi.it/virusviz/) is accessed, you can upload the example just downloaded on your machine, by clicking on the button on the top right corner as indicated in the figure.

<p align="center">
<img src="images/examples/demo1.png" width="400">
</p>

We then access the Project home page, which indicates the number of contained sequences (28) and groups (6) and lists the pages available in VirusViz to analyze the selected population.

<p align="center">
<img src="images/examples/demo2.png" width="600">
</p>

In the top green bar, we click on **Groups**, to reach the [Group-definition](Group-definition) page. 
From this page, we can see that six groups have already been defined during previous use of this project (which was then saved as a JSON file).
For each group you can save:
* a [multi-FASTA](https://en.wikipedia.org/wiki/FASTA_format) (containing all the FASTA of the single sequences)
* a CSV containing the metadata information
* a [VCF](https://samtools.github.io/hts-specs/VCFv4.2.pdf) with nucleotide variants  or its compressed version
* a CSV containing the amino acid variants


<p align="center">
<img src="images/examples/demo3.png" width="600">
</p>

If you want to create a new group, you can use:
* Metadata filters (e.g., Isolation_Source = oronasopharynx),
* amino acid variant filters (the variant can be specified manually or chosen from the [Knowledge base](Knowledge-base) table, where important mutations are listed) -- we chose for example the P13L in the N protein
* nucleotide variant filters (specifying a position, an original and an alternative nucleotide (specified according to the  [IUPAC code](https://www.bioinformatics.org/sms/iupac.html))

In order to save a group, we need to assign it a name and press "Create group". The group will be visualized along with the number of sequences that are comprised, and an "eye" symbol to review the applied filters. For our demonstration example these are the filters:

<p align="center">
<img src="images/examples/demo4.png" width="600">
</p>


In the top green bar, we click on **Regions**, to reach the [Region-definition](Region-definition) page. 
From this page, we can see that a set of ranges of nucleotide positions and a set of ranges of amino acid positions within a specific protein.
In the image, in the first squared box, we have selected the nucleotide region 5'UTR by clicking on "Select Region" blue button in the pre-defined list. In the second squared box, we are adding a new amino acid change by setting the name 'User1', type amino acid, protein E, from 20 to 30 coordinates.

<p align="center">
<img src="images/examples/demo4b.png" width="600">
</p>

By clicking on **Population** on the top green bar, we continue to the [Population report](Population-report) page, where we can choose to visualize the default group "ALL" or others that have been previously defined.

<p align="center">
<img src="images/examples/demo5.png" width="300">
</p>

For the selected group, you can explore 5 informative sections:
1. Pie-charts (dedicated to string fields) and bar-plots (dedicated to numerical/date fields)
2. Heterogeneity scores (for each pair of sequences within the selected group, the number of different variants is counted and then averaged over the number of sequences), which are particularly useful if compared between different groups
3. A list of observed nucleotide mutations (here for example A23403G, C3037T, and C241T are present in 26 sequences out of 28)
4. A list of observed amino acid changes (D614G is present in 26 sequences, P323L in 24, and so on so forth)
5. A list of amino acid variants present in the group, annotated with effects from literature (i.e., they bring a higher o lower effect in terms of infectivity, protein stability, or virulence, according to manually retrieved recent papers)

<p align="center">
<img src="images/examples/demo6.png" width="500">
</p>

By clicking on **Sequences** on the top green bar, we continue to the [Sequence report](Sequence-report) page;
here we have a tabular report in which you can visualize - for a selected group - the list of sequences with their characteristics. 
If the Metadata "+" buttons are clicked, the metadata section is expanded.

<p align="center">
<img src="images/examples/demo7.png" width="500">
</p>

After the Metadata section, we have a number of meaningful columns, indicating the number of nucleotide variants, of amino acid variants, of variants from the Knowledge Base. Finally, you can request to compute the sequences that are closest to one within the VirusViz project that is being inspected.
Each number is a clickable button that leads to the list of corresponding information. 

<p align="center">
<img src="images/examples/demo8.png" width="500">
</p>

<!--For example, if we click the "Closest sequences" button for the first sequence, we will see this table

<p align="center">
<img src="images/examples/demo9.png" width="500">
</p>
-->

Each sequence can be downloaded individually or opened in the [Variant distribution](Variant-distribution) page, by clicking the blue button "Visualize".

Let's click on the first one (Sequence ID MT594401.1). The system will automatically open the [Variant distribution](Variant-distribution) page (which can also be accessed by clicking on **Distribution** on the top green bar, see [Variant distribution](Variante-distribution) page).
Here we will click on the blue button "Plot".

<p align="center">
<img src="images/examples/demo10.png" width="1000">
</p>

We visualize the nucleotide variant distribution of the full project where the bars representing variants contained in Sequence MT594401.1
are highlighted in red.
On this page we could also choose other groups (different from the default "ALL") or select a different task: instead of "Highlight bars: selected sequence", we may press on "Highlight bars: selected variants" and then on "Variants Selector". Here for example we chose to highlight any variant in position 14408.

<p align="center">
<img src="images/examples/demo11.png" width="500">
</p>


This leads to the following result on the plot.

<p align="center">
<img src="images/examples/demo12.png" width="1000">
</p>

On this page it is also possible to use the "Amino Acids" mode, to visualize variant distribution on the amino acid level for each available protein for a given virus. For example, for SARS-CoV-2 this is the list of proteins that can be visualized.

<p align="center">
<img src="images/examples/demo13.png" width="300">
</p>

Once selected and pressed "Plot" the bar plot axis will represent the amino acid coordinates of the selected protein (e.g. Spike's length is 1273).

<p align="center">
<img src="images/examples/demo14.png" width="1000">
</p>

Finally, by clicking on **Compare** on the top green bar, you may access the [Group comparison](Group-comparison) page,
 to compare different distributions either on the **nucleotide** or on the **amino acid** level. Also, you may compare tracks:
1. selected on the base of different values for a particular metadata attribute
2. selected as representing a specifically defined group

Here is an example of  the first option, using values of the Country attribute to define tracks.
<p align="center">
<img src="images/examples/demo15.png" width="1000">
</p>

Here is an example of the second option, using the two groups N_203/204mutation and C->A to compare.
<p align="center">
<img src="images/examples/demo16.png" width="1000">
</p>

Once your analysis has terminated, you should save her project (also the created groups will be saved) by clicking on the "Save Project" button on the top right corner. This will save to her machine a compressed JSON file containing all the data of her project, ready to be restored at a later time. 

