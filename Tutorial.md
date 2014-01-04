This section explains how to use  main tasks for **Team**:

### **User interface functionality**
On the top of home page, there are two information options about **Team**: _documentation_ and _tutorial_.  
After uploading data and selecting a gene panel, logging in, job names can be visualized on the right of main page and clicking each of them, it is possible to know its variant results.

![functionality](images/funcionality.png)

### **Team** inputs:
The **input** is a **VCF file**: individual VCF file for only one sample or multisample VCF file for several samples (families or group of cases /controls). [More information about Variant Calling Format.](http://www.1000genomes.org/wiki/Analysis/Variant%20Call%20Format/vcf-variant-call-format-version-41)
###


### How does BiERapp work?:
   - After uploading VCF file, BiERapp detects variants for all samples.
   - Initial results show the whole set of variants. This is a general first view of detected variants. Next step for  each user is defining his own strategy of filtering according to his interests.


### Filtering options:
There are several filters to define the best strategy of variant selection. It is possible to choose one or several filtering options at the same time: 



### **Team** outputs:
   - **Summary**.
     - _Global statistics_: frequencies about number of variants, indels, snps, biallelic, multiallelic, transitions, transversions, % PASS, Ti/Tv Ratio and average quality.
     - _Graphical representation_ for different [consequence type](http://www.ensembl.org/info/genome/variation/predicted_data.html). 

![summary](images/summary.png)
   - **Variants and effects**. Detected variants and its effects for all samples. 
     - _Variant information_. BiERApp shows detailed information for each variant: controls [MAF](http://en.wikipedia.org/wiki/Minor_allele_frequency), SNP id, [PolyPhen](http://genetics.bwh.harvard.edu/pph/index.html), [SIFT](http://sift.jcvi.org/), [consequence type](http://www.ensembl.org/info/genome/variation/predicted_data.html),....   
Clicking  drop down buttons, it is possible order this information for any of this variables and adding  information for new variables. 
![variant info](images/variant_info.png)
     - _Effect information_ for each variant:
![effect info](images/variant_effect.png)
   - **Genome viewer**. Selected variants can be visualized from our genome browser:

![genome viewer](images/genome_viewer.png)

### **Creating an account**
In addition to run occasional sessions you can have an account in BiERapp. It is free. Once your account is created you can log in into a private session. All the jobs you run will be saved there and will appear in the next session.

To create a new account, you only have to click **sign in**. It will appear a new window where you can select **new account** and fill in some fields:  

![registering](images/registering.png)
