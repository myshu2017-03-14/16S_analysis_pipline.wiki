## Usearch analysis
First, get the OTUs seqs and re-map raw data to OTUs.
```
nohup 2-otu_analysis/usearch.sh usearch_out_0.97_output 0.97 combined_fasta/combined_seqs.fna &
```
The input parameters are `output file path`, `otu cluster cut-off` and `the input fasta file`.

Then generate the biom table and tree
```
nohup 2-otu_analysis/usearch2.sh usearch_out_0.97_output
```

The results includes below files:
1. derep.fasta
1. otu_map.uc
1. otu_reps.fa
1. otu_reps.init.fasta
1. otus.fa
1. otu_table.biom
1. otu_table.txt
1. rep_set.tre
1. seq_otus.txt
1. sorted.fasta

`otu_table.biom` and `rep_set.tre` can be used for downstream analysis.

## OTU specaccum cur analysis

```
2-otu_analysis/R-specaccum_cur.sh otu_table.biom R-specaccum_plot.pdf
``` 
The plots just like below:

![specaccum_cur](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/specaccum_cur.jpg)


## Split otu_table.biom by levels

> Note :level : 1(Kingdom), 2(Phylum), 3(Class), 4(Order), 5(Family), 6(Genus), 7(Species) 
 
As we can see, the raw otu table can convert from biom format using the command:
```
biom convert -i otu_table.biom -o otu_table_with_taxonomy.txt --to-tsv --header-key taxonomy
```
But the otu_table_with_taxonomy.txt file just as like below:
![otu_table_with_taxonomy](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/otu_table_with_taxonomy.png)

Some taxonomy are repetitive and some are missing. So we need to deal with it.

First, we can split the otu_table.biom by levels of each sample. And get absolute reads number of each taxa.
```
nohup 2-otu_analysis/split_otu_table/get_otu_table.sh SampleID split_otu_table otu_table.biom mapping_file.txt &
```
Input parameters are 'SampleID' (in the mapping file), output file path, OTU table (biom format) and map file.
And finally, we can get `biom format otu table` and `map file`(only include one sample) and a directory of `*___final_out` of each sample.

Then we can cat all the samples and format a new otu_table of each levels.
```
2-otu_analysis/split_otu_table/cat_taxa_abundance_set_order.sh "split_otu_table/*_final_out/" . select_order
```
Input parameters are output file path of `*___final_out` of each sample, output file path of new otu table and the set order of samples (just a txt file, one sample one line).

The new otu table, such as level6 (genus) results just like below:
![otu_table_level6](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/otu_table_level6.png)

## normalize OTU table

First, we can use the BIOM toolkit to retrieve OTU table statistics:
```
biom summarize-table -i otu_table.biom -o summary.txt
```
Then we can choose the min depth of reads in the summary.txt to normalize the otu table.
```
2-otu_analysis/even_sample.sh otus_even_1992 1992 otu_table.biom
```
`otus_even_1992` is the output path of new biom file.

There are many other ways to normalize otu table, such as DESeq2. If you want to know more, you can use `normalize_table.py -h` (qiime command)


