## Anosim analysis
```
16S_analysis_pipline/4-beta_analysis/R-anosim_add_2_group_compare.r -i otu_table.sum.txt -m mapping_file.txt -l n -c Type -n "Bray anosim" -o Type_anosim.pdf
```
Usage: ./R-anosim_add_2_group_compare.r [-[-input_table_file|i] <character>] [-[-input_map_file|m] <character>] [-[-if_2_group_compare|l] <character>] [-[-help|h]] [-[-class|c] <character>] [-[-plot_name|n] <character>] [-[-output_file|o] <character>]
Otu_table must be txt format, you can get the file by biom. The command :

`biom convert -i otu_table.biom -o otu_table_with_taxonomy.txt --to-tsv --header-key taxonomy`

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
You will see three folders in the current folder.
* test_beta_div/  # including beta diversity distance metrics
* test_PCoA_2D/   # 2D PCoA plots
* test_PCoA_3D/   # 3D PCoA plots

You can open a html file in last 2  folders as results. 
For 2D PCoA results:

![qiime_2d_pcoa](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/qiime_2d_pcoa.gif)

For 3D PCoA results:
![qiime_3d_pcoa](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/qiime_3d_pcoa.gif)
## PCA analysis

## NMDS analysis

## UPGMA analysis
UPGMA tree and barplots
