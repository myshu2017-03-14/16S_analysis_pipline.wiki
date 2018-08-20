#  Usearch analysis
First, get the OTUs seqs and re-map raw data to OTUs.
```
nohup 2-otu_analysis/usearch.sh usearch_out_0.97_output 0.97 combined_fasta/combined_seqs.fna &
```

Then generate the biom table and tree
```
nohup 2-otu_analysis/usearch2.sh usearch_out_0.97_output
```

The results includes below files:
+ derep.fasta
+ otu_map.uc
+ otu_reps.fa
+ otu_reps.init.fasta
+ otus.fa
+ otu_table.biom
+ otu_table.txt
+ rep_set.tre
+ seq_otus.txt
+ sorted.fasta

其中otu_table.biom和rep_set.tre可以用于下游分析

# OTU specaccum cur analysis

```
2-otu_analysis/R-specaccum_cur.sh otu_table.biom R-specaccum_plot.pdf
``` 
The plots just like below:

![specaccum_cur](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/specaccum_cur.jpg)