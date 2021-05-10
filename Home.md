[**VirusViz**](http://genomic.deib.polimi.it/virusviz/) is a Web Server for analyzing viral sequences and visualizing their variants and characteristics.
Welcome to the Wiki Page of our application!

### Which need are we addressing?
The pandemic outbreak of the coronavirus disease COVID-19, caused by the virus species SARS-CoV2, 
has created unprecedented attention towards the genetic mechanisms of viruses. 
The sudden outbreak has also shown that the research community 
is generally unprepared to face pandemic crises in a number of aspects, 
including effective visualization services that
support virology and biology knowledge discovery.
We respond to such urgent needs by means of a novel Web Server 
collecting virus sequences and their properties, 
so as to facilitate current and future research studies.

### What is our background?
Thanks to our previous knowledge in human genomics (documented with our
[conceptual model focused on human genomics](https://doi.org/10.1007/978-3-319-69904-2_26), 
[pipeline for genomic data integration](https://ieeexplore.ieee.org/document/9104916), 
and database for genomic sequences, searchable through the [GenoSurf Web Interface](https://doi.org/10.1093/database/baz132)),
we have been able to rapidly design corresponding systems for the domain of viral genomics.

In April 2020, we proposed the [Viral Conceptual Model (VCM)](https://doi.org/10.1007/978-3-030-62522-1_29), 
which was developed by interviewing a variety of experts of the various aspects of virus research 
(including clinicians, epidemiologists, drug and vaccine developers). 
In August 2020, we produced the corresponding curated database [ViruSurf](https://doi.org/10.1093/nar/gkaa846) [http://gmql.eu/virusurf/](http://geco.deib.polimi.it/virusurf/), which integrates viral sequences from NCBI GenBank, RefSeq, COG-UK, NMDC and has a special endpoint for data deposited into GISAID [http://gmql.eu/virusurf_gisaid/](http://geco.deib.polimi.it/virusurf_gisaid/).
At the beginning of 2021, we are proposing VirusViz [http://genomic.deib.polimi.it/virusviz/](http://genomic.deib.polimi.it/virusviz/), 
an instrument to analyze, visualize and inspect viral variants of populations and sub-populations of interest.
 

### What are the assets and novelties of our Web Server?
For many different virus species (now including SARS-CoV-2, SARS-CoV-1, MERS, Dengue, and Ebola),
VirusViz Web Server allows loading viral sequences with their metadata 
and inspecting their metadata, variants, and salient characteristics in 
friendly visualization screens, 
also providing insights on the comparative distributions of different sub-populations.

The system includes light-weight project management for downloading and resuming data analysis sessions, based on the input JSON file, progressively extended as a result of a user's interactions.

The main inputs of VirusViz are:
- user-input FASTA files (plus corresponding metadata in CSV format) for a variety of different viruses (SARS-CoV-2, SARS-CoV, MERS-CoV, Dengue, and Ebola are currently supported);
- a repository of pre-loaded JSON files that are provided to the user (representing interesting populations from NCBI and COG-UK data)
- any application that can produce a correctly formatted JSON file (we provide documentation on how the JSON is formed in [Specification for external services](http://genomic.elet.polimi.it/virusviz/static/#!/specification) page)

VirusViz can also be used as an interface to other systems of the same suite, 
all of which can build the appropriate JSON project needed from VirusViz:
- ViruSurf](http://geco.deib.polimi.it/virusurf/), i.e., a database of viral sequences allowing for metadata and variant selection;
- [EpiSurf](http://geco.deib.polimi.it/virusurf_epitope/#epitope), i.e., a service for searching, quantifying and evaluating mutations over ranges of viral genomes, specifically corresponding to candidate epitopes.

As an additional point, for the SARS-CoV-2 virus, we can highlight interesting mutations 
as collected into a [Knowledge Base](Knowledge-Base), which matches amino acid mutations 
with known effects discussed in recent literature.

### How to navigate this WIKI documentation?

Please use the menu on the top right corner of this WIKI home to navigate this documentation. 

<p align="center">
<img src="images/menu.png" width="250">
</p>

[Input Management](Input-management) addresses all the ways that can be employed to upload (or select) data to be analyzed within VirusViz.

[VirusViz home page](VirusViz-home-page) explains the structure of the website, specifying the interactions that can be operated among the different screens.

In [Demonstrative Examples](Demonstrative-Examples) 
we provide:
* an explanation of our NAR submission [Manuscript examples](Manuscript-examples)
* a **[Quick Walk-through Example](Quick-walk-through-example)**, to make users confident with a simple interaction

Then, to show the full power of VirusViz analysis, we provide several interesting examples in the following sections:
* [Evidence of cases known in the press](Evidence-of-cases-known-in-the-press)
* [Analysis of interesting mutations](Analysis-of-interesting-mutations)
* [Co-occurrence of mutations](Co-occurrence-of-mutations)
* [Different viral species](Different-viral-species)

Please read our page [What we support](What-we-support) to learn more about browser compatibility and the supported size of the input.


```diff
- Please be aware! -
Due to the memory usage limitations imposed by Chrome and Edge browsers,
VirusViz may not work with big input datasets and example projects. 
We strongly advise switching to Firefox or Safari.
```

Full disclosure of all third-party tools used within VirusViz is made on the [External software](External-software) page.
We deeply thank the developers of those tools for their contribution to the community.
