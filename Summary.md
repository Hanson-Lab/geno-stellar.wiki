The Summary tab provides the user with an overview of their submitted isolate according to phylogenetic mapping. On the left-hand side of the page are sliders that allow the user to select the number of neighboring CRACKLE-2 isolates they prefer to view that are above and below their submitted isolate on the phylogenetic tree. Providing the capability to make inferences about your isolates according to phylogenetically similar isolates. 

&nbsp;

<img src="images/Summary_tab_sliders.png" alt="Summary tab slidrs" width=896 height=500 align = "top">

The first table provides an overview of the submitted isolates with information on species, multi-locus sequence type, acquired and intrinsic resistant genes. 

&nbsp;

<img src="Summary_submitted_isolate.png" alt="Summary tab submitted isolate" width=896 height=500 align = "top">

Below is a phylogenetic tree consisting of 593 CRACKLE-2 isolates plus the submitted isolate identified in red with indications identifying specific clonal groups. The phylogenetic tree includes an interactive component that when hovered over provides the following isolate information:

&nbsp;

<img src="images/Summary_tab_phylogenetic_tree.png" alt="Summary tab phylogenetic tree" width=896 height=500 align = "top">

&nbsp;

|Phylogenetic tree components|Descriptions|
|---|---|
|**ARLG ID or sample name**	|Relevant ARLG IDs for the CRACKLE-2 isolates are shown here otherwise for the user submitted isolate the sample name given at the time of upload.|	
|**Sequence type**|Multi-locus sequence type according to previous described methods made available by the [Pasteur Institute - *K. pneumoniae* BIGSdb](https://bigsdb.pasteur.fr/klebsiella/)|
|**Resistance score** | Nominal resistance score values representing previously described categories [*See* Kleborate](https://github.com/katholt/Kleborate/wiki/Scores-and-counts)|
|**K-locus**| Capsule locus identified using [Kaptive](https://github.com/katholt/Kaptive). Additional information on nomenclature for the K-locus is further described by [Kleborate](https://github.com/katholt/Kleborate/wiki/Serotype-prediction)|
|**O-locus**|Lipopolysaccharide (LPS) antigen locus identified using [Kaptive](https://github.com/katholt/Kaptive). Additional information on nomenclature for the O-locus is further described by [Kleborate](https://github.com/katholt/Kleborate/wiki/Serotype-prediction)|
|**Wzi type**|The wzi allele that was used to identify hypervirulence associated capsule types or capsule switching. A detailed description of the wzi allele and its use can be found at [Kleborate](https://github.com/katholt/Kleborate/wiki/Serotype-prediction)|
|**Reference or submitted isolate**|Indication of whether the isolate was from CRACKLE-2 or submitted by the user.|

&nbsp;

To the right of the phylogenetic tree, a table of the resistance patterns for the selected neighboring isolates is available. The default of the application is to show the susceptibility predictions (SIR) determined according to 2022 CLSI breakpoint values, but we have programmed the ability to also show the minimum inhibitory concentrations with their qualifiers. This table contains SIR or MIC classifications for only four antibiotics, Piperacillin Tazobactam, Ceftriaxone, Ceftazidime, and Cefepime, however further exploration with additional antibiotics can be found at [Clinical Epidemiology](https://github.com/Hanson-Lab/geno-stellar/wiki/Clinical-Epidemiology).

&nbsp;

<img src="images/Summary_Antibiotic_resistance.png" alt="Summary tab Antibiotic Resistance" width=896 height=500 align = "top">

&nbsp;

Finally, a clinical summary of patient outcomes for the neighboring isolates is shown in the final table. Providing information on whether the isolate was isolated from an infection or colonization, the Pitt score (raw score and categorization), DOOR classification, and its Charlson comorbidity score (raw score and categorization). 

&nbsp;

<img src="images/Summary_Clinical_summary.png" alt="Summary tab Clinical summary" width=896 height=500 align = "top">

&nbsp;
	
|Clinical summaries|Descriptions|
|---|---|
|**Infection vs. Colonization**|A clinical isolate from an infection was any positive CDC-defined CRE isolated from the blood or a source known to be sterile. Other established methods of distinguishing infection from colonization was according to culture source, i.e., for respiratory cultures guidelines from the American Thoracic Society and the Infectious Diseases Society of America were referenced. Isolates identified as colonization are often found without the presentation of symptoms.|
|**Pitt score**|Pitt bacteremia score (0-14) is commonly used to represent severity of acute illness. The pitt score categorization value (<=4 or >4) separates scores representative of critical illness and mortality risk ( >=4 indicating increased critical illness and death). For more information on the use of pitt scores in CRACKLE, *see* [Henderson et al. 2020 Clin Infect Dis](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7156778/)|
|**DOOR classification**|Desirability of outcome ranking (DOOR) according to three main outcomes of interest: lack of clinical response, unsuccessful discharge and any adverse event. DOOR classifications included being alive without events, alive with 1 event, alive with 2 or 3 events, and dead.|
|**Charlson comorbidity score**|Charlson comorbidity scores range from 0-37 (<=3 or >3 categorizations) indicating the presence of comorbid conditions based on severity or levels. For more information on the use of Charlson comorbidity scores *see* [Charlson et al. 1987 J Chronic Dis.](https://pubmed.ncbi.nlm.nih.gov/3558716/)|


&nbsp;

