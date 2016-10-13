This section explains how to use  main tasks for **TEAM**:

[TEAM](http://team.babelomics.org/old)

### **A. User interface functionality**
  - On the top of home page, there are two information options about TEAM: _documentation_ and _tutorial_.  
  - From _Search_ you can select _Panel_ and upload **[VCF](http://www.1000genomes.org/wiki/Analysis/Variant%20Call%20Format/vcf-variant-call-format-version-41)** file. It is possible to manage your own gene panel  from _Show Panels_.
  - On the bottom of the page, results are visualized in two different spaces: _Diagnostic_ or _Secondary findings_.
 
![team_functionalities](images/team_funcionalities.png)

![team_blank](images/team_blank.png)


### B. TEAM Inputs:
1. Standard **[VCF](http://www.1000genomes.org/wiki/Analysis/Variant%20Call%20Format/vcf-variant-call-format-version-41) file**. 
2. **Gene panel**. Several options to get this input:
   - Users can _custom_ a gene panel selecting one or more diseases as primary diagnosis (automatically the panel will get genes associated to these diseases), other genes of interest and specific mutations. 
   - Also you can _import_ your specific panel and work with it from TEAM ([JSON format](http://www.json.org/) is used to save and import panel of genes).


![team_blank](images/team_blank.png)

####B.1. How to define a gene panel?

The definition is based on disease terms obtained from different databases ([HGMD-public](http://www.hgmd.org/), [HUMSAVAR](http://www.uniprot.org/docs/humsavar), [ClinVar](http://www.ncbi.nlm.nih.gov/clinvar/) and [COSMIC](http://cancer.sanger.ac.uk/cancergenome/projects/cosmic/)). Each disease term has the corresponding disease genes associated. The panels so defined are configurable, and **new genes can be added or undesired genes removed**. Also is possible to **add specific mutations**.   

Once the panel is configured, the program collects from the databases all the known diagnostic mutations available for the genes in the panel, corresponding to the disease terms selected. 

From _Panels_ windows we can manage gene panel:
 
![team_panel1](images/team_panel1.png)

After selecting _New Panel_ we can get variants from several sources: diseases, genes of interest or specific mutations:

![team_panel2](images/team_panel2.png)

![team_blank](images/team_blank.png)

This example shows a gene panel named **LUNG CANCER**. We have selected several disease terms related to **lung**. 
After dragging selected diseases to _Primary disease_, we will get a group of genes associated to these diseases. Optionally, we can add or remove genes. In this case, we would like to add **PPP2R1B**. Also, it is possible to select variants when setting pathogenicity thresholds: [PolyPhen](http://genetics.bwh.harvard.edu/pph/index.html),  [SIFT](http://sift.jcvi.org/).
 
![team_panel3](images/team_panel3.png)

![team_blank](images/team_blank.png)

We can evaluate a  group of genes or regions from a [BED file] (http://genome.ucsc.edu/FAQ/FAQformat.html#format1)  where we have to specify:
 - **chrom**. Name of chromosome (e.g. 1,2,3,...X,Y)
 - **chromStart**. The starting position of the feature in the chromosome. The first base in a chromosome is numbered 0.
 - **chromEnd**. The ending position of the feature in the chromosome. 

![team_blank](images/team_blank.png)
####B.2. How to add mutations?
After clicking _Add mutation_ button, it appears [GenomeMaps] (http://genomemaps.org/). From this genome browser we can put the genomic position of the mutation to verify it. Other option is  searching the gene of interest to find the mutation.  We have to put a name of disease for this mutation and _Add mutation_. 

Added mutations will be evaluated in VCF files. 

![team_panel4](images/team_panel4.png)



![team_blank](images/team_blank.png)

### C. How does TEAM work?:
When a VCF file is uploaded in the systems, TEAM searches first for known diagnostic mutation(s). If a hit is found, a diagnostic variant is reported in _Diagnostic_. In _Secondary findings_, TEAM reports all the variants of uncertain effect, with a possible deleterious or pathologic effects found in the genes of the panel.

The program uses the conventional [PolyPhen](http://genetics.bwh.harvard.edu/pph/index.html), [SIFT](http://sift.jcvi.org/), and conservation indexes to set pathogenicity thresholds, which can be modified by the user if needed. 


![team_blank](images/team_blank.png)

### D. TEAM Outputs:
For selected diseases, the tool shows detailed information for each variant: chromosomal location, [SNP id](http://www.ncbi.nlm.nih.gov/SNP/), reference and alternate allele,   [consequence type] (http://www.ensembl.org/info/genome/variation/predicted_data.html), [OMIM description](http://www.omim.org/),  [HGVS cds,  HGVS protein](http://www.hgvs.org/mutnomen/recs.html), [SIFT](http://sift.jcvi.org/), [PolyPhen](http://genetics.bwh.harvard.edu/pph/index.html), [PhastCons](http://compgen.bscb.cornell.edu/phast/phastCons-HOWTO.html) (multi-species conservation for deciding on potential pathogenicity of novel variants)...   

![team_outputs](images/team_outputs.png)

![team_blank](images/team_blank.png)

Selecting a specific variant, you can visualize its **variant effects**: 

![team_variables](images/consequence.png)

![team_blank](images/team_blank.png)

Clicking  drop down buttons, it is possible **order this information for any of these variables** and adding  information for new variables:

![team_variables](images/team_variables.png)

![team_blank](images/team_blank.png)

####Generating report:

TEAM results can be sent to a HTML report by clicking _Generate report_ button.

After filling several fields we are obtaining the **final report**:


![team_report1](images/team_report1.png)

This is the HTML format for the report, including selected variants:


![team_report2](images/team_report2.png)




![team_blank](images/team_blank.png)



###E. Examples
We have prepared three  examples with eye diseases:  Retinitis, Usher syndrom ...

To try these examples, you should  download  the folder **Example data**. After unzipping it, you can select one of these VCF files  and start the analysis: 

1.  Upload a VCF file from _Search/VCF file_. For instance: **patient1_R.VCF**.
2.  Select **Panel Retinitis Pigmentosa** _from Search/Panel_. 
3.  Run the analysis.

TEAM will show:
* **Diagnostic**: known diagnostic mutations available for the genes in the panel, corresponding to the disease terms selected.
* **Secondary findings**: all mutations related to genes of panel.

**Diagnostic**:

![team_example1](images/team_example1.png)

**Secondary findings**:

![team_example2](images/team_example2.png)

![team_blank](images/team_blank.png)



### Citation

[_A web tool for the design and management of panels of genes for targeted enrichment and massive sequencing for clinical applications._  Alejandro Aleman; Francisco Garcia-Garcia; Ignacio Medina; Ignacio Medina; Joaquin Dopazo. Nucl. Acids Res. (1 July 2014) 42 (W1): W83-W87.
doi: 10.1093/nar/gku472](http://nar.oxfordjournals.org/cgi/pmidlookup?view=long&pmid=24861626)

### Contact
To report an error or suggestion, please contact us at: babelomics@cipf.es