## Pick_closed_reference_otus using gg_13_5 database (QIIME)
First, you need to download gg 13.5 database. 
```
wget ftp://greengenes.microbio.me/greengenes_release/gg_13_5/gg_13_5_otus.tar.gz
tar xvzf gg_13_5_otus.tar.gz  # unzip file in your db
```
Then we will run otu clustering using qiime
```
# Open qiime1
source activate qiime1
# generate para file
echo "pick_otus:enable_rev_strand_match True"  >> $PWD/otu_picking_params_97.txt
echo "pick_otus:similarity 0.97" >> $PWD/otu_picking_params_97.txt
# OTU clustering
pick_closed_reference_otus.py -i $PWD/seqs.fna -o $PWD/ucrC97/ -p $PWD/otu_picking_params_97.txt -r $PWD/gg_13_5_otus/rep_set/97_otus.fasta -t $PWD/gg_13_5_otus/taxonomy/97_otu_taxonomy.txt
# This command picks OTUs and builds a biom-formatted OTU table, with OTUs assigned at 97% identity. The primary file of interest will be ucrC97/uclust_ref_picked_otus/otu_table.biom, which will be the OTU table that you pass to PICRUSt.

# Removing samples with 0 read counts
# Samples with 0 reads mapped to OTUs will be discarded at an earlier step in most OTU picking pipeline. However, if these samples are not removed then this will cause issues for PICRUSt. You can remove samples with 0 total read counts with this QIIME command:
filter_samples_from_otu_table.py -i closed_otu_table.biom -o closed_otu_table_filt.biom -n 1
```

## Predict metagenome
Standardize the OTU table according to the copied number, and -c specifies the database
```
normalize_by_copy_number.py -i result/gg135_table.biom -o normalized_otus.biom # 用usearch的biom结果会报错
#normalize_by_copy_number.py -i result/gg135_otu_table.biom -o result/normalized_otus.biom -c picrust/picrust/data/16S_13_5_precalculated.tab.gz
```
predict metagenome
```
predict_metagenomes.py -i normalized_otus.biom -o metagenome_predictions.biom -c /usr/local/lib/python2.7/dist-packages/picrust/data/ko_13_5_precalculated.tab.gz
```
Convert to txt format
```
biom convert -i result/metagenome_predictions.biom -o result/metagenome_predictions.txt --table-type="OTU table" --to-tsv
# rm header
sed -i '/# Const/d;s/#OTU //g' result/metagenome_predictions.txt
```

You can read the results using `less` and calculate the total features using `wc -l`.

Aggregate by functional level
```
# -c point out type, including KEGG_Pathways, COG_Category, RFAM
# -l is the level 
categorize_by_function.py -i result/metagenome_predictions.biom -c KEGG_Pathways -l 3 -o result/metagenome_predictions.L3.biom
```
Convert to txt format
```
biom convert -i result/metagenome_predictions.L3.biom -o result/metagenome_predictions.L3.txt --table-type="OTU table" --to-tsv
# rm header
sed -i '/# Const/d;s/#OTU //g' result/metagenome_predictions.L3.txt
```

You can plot heatmap or other plots using those txt file, like OTU table.

## metagenome contributions analysis (for select KO or modules)
```
metagenome_contributions.py -i result/normalized_otus.biom -l K00001,K00002,K00004 -o result/ko_metagenome_contributions.tab
```
You can plot a barplots using microbiome_helper tools. The command just like below:
```
/usr/local/prg/microbiome_helper/plot_metagenome_contributions.R --input metagenome_contributions.txt --output K01727_contrib.pdf --function_id K01727 --rank Genus 
```
The plots:

![example_ko_L3_contrib_Class_K01897](https://github.com/myshu2017-03-14/16S_analysis_pipline/blob/master/images/example_ko_L3_contrib_Class_K01897.png)

## convert format to STAMP
```
biom convert -i metagenome_predictions.L2.biom -o metagenome_predictions.L2_json.biom --to-json
```


