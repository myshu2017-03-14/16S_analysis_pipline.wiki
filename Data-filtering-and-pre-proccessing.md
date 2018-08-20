## count seqs for each samples (optional)
```
count_seqs.py -i "*.fastq" -o seq_counts.txt
```

The seq_counts.txt just as below:

![seq_couns_results](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/seq_counts_results.png)

## Prepare map file and generate combined_seqs.fna
The mapping file format is a Manually edited tab file. You can edit it using excel or other text editor. 
More about this file's format you can read from this [link](http://qiime.org/documentation/file_formats.html#metadata-mapping-files). 

My example `mapping_file.txt` just as below:(The  `InputFileName` must be the same as each samples seq file name. )
![map_file_example](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/map_file_example.png)

And notice that the map file is needed a "#" in the most left item of the header for qiime analysis, and is not needed for  R plots .

Then we need to generate a `combined_fasta.fna` for all the samples.

```
add_qiime_labels.py -i All_samples_fasta_dir -m mapping_file.txt -c InputFileName -n 1 -o combined_fasta
```

Finally, we will get a `combined_fasta/combined_seqs.fna` for the Data filtering.

## Read length barplots (Optional)

The command just as below:
```
perl 1-filter/stat_all_seq_length.pl -in combined_seqs.fna -out combined_seqs.length
Rscript 1-filter/plot_bar_of_reads_length.R -i combined_seqs.length -n 1000 -m 2000 -s 100 -o combined_seqs.read_length_barplots.pdf
```
The barplot of reads length just as below:
![read_length_barplots](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/read_length_barplots.png)

## Data filtering for Full length 16S rRNA from Pacbio sequencing (Optional)
(Note: the filter criterion may be different for different data)
We use mothur to filter our data. The command just as below:

```
mothur 1-filter/filter.sh > mothur.log
```