In practice, we don't want to have to retype every command in the terminal in order to run through our workflow, so we make scripts that contain each of these steps and can be run using bash (a command language for UNIX computers including Linux and Mac OS). These scripts allow for a lot of flexibility for our analyses, and can be used to run the same workflow on many samples. We define key variables for our analyses (or use the local filesystem) in order to supply necessary inputs to each command. A simple bash script to perform alignment to the reference would look like: 

```bash
baseName="my-basename"
r1="${baseName}_R1_001.fastq.gz"
r2="${baseName}_R2_001.fastq.gz"
# perform alignment
minimap2 -ax sr NC_045512_Hu-1.fasta $r1 $r2 | samtools view -bS - > "${baseName}.bam"
```
where the ```#``` symbol denotes a comment that is not processed by the machine. 

We can extend this further to contain all of the core functions described in the previous wiki page,  

```bash
baseName="my-basename"
r1="${baseName}_R1_001.fastq.gz"
r2="${baseName}_R2_001.fastq.gz"
# perform alignment
minimap2 -ax sr NC_045512_Hu-1.fasta $r1 $r2 | samtools view -bS - > "${baseName}.bam"

# sort the aligned reads

samtools sort -o "${baseName}.sorted.bam" "${baseName}.bam"
# perform trimming
ivar trim -x 4 -e -m 80 -i "${baseName}.sorted.bam" -b SARS-CoV-2_v4.primer.bed -p "${baseName}.trimmed"

#sort again prior to input into Freyja

samtools sort -o "${baseName}.trimmed.sorted.bam" "${baseName}.trimmed.bam"

freyja variants "${baseName}.trimmed.sorted.bam" --variants "${baseName}.tsv" --depths "${baseName}.depth" --ref NC_045512_Hu-1.fasta

freyja demix "${baseName}.tsv" "${baseName}.depth" --output "${baseName}.demixed"
```

However, this is all still just for analyzing a single sample. If we have fastq files for many samples in the same folder, we can use a "for loop" to iteratively process each of the samples. We can use "wildcard" symbols to extract the base name from each file. Here, we'll use the "*" wildcard to specify all files that contain a particular extension, and the "%" wildcard to remove the extension from the filename, resulting in the base name. In bash language, we can write this as

```bash
dir='fastq-folder'
for fn in ${dir}/*R1_001.fastq.gz;
    do
       # extract basename from filename. Note: this will depend on the structure of the file name
       baseName=${fn%_R1_001.fastq.gz}
       r1="${baseName}_R1_001.fastq.gz"
       r2="${baseName}_R2_001.fastq.gz"
       # perform alignment
       minimap2 -ax sr NC_045512_Hu-1.fasta $r1 $r2 | samtools view -bS - > "${baseName}.bam"

       # sort the aligned reads

       samtools sort -o "${baseName}.sorted.bam" "${baseName}.bam"
       # perform trimming
       ivar trim -x 4 -e -m 80 -i "${baseName}.sorted.bam" -b SARS-CoV-2_v4.primer.bed -p "${baseName}.trimmed"

       #sort again prior to input into Freyja

       samtools sort -o "${baseName}.trimmed.sorted.bam" "${baseName}.trimmed.bam"

       freyja variants "${baseName}.trimmed.sorted.bam" --variants "${baseName}.tsv" --depths "${baseName}.depth" --ref NC_045512_Hu-1.fasta

       freyja demix "${baseName}.tsv" "${baseName}.depth" --output "${baseName}.demixed"
    done
```

Finally, we may want to further modify things so that we don't write all of the files into our current working directory. Instead, we can make a handful of different directories to store the intermediate files as we work

```bash
dir='fastq-folder'
# make the folders/directories we need
mkdir bams trimmed vars depths outputs
for fn in ${dir}/*R1_001.fastq.gz;
    do
       # extract basename from filename. Note: this will depend on the structure of the file name
       baseName=${fn%_R1_001.fastq.gz}
       r1="${baseName}_R1_001.fastq.gz"
       r2="${baseName}_R2_001.fastq.gz"
       # perform alignment
       minimap2 -ax sr NC_045512_Hu-1.fasta $r1 $r2 | samtools view -bS - > "bams/${baseName}.bam"

       # sort the aligned reads

       samtools sort -o "bams/${baseName}.sorted.bam" "bams/${baseName}.bam"
       # perform trimming
       ivar trim -x 4 -e -m 80 -i "bams/${baseName}.sorted.bam" -b SARS-CoV-2_v4.primer.bed -p "trimmed/${baseName}.trimmed"

       #sort again prior to input into Freyja

       samtools sort -o "trimmed/${baseName}.trimmed.sorted.bam" "trimmed/${baseName}.trimmed.bam"

       freyja variants "trimmed/${baseName}.trimmed.sorted.bam" --variants "vars/${baseName}.tsv" --depths "depths/${baseName}.depth" --ref NC_045512_Hu-1.fasta

       freyja demix "vars/${baseName}.tsv" "depths/${baseName}.depth" --output "outputs/${baseName}.demixed"
    done
```