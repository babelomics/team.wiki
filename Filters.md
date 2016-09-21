There are several filters to define the best strategy of variant selection. It is possible to choose one or several filtering options at the same time.

 - **Position**:
+ Region: Several possibilities to define a region:
       - _Only one chromosomal region_: 1:1-10000000  
       - _Several regions_ (separated by comma):  1:1-10000000, 2:1-10000000  
       - _Some chromosomes_(separated by comma): 4,5,8 
+ Gene: Only variants for a group of genes. Example: BRCA2,PPL (separated by comma)
+ SNPId: Example: rs9988179,rs140361978 (separated by comma)

![position](images/new/filters/position.png)

 - **Population frequencies**: This filter is based on known population frequencies, including several subpopulations:
+ 1000 Genomes Phase 3: [1000 Genomes](http://www.1000genomes.org/)
+ ESP 6500: [Exome Variant Server](http://evs.gs.washington.edu/EVS/) 
+ Spanish MAF: 
+ ExAC: [Exome Aggregation Consortium] (http://exac.broadinstitute.org/)

![population](images/new/filters/population.png)

 - **Genotype**:

![genotype](images/new/filters/genotype.png)

 - **Quality**:

![quality](images/new/filters/quality.png)

 - **Protein substitution scores**:
+ [SIFT](http://sift.jcvi.org/)
+ [PolyPhen](http://genetics.bwh.harvard.edu/pph2/index.shtml)
+ [CADD](http://cadd.gs.washington.edu/)

![scores](images/new/filters/scores.png)

 - **Conservation**: Set pathogenicity thresholds.
+ PhastCons is a program for identifying evolutionarily conserved elements in a multiple alignment, given a phylogenetic tree. PhastCons essentially does three things:
       - It produces base-by-base conservation scores (as displayed in the conservation tracks in the UCSC browser)
       - It produces predictions of discrete conserved elements (as displayed in the "most conserved" tracks in the browser)
       - It estimates free parameters.
+ PhyloP scores measure evolutionary conservation at individual alignment sites.The scores are interpreted as follows compared to the evolution expected
under neutral drift:
       - _Positive scores_: Measure conservation, which is slower evolution than expected, at sites that are predicted to be conserved.
       - _Negative scores_: Measure acceleration, which is faster evolution than expected, at sites that are predicted to be fast-evolving.

![conservation](images/new/filters/conservation.png)

 - **Consequence types**: Effect. Selecting one or multiple [consequence type](http://www.ensembl.org/info/genome/variation/predicted_data.html). It is possible uncheck or selecting several effects at the same time. The terms are sorted by the [IMPACT] (http://www.ensembl.org/Help/Glossary?id=535) rating of the severity of the variant consequence (high, moderate, low or modifier).

![consequence](images/new/filters/consequence.png)