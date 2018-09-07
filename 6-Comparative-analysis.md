## Lefse analysis

First, we need to deal with the otu table's taxonomy, replace the Empty or missing with norank_[Upper level classification]
```
5-comparative_analysis/get_alltaxa_from_biom.sh otu_table.biom otu_table .
```
USAGE: ./get_alltaxa_from_biom.sh
1. otu_table.biom 
1. out_prefix
1. output_dir

Finally, the results：
* otu_table.summary.txt
* **otu_table_with_taxonomy.new.biom**
* otu_table_with_taxonomy.sum.tsv
* otu_table_with_taxonomy.tsv
* otu_table_with_taxonomy.txt

The new biom table is `otu_table_with_taxonomy.new.biom`.We use [koeken](https://github.com/twbattaglia/koeken) tool to help run Lefse.

```
5-comparative_analysis/Lefse_out/lefse_test.sh otu_table_with_taxonomy.new.biom map_file.lefse.txt Type 6 test
```
USAGE: ./lefse_test.sh 
1. otu_table_biom 
1. map_file_for_lefse 
1. Class(in map file) 
1. level(1-7) 
1. output_dir

In the `test/`. We will get the plots:
![Lefse1](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/Lefse1.png)
![Lefse2](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/Lefse2.png)
![Lefse3](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/Lefse3.png)



## STAMP analysis
## R stats analysis
## Spearman correlation coefficient analysis of dominant taxa
