This section explains how to use  main tasks for **Team**:

### **User interface functionality**
  - On the top of home page, there are two information options about Team: **documentation** and **tutorial**.  
  - From **Search** you can upload your [VCF](http://www.1000genomes.org/wiki/Analysis/Variant%20Call%20Format/vcf-variant-call-format-version-41) file and select gene panel. It is possible to manage your own gene panel  from **Settings**.
  - On the bottom of the page, results are visualized in different spaces according to the kind of diagnosis (variants in the primary diagnosis, second diagnosis or other deleterious variants).
 
![team_functionalities](images/team_funcionalities.png)

### Team Inputs:
1. The input is a individual **VCF file**. [Detailed information about VCF (Variant Calling Format).](http://www.1000genomes.org/wiki/Analysis/Variant%20Call%20Format/vcf-variant-call-format-version-41)
2. Optionally you can add your own **gene panel**. Several options:
   - From **Settings** you can custom a gene panel selecting diseases and genes of interest. It is possible to differentiate diseases for a primary or secondary diagnosis.
   - Also you can import your specific panel and work with it from Team.

![team_settings1](images/team_settings1.png)

![team_settings2](images/team_settings2.png)




### How does Team work?:
1. Uploading VCF file and select gene panel. 
2. Running and results are showed by level of diagnosis:
 - Variants in the _primary diagnosis_.
 - Variants in the _second diagnosis_.
 - _Other deleterious variants_.



### Team Outputs:
For selected diseases, Team shows detailed information for each variant: chromosomal location, [SNP id](http://www.ncbi.nlm.nih.gov/SNP/), reference and alternate allele, [PolyPhen](http://genetics.bwh.harvard.edu/pph/index.html), [SIFT](http://sift.jcvi.org/), [consequence type] (http://www.ensembl.org/info/genome/variation/predicted_data.html), [OMIM description](http://www.omim.org/)...   

![team_outputs](images/team_outputs.png)

Clicking  drop down buttons, it is possible order this information for any of these variables and adding  information for new variables. 

![team_variables](images/team_variables.png)


### Examples
We have prepared several examples with eye diseases: Usher, Retinitis Pigmentosa ...

To try these examples, you can download VCF file and start the analysis: 

1.  Upload VCF file
2.  Select or define your gene panel and run. 