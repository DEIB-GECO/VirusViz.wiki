We suggest to use VirusViz with complete sequences, as its functionalities offer their full power in this case.
When the user opens VirusViz from ViruSurf, it is possible to apply a filter that excludes sequences that are shorter than a certain threshold.

Once the user opens the selected dataset, the following mask appears.

<p align="center">
<img src="images/filter-short.png" width="350">
</p>

On the top, in the green box, we indicate the number of initial sequences in the selected sample.
Then, the user can specify a name for the project to be opened (this can be changed also later).
The system recognizes the taxonomy name of the virus present in the sample and communicates the length of the reference sequence for that virus. In this example, we have SARS-CoV-2, with a length of 29903 nucleotide bases.

The system suggests that sequences whose length is below 98% of the reference sequence length are removed from the sample.
The user may adjust such threshold at her preference, by excluding more or fewer sequences.
In the example, if the user leaves the default threshold value (29305 = 98% of 29903), 34 sequences will be excluded.  
This example dataset contains 22 sequences that are very short (below 299 bases long).

<p align="center">
<img src="images/filter-short2.png" width="350">
</p>

Once the user press "Confirm" the dataset is reduced and this cannot be changed anymore.

**Note that, in order to leave the dataset as it is, the user should drag the cursor to 0 bases in the slider**

