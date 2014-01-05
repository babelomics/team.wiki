This section explains how to use  main tasks for **TEAM**:

### **User interface functionality**
  - On the top of home page, there are two information options about TEAM: **documentation** and **tutorial**.  
  - From **Search** you can select  gene panel and upload [VCF](http://www.1000genomes.org/wiki/Analysis/Variant%20Call%20Format/vcf-variant-call-format-version-41) file. It is possible to manage your own gene panel  from **Settings**.
  - On the bottom of the page, results are visualized in different spaces according to the kind of diagnosis (variants in the primary diagnosis, second diagnosis or other deleterious variants).
 
![team_functionalities](images/team_funcionalities.png)

### TEAM Inputs:
1. The input is a individual **VCF file**. [Detailed information about VCF (Variant Calling Format).](http://www.1000genomes.org/wiki/Analysis/Variant%20Call%20Format/vcf-variant-call-format-version-41)
2. Optionally you can add your own **gene panel**. Several options:
   - From **Settings** you can custom a gene panel selecting diseases and genes of interest. It is possible to differentiate diseases for a primary or secondary diagnosis.
   - Also you can import your specific panel and work with it from TEAM.

![team_settings1](images/team_settings1.png)

![team_settings2](images/team_settings2.png)






TEAM allows users to define their own panels of genes. The definition is based on disease terms obtained from different databases (HGMD-public, HUMSAVAR, ClinVar and COSMIC). Each disease term has the corresponding disease genes associated. The panels so defined are configurable, and new genes can be added or undesired genes removed. Once the panel is configured, the program collects from the databases all the known diagnostic mutations available for the genes in the panel, corresponding to the disease terms selected. There are cases in which the primary diagnostic could be mistaken for another alternative diseases (e.g. in the case of inherited retinal dystrophies or in some inherited deafness, etc.) Therefore, a second diagnostic option can be defined, if necessary, by simply selecting alternative disease terms. Then, the mutations corresponding to these terms found within the genes initially selected for the panel are automatically collected. 


### How does TEAM work?:
Thus, when a VCF file is uploaded in the systems, TEAM searches first for known diagnostic mutation(s). If a hit is found, a diagnostic variant is reported. If not, TEAM uses the second list of alternative diagnostic mutations (if provided). In the case of a second negative result then TEAM reports all the variants of uncertain effect, with a possible deleterious or pathologic effects found in the genes of the panel.

The program uses the conventional SHIFT, PolyPhen and conservation indexes to set pathogenicity thresholds, which can be modified by the user if needed. 



### TEAM Outputs:
For selected diseases, the tool shows detailed information for each variant: chromosomal location, [SNP id](http://www.ncbi.nlm.nih.gov/SNP/), reference and alternate allele, [PolyPhen](http://genetics.bwh.harvard.edu/pph/index.html), [SIFT](http://sift.jcvi.org/), [consequence type] (http://www.ensembl.org/info/genome/variation/predicted_data.html), [OMIM description](http://www.omim.org/)...   

![team_outputs](images/team_outputs.png)

Clicking  drop down buttons, it is possible order this information for any of these variables and adding  information for new variables. 

![team_variables](images/team_variables.png)


### Examples
We have prepared several examples with eye diseases: Usher, Retinitis Pigmentosa ...

To try these examples, you can download VCF file and start the analysis: 

1.  Upload VCF file
2.  Select or define your gene panel and run. 