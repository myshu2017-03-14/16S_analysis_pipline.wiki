
## barplots of taxa
We can plots with qiime.
```
summarize_taxa_through_plots.py -i otu_table.biom -o taxa_all/ -m map_file.txt -f -s -p 3-alpha_analysis/taxa_plots/summarize_taxa_through_plots_para.txt
```
The output is a `*html` file, you can open in the browser. And more information can be obtained by hovering over the mouse on the plots.

Moreover, we can plots with R using group information in the map file. (using split otu table of each levels)
```
3-alpha_analysis/taxa_plots/taxa_bar_plot_for_myshu_cat_out_test.sh cat_taxa_abundance.16S mapping_file_for_R.txt 30 Type output
```
> Note:  the map file here is used for R, so the head must rm the "#". 

Input parameters are the prefix of each level taxa table (full name is such as `cat_taxa_abundance.16S.level6.txt` ), and map file for R, top taxa to show and the output file path.

Optionally, you can also use my shiny app to plots. the link is [Example2 taxa_bar_plot](https://github.com/myshu2017-03-14/R-plots)

## heatmap of taxa and samples
We can plot a heatmap for taxa and samples using a R script.
```
Rscript taxa_heatmap_plot_for_myshu_cat_out.r -h
Usage: taxa_heatmap_plot_for_myshu_cat_out.r [-[-input_table_file|i] <character>] 
[-[-input_map_file|m] <character>] [-[-class|c] <character>] [-[-top_n_taxa|t] [<integer>]] 
[-[-min1_star|s] [<double>]] [-[-min2_plus|p] [<double>]] 
[-[-output_file|o] <character>] [-[-legend_size|l] [<double>]] [-[-help|h]]
```
The output plot just as below: (Do not clustering for samples and add group information)
![taxa_heatmap](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/taxa_heatmap.png)

## Rank Abundance plots
We can easily finish this analysis using **qiime**. More parameters, you can visit this [link](http://qiime.org/scripts/plot_rank_abundance_graph.html).
```
plot_rank_abundance_graph.py -i otu_table.biom -s '*' -n -x -f png -v -o all_plot_rank_aboundance.png
```
The plots :

![all_plot_rank_aboundance](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/all_plot_rank_aboundance.png)
## Tree of samples