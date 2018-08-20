#  Usearch analysis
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

# OTU specaccum cur analysis

```
2-otu_analysis/R-specaccum_cur.sh otu_table.biom R-specaccum_plot.pdf
``` 
The plots just like below:

![specaccum_cur](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/specaccum_cur.jpg)



