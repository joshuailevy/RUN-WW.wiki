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

 ![image](images/mix_example.png)


Where we see many mutations at intermediate frequencies. If this isn't the case, we can proceed with a consensus calling approach. We can do this using samtools and ivar:


```bash
samtools mpileup -aa -A -d 0 -Q test_file.bam | ivar consensus -t 0.5 -p test_file
```

which will generate an output fasta file called ```test_file.fasta```. 