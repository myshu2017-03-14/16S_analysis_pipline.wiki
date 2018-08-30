## Anosim analysis
```
16S_analysis_pipline/4-beta_analysis/R-anosim_add_2_group_compare.r -i otu_table.sum.txt -m mapping_file.txt -l n -c Type -n "Bray anosim" -o Type_anosim.pdf
```
Usage: ./R-anosim_add_2_group_compare.r [-[-input_table_file|i] <character>] [-[-input_map_file|m] <character>] [-[-if_2_group_compare|l] <character>] [-[-help|h]] [-[-class|c] <character>] [-[-plot_name|n] <character>] [-[-output_file|o] <character>]
The output plot just as below:

![anosim](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/anosim.png)

## MRPP analysis
```
16S_analysis_pipline/4-beta_analysis/MRPP.sh beta_div/ mapping_file.txt MRPP_out Class
```
The `class` is one of group in mapping file.
And the txt results of MRPP just as below:

![mrpp](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/mrpp.png)

## PCoA analysis (QIIME or R)
You can directly use QIIME to get PCoA plots.
```
16S_analysis_pipline/4-beta_analysis/beta_div.sh otu_table_even_1707.biom mapping_file.txt rep_set.tre test_out
```


## PCA analysis

## NMDS analysis

## UPGMA analysis
UPGMA tree and barplots
