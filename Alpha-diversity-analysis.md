## Alpha rarefaction analysis (QIIME)

```
3-alpha_analysis/alpha_div.sh otu_table.biom mapping_file.txt rep_set.tre alpha_plots_921_10 921
```

The parameters : 
1. biom format otu table
1. map file
1. tree file (optional)
1. output_dir
1. max rare

The alpha rarefaction plots just below:

![chao1_rare](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/chao1SampleID.png)

Or you can plot using R.

## compare alpha diversity analysis (QIIME and R)
> Note that you should run alpha rarefaction analysis first. The input dir `alpha_div_collated/` is from  alpha rarefaction analysis results.

```
3-alpha_analysis/R_alpha_div/R_alpha_div.sh alpha_div_collated/ mapping_file.txt Type Alpha_out mapping_file_for_R.txt
```

`Type` is one of the header of map file, which is the class group that you want to compare. The plots in the `Alpha_out/` just as below:

![box](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/Cluster_simpson_ggplot_box.png)
![violin](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/Cluster_simpson_ggplot_violin.png)

The P-values are labeled on the graph.


