## Objective 
Get familiar with an online open-source database. [COSMIC](https://cancer.sanger.ac.uk/census) is an annotation database that focuses on somatic mutation and its effects on cancer in human. 

### Time
| Item | Duration | Date
| ------------- | ------------- | ------------- |
| Estimated time  | 1 hour  | March 02
| Acutal time  | 1.5 hours  | March 07
***

## Context 

**What sort of data is it? What sort of information does it offer us?**

It contains human genomic data. It shows the mutation rate of each gene at different parts of the body in cancer cells based on the data collected. The user can choose which tissue, sub-tissue, histology, and sub-histology the genes were found mutated. The mutated sequences in amino acid form can be accessed on this platform. Type of mutation and single site mutation rate information can also be found on the page. Data sources contains the COSMIC database, data from the Cell Lines Project, and 4 more projects (Bamford, S. et al, 2004).

**Is this annotation set updated regularly or is it a static source?**

The annotation is manually curated and maintained. There are updates multiple times a year according to their [release notes](https://cancer.sanger.ac.uk/cosmic/release_notes/). The latest update was on November 22, 2022. 

**Where can I find this data? (link to the download web address or ftp site or publication where it can be found)**

Search can be performed on their website: [example](https://cancer.sanger.ac.uk/cosmic/browse/tissue?wgs=off&sn=biliary_tract&ss=bile_duct&hn=carcinoma&sh=&in=t&src=tissue&all_data=n). 
The data is not completely free. Sample of COSMIC data can be found in the [download file page](https://cancer.sanger.ac.uk/cosmic/download) or [about page](https://cancer.sanger.ac.uk/cosmic/about), otherwise, commercial users need to access the data via the portal [Qiagen](https://apps.ingenuity.com/ingsso/login?service=https%3A%2F%2Fmy.qiagendigitalinsights.com%2Fbbp%2Flogin%2Fcas). 

**How is the data formatted and released? Does it exist in some sort of standard file format?**

Data can be donwloaded in CSV or TSV file on the Cancer Browser page after custom search, but login is required. From their sample_grch38_comsic download page, the data will consists of .fasta, .tsv, .csv, .vcf files in the zip file. 

**What identifiers are associated with these annotations?**

COSMIC uses HGNC Gene Symbol, Ensembl ID, and Genomic region, GRCh38 to identify the gene. In the search function, users can also query by cancer type, body part, and name of mutation. 

## Conclusion 

Data from COSMIC is useful to identify candidate genes that are hallmarks of cancer initiation in different body parts. It can act as a quick filter when the researcher has a particular cancer type they wish to study with single-cell RNA data from patients. 

## Reference

Bamford, S. et al. (2004) “The cosmic (catalogue of somatic mutations in cancer) database and website,” British Journal of Cancer, 91(2), pp. 355–358. Available at: https://doi.org/10.1038/sj.bjc.6601894. 

Cosmic (2022) COSMIC - catalogue of somatic mutations in cancer, COSMIC | Catalogue of Somatic Mutations in Cancer. Available at: https://cancer.sanger.ac.uk/cosmic (Accessed: March 7, 2023). 

Tate, J.G. et al. (2018) “Cosmic: The catalogue of somatic mutations in cancer,” Nucleic Acids Research, 47(D1). Available at: https://doi.org/10.1093/nar/gky1015. 
