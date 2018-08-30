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

For 2D PCoA results, you can see the specific point information as you move the mouse.
![qiime_2d_pcoa](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/qiime_2d_pcoa.gif)

For 3D PCoA results, you can rotate the 3D plot, and choose a different color, group information, as well as different graphical parameters. And you can also show different axes, not only pc1, pc2 and pc3.
![qiime_3d_pcoa](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/qiime_3d_pcoa.gif)

What's more, sometimes the PCoA results of qiime can not be used directly for article illustration. So we can replot using R. We need the beta diversity distance metrics as inputs.
```
Rscript 16S_analysis_pipline/4-beta_analysis/R-PCoA.r -i otu_table_even_1707_rm_5_with_taxonomy.sum.tsv -m mapping_file_for_R.txt -d beta_div/bray_curtis_otu_table_even_1707.txt -c Type -t y -o PCoA_$d\_$c.pdf
```
Usage: ./R-PCoA.r [-[-input_otu_file|i] <character>] [-[-input_map_file|m] <character>] [-[-input_dist_file|d] <character>] [-[-class|c] <character>] [-[-if_continue|t] <character>] [-[-output_file|o] <character>] [-[-help|h]]

**`-t`** indicates whether the variable is a continuous variable.
And the plot just as below:

![r_pcoa](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/R_pcoa.png)

> Note that, the R plot PCoa plots just the same as QIIME 2D plots.

## PCA analysis
We're using `R ade4` for PCA analysis. 
```
Rscript 16S_analysis_pipline/4-beta_analysis/R_PCA_plots.r -i otu_table.sum.txt -m mapping_file_for_R.txt -l all -c Type -o . -a 1 -b 2
```
Usage: ./R_PCA_plots.r [-[-input_file|i] <character>] [-[-level|l] <integer>] [-[-input_map_file|m] <character>] [-[-class|c] <character>] [-[-filter_percent|f] <double>] [-[-pc1|a] <integer>] [-[-pc2|b] <integer>] [-[-output_dir|o] <character>] [-[-help|h]]

You can also input the abundance table for different classification levels and use the **`-l`** parameters for fix output name.

**`-a -b`** is to choose the axes.

Example plot:
![R_pca](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/R_pca.png)

## NMDS analysis
```
Rscript 16S_analysis_pipline/4-beta_analysis/R-NMDS_plot.r -i cat_taxa_abundance.16S.level6.out -m mapping_file_for_R.txt -c Type -n "NMDS level6" -o level6_Type_NDMS_plots.pdf
```
Usage: R-NMDS_plot.r [-[-input_table_file|i] <character>] [-[-input_map_file|m] <character>] [-[-help|h]] [-[-class|c] <character>] [-[-plot_name|n] <character>] [-[-output_file|o] <character>]

Example plot:

![r_nmds](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/R_nmds.png)

## UPGMA analysis
```
16S_analysis_pipline/4-beta_analysis/upgma.sh beta_div/ test_upgma_out mapping_file_for_R.txt Class 30
```
The parameters:
1. beta_div/  # including beta diversity distance metrics
1. test_upgma_out # output dir
1. mapping_file_for_R.txt
1. Class    # group header in map file
1. 30       # Top n taxa in otu table

The plots parameters:

Usage: ./R-upgma.r [-[-input_tree_file|i] <character>] [-[-input_map_file|m] <character>] [-[-help|h]] [-[-class|c] <character>] [-[-top_n_taxa|t] <integer>] [-[-plot_name|n] <character>] [-[-output_file|o] <character>] [-[-legend_size|ls] [<integer>]] [-[-x_size|x] [<integer>]] [-[-x_dirct|d] [<integer>]] [-[-group_size|g] [<integer>]]

The plot:
![upgma](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/upgma.png)

## Unifrac heatmap
```
Rscript 16S_analysis_pipline/4-beta_analysis/R_heat_map_beta_div.r -i beta_div/bray_curtis_otu_table_even_1707.txt -b bray_curtis -m mapping_file_for_R.txt -c Class -o R_heatmap
```
Usage: R_heat_map_beta_div.r [-[-beta_file|i] <character>] [-[-beta_name|b] <character>] [-[-map_file|m] <character>] [-[-class|c] <character>] [-[-legend_x_posion|x] <integer>] [-[-help|h]] [-[-output_dir|o] <character>]

> Note that the output folder must already exist.

The plot:
![R_beta_heatmap](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/R_beta_heatmap.png)

