Although in general we can not use standard consensus calling pipelines for wastewater samples since they represent complex virus mixtures, highly focused/local sampling can identify individual (or clustered) infections and the associated genetically identical viruses. Here we'll discuss a simple protocol for identifying whether or not a simple pipeline approach can generate reliable consensus sequences, and do some basic phylogenetic analyses to study pathogen evolution and identify related sequences.

In order to determine whether or not standard consensus calling can be used, an estimate of lineage frequency can provide key insight into the potential lineage composition of the sample. For wastewater derived from a single cluster, we expect Freyja to estimate nearly 100% abundance of one lineage within the sample. If this is the case, we can do an additional check to look for evidence of mutation found in only a fraction of the samples. This can be done by doing a bit of processing in python

```python
 import matplotlib.pyplot as plt
 import pandas as pd

 df = pd.read_csv('test_20_80.tsv',sep='\t')
 # remove mutations at frequencies below threshold, likely due to sequencing error
 df = df[df['ALT_FREQ']>0.03]
 df['ALT_FREQ'].hist()
 plt.show() # or plt.savefig('myplotname.png') if you want to save it
 ```
to check if there are mutations at frequencies that don't cluster near 0 or 1. For example, a mixed sample (for which consensus call won't work particularly well might look like the following: 

 ![image](mix_example.png)


Where we see many mutations at intermediate frequencies. If this isn't the case, we can proceed with a consensus calling approach. We can do this using samtools and ivar:


```bash
samtools mpileup -aa -A -d 0 -Q test_file.bam | ivar consensus -t 0.5 -p test_file
```

which will generate an output fasta file called ```test_file.fasta```. 


Now we're going to add this fasta file to our background sequence data([example data](alpha_sequences.fasta)), and align all of these sequences to reference. To combine these files, we can run 

```
cat test_file.fasta background_sequences.fasta > full_dataset.fasta
```

And then we can use the multiple sequence aligner MAFFT to align sequences to reference

```
mafft --6merpair --keeplength --addfragments full_dataset.fasta NC_045512_Hu-1.fasta > aligned_sequences.fasta
```

Optional: By default this will include the reference sequence in your multiple sequence alignment. You can remove the sequence manually using a text editor, or using an awk (a simple and standard language for line by line processing) command like

``` 
awk '{ if ((NR>1)&&($0~/^>/)) { printf("\n%s", $0); } else if (NR==1) { printf("%s", $0); } else { printf("\t%s", $0); } }' aligned_sequences.fasta | grep -v "NC_045512.2" - | tr "\t" "\n" > aligned_no_ref.fasta
```
 
You can check that this has worked properly by using the ```diff``` command. Running ```diff aligned_sequences.fasta aligned_no_ref.fasta``` will print out the differences between the two files, which in this case will be the entry for the reference. 

Finally, once we have settled on an alignment, we can try to build a phylogenetic tree. We'll use the IQTREE package, which uses a maximum likelihood approach to infer the underlying evolutionary structure that best represents the samples. 

```
iqtree -s aligned_no_ref.fasta -m MFP
```

The ```-m MFP``` option requests that IQTREE use its model finder option to identify an optimal evolutionary model for the available data. To visualize the resulting tree (filename will end with "treefile"), we can use the [FigTree](https://github.com/rambaut/figtree/releases/tag/v1.4.4) package.  


