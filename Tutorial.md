TEAM (Targeted Enrichment Analysis and Management) is an open web-based tool for the design and management of panels of genes for targeted enrichment and massive sequencing for diagnostic applications

This section explains how to use  main tasks for **TEAM**:

[TEAM](http://team.babelomics.org/beta/)

 - On the right top of home page, there are two buttons _Login_ and _Sign up_, and a help option that contains: _documentation_ and _tutorial_.

![team_login](images/new/team_login.png)

 - After logging in, other options can be visualized on the top of main page.

![team_home](images/new/team_home.png)

 - To create a new account in TEAM, you only have to click **sign in**. It will appear a new window where you can select **new account** and fill in some fields.
It is free. Once your account is created you can log in into a private session. All the jobs you run and all the panels you create will be saved there and will appear in the next session.
 - We'll see the different functionalities of the tool.

### **A. Loading Samples**
From _My Data_ or from _My Samples_ you can:
- Create a Project
- Create a Study
- Upload Files:
The input is a **VCF file**: **individual VCF** file for only one sample or **multisample VCF** file for several samples (families or group of cases /controls). 

![team_upload](images/new/team_upload.png)

You must click in _Upload_ button and a new window will open. You can choose a VCF file and wait to finish the validation. If there is no _errors_ in your file,then you can click in _Upload_ and the VCF will load and begin automatic indexing. If there are one or more _errors_ can not load the file, you must correct the errors shown in _errors_ tab. If there is more than hundred errors, validation is stopped automatically. There is also a _stop_ button and a _revalidate_ button.

![team_indexing](images/new/team_indexing.png)

When the file is in READY status, you can **Add** a _suspected diagnosis_. This is mandatory and you can't use a sample for a job without a suspected diagnosis.

![team_suspected](images/new/team_suspected.png)


### **B. Creating Panels**
After upload VCF file, you can create a **New Panel** from _Panels_ or from _Run Diagnosis_ (step2).

![team_newpanel](images/new/team_newpanel.png)

You can add _diseases_, _genes_ and _mutations_ in the panel. A panel with _genes_ can diagnose variants categorized in  _Secondary Findings_ and a panel with _mutations_ can diagnose _Diagnostic variants_. You can include genes and mutations in the same panel for obtain both categories of variants.

+ Add Diseases: You can select one or more diseases using the table on the left, searching by name or by database and click in _Add_ button. When a disease is added, genes and mutations associated to selected disease are added too to the panel.

![team_newpanel_diseases](images/new/team_newpanel_diseases.png)

+ Select Genes: you can see the associated genes with the selected disease in the previous step. Also, you can add more genes using the options in left.

![team_newpanel_genes](images/new/team_newpanel_genes.png)

+ Select Mutations: you can see the associated mutations with the selected disease in the first step. Also, you can add more mutations using the options in left.

![team_newpanel_mutations](images/new/team_newpanel_mutations.png)

+ Save the Panel.

![team_newpanel_save](images/new/team_newpanel_save.png)

Now, you can see the panel in _Panels_ window: in this option you can _edit_ the panel, _archive_ the panel, view the panel content in _Panel Preview_ or create an other _New Panel_.

![team_panels](images/new/team_panels.png)

### **C. Run Diagnosis**
After the VCF file previously uploaded is in READY status and has a suspicious diagnosis, and after create a Panel, is the moment to Run a Diagnosis following the next steps:
+  Choose one or more Samples in _Ready_ status and with a suspicious diagnosis added.

![team_run_samples](images/new/team_run_samples.png)

+ Choose a Panel.

![team_run_panel](images/new/team_run_panel.png)

+ Job information and Run.

![team_run_run](images/new/team_run_run.png)


### **D. View result**
From _Diagnostic_ you can view the list of the launched jobs.

![team_diagnostics](images/new/team_diagnostics.png)

TEAM searches first for known diagnostic mutation(s). If a hit is found, a diagnostic variant is reported in _Diagnostic_. In _Secondary findings_, TEAM reports all the variants of uncertain effect, with a possible deleterious or pathologic effects found in the genes of the panel.

There are diferents tabs with diferent information about the selected job: (You can select the Job clicking it)
+ Overview: You can view interesting graphs and download diagnostic and secondary findings files in CSV format.

![team_result_overview](images/new/team_result_overview.png)

![team_result_overview](images/new/team_result_overview2.png)


+ Diagnostic: In this tab you can find the _Diagnostic Variants_. These are the variants in our sample that are within the regions and appear in the list of mutations of our panel.

![team_result_diagnostic](images/new/team_result_diagnostic.png)


+ Secondary Findings: In this tab you can find the _Secondary Variants_. These are the variants that are within the regions of our panel, but not in the list of mutations.

![team_result_secondary](images/new/team_result_secondary.png)

![team_result_secondary](images/new/team_result_secondary2.png)


The tool has two types of filters for priorization of secondary variants: _Static filters_ and _Custom filters_

_Static filters_ are predefined. They include differents params (sift, polyphen,phastcons,pylop and cadd) for categorize Secondary findings variants in four levels: Most likely pathogenic, Potentially pathogenic, Unkown significance and Likely benign.
 
![team_static_filters](images/new/team_static_filters.png)

_Custom filters_. There are several filters to define the best strategy of variant selection. It is possible to choose one or several filtering options at the same time and use _Search_ button to filter variants. For more information about filters view [Filters] (wiki/Filters).

![team_custom_filters](images/new/team_custom_filters.png)

Also, you can choose a filter used previously, selecting it in the _Filters History_. 

![team_filters_history](images/new/team_filters_history.png)


+ Report: In this tab you can choose the information that you want to show in your _Team report_ using the left menu. TEAM report can be sent to a HTML report by clicking **Export to PDF/print** button with selected information. 
Before that, you must include the _Patient data_ information and _Editable conslusions_ and click in **Save Report** for consult the saved data again. 
The following data are mandatory:

   - Patient ID
   - Instrument
   - Analyzed by
   - Sample Origin: Only if it is known.
   - Patient Diagnosis: selecting this disease from a list of phenotypes that will be loading as you type.

![team_result_report](images/new/team_result_report.png)


### **Contact**
To report an error or suggestion, please contact us at: babelomics@cipf.es