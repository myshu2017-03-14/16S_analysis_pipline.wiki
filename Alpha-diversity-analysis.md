## Alpha rarefaction analysis (QIIME)

`3-alpha_analysis/alpha_div.sh otu_table.biom mapping_file.txt rep_set.tre alpha_plots_921_10 921`

The parameters : 
biom format otu table
map file
tree file (optional)
output_dir
max rare

The alpha rarefaction plots just below:



## compare alpha diversity analysis (QIIME and R)
Note that you should run alpha rarefaction analysis first. The input dir `alpha_div_collated/` is from  alpha rarefaction analysis results.

`3-alpha_analysis/R_alpha_div/R_alpha_div.sh alpha_div_collated/ mapping_file.txt Type Alpha_out mapping_file_for_R.txt`

`Type` is one of the header of map file.
