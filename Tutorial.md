This section explains how to use  main tasks for **TEAM**:



### **A. User interface functionality**
  - On the top of home page, there are two information options about TEAM: **documentation** and **tutorial**.  
  - From **Search** you can select **gene panel** and upload **[VCF](http://www.1000genomes.org/wiki/Analysis/Variant%20Call%20Format/vcf-variant-call-format-version-41)** file. It is possible to manage your own gene panel  from **Show Panels**.
  - On the bottom of the page, results are visualized in two different spaces: _Diagnostic_ or _Secondary findings_.
 
![team_functionalities](images/team_funcionalities.png)

![team_functionalities](images/team_blank.png)


### B. TEAM Inputs:
1. Standard **[VCF](http://www.1000genomes.org/wiki/Analysis/Variant%20Call%20Format/vcf-variant-call-format-version-41) file**. 
2. **Gene panel**. Several options to get this input:
   - Users can _custom_ a gene panel selecting one or more diseases as primary diagnosis (automatically the panel will get genes associated to these diseases), other genes of interest and specific mutations. 
   - Also you can _import_ your specific panel and work with it from TEAM ([JSON format](http://www.json.org/) is used to save and import panel of genes).

![team_settings1](images/team_panel1.png)


####How to define a gene panel?
The definition is based on disease terms obtained from different databases ([HGMD-public](http://www.hgmd.org/), [HUMSAVAR](http://www.uniprot.org/docs/humsavar), [ClinVar](http://www.ncbi.nlm.nih.gov/clinvar/) and [COSMIC](http://cancer.sanger.ac.uk/cancergenome/projects/cosmic/)). Each disease term has the corresponding disease genes associated. The panels so defined are configurable, and new genes can be added or undesired genes removed.

Once the panel is configured, the program collects from the databases all the known diagnostic mutations available for the genes in the panel, corresponding to the disease terms selected. 

![team_settings2](images/team_settings2.png)

After defining a new gene panel, we can select it in **Search / Panel** (after reloading the tool page).

![team_functionalities](images/team_blank.png)

### C. How does TEAM work?:
When a VCF file is uploaded in the systems, TEAM searches first for known diagnostic mutation(s). If a hit is found, a diagnostic variant is reported. If not, TEAM uses the second list of alternative diagnostic mutations (if provided). In the case of a second negative result then TEAM reports all the variants of uncertain effect, with a possible deleterious or pathologic effects found in the genes of the panel.

The program uses the conventional SHIFT, PolyPhen and conservation indexes to set pathogenicity thresholds, which can be modified by the user if needed. 


![team_functionalities](images/team_blank.png)

### D. TEAM Outputs:
For selected diseases, the tool shows detailed information for each variant: chromosomal location, [SNP id](http://www.ncbi.nlm.nih.gov/SNP/), reference and alternate allele,   [consequence type] (http://www.ensembl.org/info/genome/variation/predicted_data.html), [OMIM description](http://www.omim.org/),  [HGVS cds,  HGVS protein](http://www.hgvs.org/mutnomen/recs.html), [SIFT](http://sift.jcvi.org/), [PolyPhen](http://genetics.bwh.harvard.edu/pph/index.html)...   

![team_outputs](images/team_outputs.png)

Clicking  drop down buttons, it is possible order this information for any of these variables and adding  information for new variables. 

![team_variables](images/team_variables.png)

![team_functionalities](images/team_blank.png)

###E. Examples
We have prepared three  examples with eye diseases:  Retinitis, Usher syndrom ...

To try these examples, you should  download  the folder **Example data**. After unzipping it, you can select one of these VCF files  and start the analysis: 

1.  Upload a VCF file from **Search/VCF file**. For instance: **patient1_R.VCF**.
2.  Select **Panel Retinitis Pigmentosa** from **Search/Panel**. 
3.  Run the analysis.

TEAM will show:
* **Primary diagnostic**: known diagnostic mutations available for the genes in the panel, corresponding to the disease terms selected.
* **Deleterious variants**: other deleterious mutations with a different phenotype.

**Primay diagnostic**:

![panel_retinitis](images/team_example1.png)

**Deleterious variants**:

![panel_retinitis](images/team_example2.png)



