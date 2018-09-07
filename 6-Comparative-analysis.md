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
STAMP is a windows software. More you can see this [link](http://mp.weixin.qq.com/s?__biz=MzUzMjA4Njc1MA==&mid=2247485688&idx=1&sn=24aa46685dfd88c022bde2116295170d&chksm=fab9e249cdce6b5f87d5c3315df4cc9354ec60c02adb7079908d7a53af7d7874b4c11dac0662&mpshare=1&scene=1&srcid=0529EcBdKfIT0zCM4y5cOwvl#rd).

The output plots of STAMP just as below:
![PCA](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/STAMP_PCA.png)
![heatmap](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/STAMP_heatmap.png)
![bar](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/STAMP_bar.png)
![box](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/STAMP_box.png)

## R stats analysis
We use R `stats` packages.

`Wilcox.test` function was used to calculate the difference between the two groups, and p value was corrected by `p.adjust(p,method = "FDR ",n = length(p))`.

`kruskal.test` function was used to calculate the difference among greater than the two groups, and p value was corrected by `p.adjust(p,method = "FDR ",n = length(p))`.

## Spearman correlation coefficient analysis of dominant taxa
After we found differences of groups. We can use Top30 taxa at genus level (or a certain level) to generate spearman correlation heatmap plot using R `corrplot` package.So that we can find important patterns and relations between dominant taxa.
The heatmap just as below:
![spearman_heatmap](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/spearman_heatmap.png)
