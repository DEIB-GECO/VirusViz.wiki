Several published papers or preprint submissions claim particular effects of 
SARS-CoV-2 amino acid variants, 
such as lower or higher disease severity, fatality rate, infectivity, protein stability, sensitivity to convalescent sera or monoclonal antibodies, viral transmission. 
We manually collected these resources through a systematic literature search and organized their content using carefully planned orthogonal categories; variants are annotated with their effects, level of effects, and method used to derive the result. They are then linked to the specific resources that define them. 

Note that, in some cases, the reported effects are contrasting with each other and/or different in their significance. We do not attempt any assessment of the consistency and relevance of these reports, leaving this judgment to the expertise of VirusViz users. 

The following paragraphs show the taxonomy we employ for the effects reported in the literature, their levels and methods of investigation.


## Effect

### Epidemiology
    
* <b><a href="https://doi.org/10.1038/s41597-020-0523-6">Viral transmission</a></b>: the virus capability to pass from a host to another host.
* <b><a href="https://www.cdc.gov/csels/dsepd/ss1978/ss1978.pdf">Infectivity</a></b>: the capability of a transmitted virus to actually establish infection.
* <b><a href="https://doi.org/10.1038/s41591-020-0822-7">Disease severity</a></b>: an assessment of systematic symptoms caused by the virus.
* <b><a href="https://www.cdc.gov/csels/dsepd/ss1978/ss1978.pdf">Fatality rate</a></b>: the proportion of persons who die after the viral infection over the number of confirmed infected people.

### Immunology
    
* <b><a href="https://doi.org/10.1038/s41577-020-0365-7">Sensitivity to convalescent sera</a></b>: as in other infections, the convalescent serum from recovered individuals might be used for prevention and treatment of COVID-19, as it is assumed that convalescent plasma donors may have developed an effective immune response to the offending pathogen.
* <b><a href="https://doi.org/10.1038/s41577-020-0365-7">Sensitivity to neutralizing mAbs</a></b>: measuring the sensitivity of the variants towards monoclonal antibodies - the mechanism in which a subset of antibodies  blocks the viral infection is called neutralization. This kind of sensitivity has a crucial role in vaccine development.
* <b><a href="https://doi.org/10.1073/pnas.2003138117">Binding affinity to host receptor</a></b>: SARS-CoV-2 enters the host cells by binding its receptor-binding domain (RBD), in the spike protein, to a cell receptor called angiotensin-converting enzyme 2 (ACE2). Modifying the binding affinity could lead to a change in the efficacy of cell entering. Hence, binding affinity potentially affects cell infectivity and immune evasion.

### Kinetics
  
* <b><a href="https://doi.org/10.1529/biophysj.105.064485">Protein stability/flexibility</a></b>: Several genetic variations are non-synonymous, thus altering the amino acid composition of viral proteins, which will produce a protein with different degrees of stability or flexibility.
* <b><a href="https://doi.org/10.1002/jmv.26597">Intraviral protein-protein interaction</a></b>: Modified protein structure begotten by mutations can affect protein–protein binding, and intraviral protein–protein interactions are often indispensable in assembly and release of coronavirus. In SARS‐CoV, the interactions between structural proteins are essential for its maturation.


## Level of effect

Effects may be associated with higher, lower, or unaffected levels:

* <b>Higher</b>: the variant's presence leads to an increase of a specific effect.
* <b>Lower</b>: the variant's presence leads to a decrease of a specific effect.
* <b>Unaffected</b>: the variant's presence does not change a specific effect (after testing).

## Method

* <b>Clin</b> = Clinical: the study has been performed on a group of host patients or directly using sequences from databases with clinical metadata.
* <b>Exp</b> = Experimental: an experimental study has been performed on fabricated host cells with synthetically created mutations (e.g., cell lines infected with a synthetic virus, or on animal models, or in vitro).
* <b>Comp</b> = Computational: a study has been performed using computational methods to predict results.
* <b>Inf</b> = Inferred: the results of a study designed for a different effect/mutation have been exploited for inferring this effect as a consequence.




We report an excerpt of the list, which we call `Knowledge Base` in VirusViz; this is updated regularly by browsing several papers, preprints, Virological posts, and reports from GISAID, ECDC, and COG-UK.
It is available for a selection of particular amino acid variants both for the [Group definition](Group-definition) (see image below) and for highlighting specific mutations in the [Variant distribution](Variant-distribution) and [Group comparison](Group-comparison) pages (on the left menu select "Highlight bars: selected variants" and enter the "Variants selector" to access a mask for KB and other variants selection)

<p align="center">
<img src="images/KB-group2.png" width="850">
</p>


In addition, we provide an overview of the KB variants present in the population (or sub-groups) within the [Population](Population) page, as observed below. For example, from here the user can observe that for L452R mutation on Spike, there are two published references respectively reporting on the higher binding affinity to host receptor (obtained with computational methods) and on the lower sensitivity to neutralizing monoclonal antibodies (obtained with experimental methods).


<p align="center">
<img src="images/KB-pop.png" width="850">
</p>
