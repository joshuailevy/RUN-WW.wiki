After performing sequencing, we should have our data in fastq.gz (a compressed fastq file) format. This file type contains the raw sequencing reads that we will need to align to our reference genome, as well as information on the quality of each sequenced base. Note for paired end sequencing, we will often have two separate fastq.gz files for each run, corresponding to forward and reverse reads. 


For this work, we will use SARS-CoV-2 sequencing data, and thus need to acquire the standard reference genome (Hu-1). This can be obtained via NCBI [here](https://www.ncbi.nlm.nih.gov/nuccore/1798174254) (note the send to option in the top right, click that, then file, which should offer you a fasta file output via the drop-down menu). Let's rename this file **NC_045512_Hu-1.fasta**.


The following steps will require the use of the terminal(also known as the "command line") to run the bioinformatics commands. For a brief primer on how the terminal works, [sandbox.bio](https://sandbox.bio/) has an excellent tutorial on terminal basics. If you haven't yet done so, see the [setup page](https://github.com/joshuailevy/RUN-WW/wiki/Environment-Setup) for instructions. 

Once we are comfortable with the terminal, we can perform the alignment step using a variety of tools including minimap2 and bwa. Example files for use in this script are available in the [Code](https://github.com/joshuailevy/RUN-WW) part of this repository. This can be accomplished by running the command:

```minimap2 -ax sr NC_045512_Hu-1.fasta myfile_R1_001.fastq.gz myfile_R2_001.fastq.gz > myfile.sam ```

where r1 and r2 are the names of the forward and reverse read fastq files (something like myfile_R1_001.fastq.gz and myfile_R2_001.fastq.gz), respectively. The -a option specifies that we are making an alignment, the x specifies the format, which here is "sr" (short read sequencing). However this output format is not particularly space-efficient, so in practice we will convert to a binary format called BAM using the ```samtools view``` function. Rather than breaking this down into two separate steps, we can do this all in one step like this 

```minimap2 -ax sr NC_045512_Hu-1.fasta myfile_R1_001.fastq.gz myfile_R2_001.fastq.gz | samtools view -bS - > myfile.bam ```

where the "|" symbol (called a "pipe") sends the output from the aligner to samtools view for compression into binary format, without requiring that we first save the file in the bulky SAM format. At this point we can take a look at the reads visually using IGV, which will require an additional indexing step. This can be accomplished using samtools as well, using ```samtools index myfile.bam```. 

These reads have been aligned, but they contain raw read information that we need to remove before performing analyses (sequencing primers and low quality bases, for example). To do this, we'll need to trim our reads. We'll do this using iVar, an amplicon sequencing package. Note that for metagenomic sequencing, a slightly different trimming procedure will be used. To perform trimming in iVar we first need to perform a sorting step:

```samtools sort -o myfile.sorted.bam myfile.bam```

where ```-o``` specifies the name of the output file. Using the bed file that contains coordinates of the primers used to perform sequencing (this is specific to the sequencing protocl that was used), we can then perform trimming in iVar:

```ivar trim -x 4 -e -m 80 -i myfile.sorted.bam -b mybedfile.bed -p myfile.trimmed```

As you'll note, there are a few options that have been specified here. ```-x``` specifies additional trimming for bases near the primer site, ```-e``` includes reads without primers (this is needed for Nextera sequencing, but is not necessary for standard amplicon sequencing approaches), and ```-m``` specifies the minimum read length required for reads to not be trimmed (this guards against possible sequencing artifacts, like [primer-dimers](https://en.wikipedia.org/wiki/Primer_dimer). The ```-i``` option denotes your input file, ```-b``` is the BED file containing primer coordinates, and ```-p``` is the prefix to use for your output files. For more information, these options and others can be checked by typing ```ivar trim -h```. We'll need to perform one additional sorting now, 

```samtools sort -o myfile.trimmed.sorted.bam myfile.trimmed.bam```

Using this file, we can begin performing wastewater-specific analyses with [Freyja](https://github.com/andersen-lab/Freyja). The core functionality of freyja is broken down into two steps, the first of which is a single nucleotide variant (SNV) frequency calculation step, 

```freyja variants myfile.trimmed.sorted.bam --variants myfile.tsv --depths myfile.depth --ref NC_045512_Hu-1.fasta```

which produces an estimate of the SNV frequencies for each mutation in ```myfile.tsv``` and the total sequencing depth at each site in the genome in ```myfile.depth```. These files are used as inputs to the second core component, the demixing step, where we estimate the fraction of the sample comprised of each individual lineage (here we've assumed that there exists a folder called outputs where we want to save the demixed output files):

```freyja demix myfile.tsv myfile.depth --output outputs/myfile.demixed```

The demixed output will look something like [this](https://github.com/andersen-lab/Freyja/blob/main/freyja/data/outputs/mixture.output). Freyja also includes functionality to combine these individual demixed output files. Assuming all of the outputs are in a single folder (let's call it outputs), this command looks like:

```freyja aggregate outputs/ --output aggregated_outputs.tsv```

Now we're ready to practice move onto the [Bash scripting](https://github.com/joshuailevy/RUN-WW/wiki/Bash-scripting) section. 











