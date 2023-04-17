Once we have analyzed a group of samples, we'll want to plot out the data to look for possible trends over time. However, in order to do this, we need to make sure we have proper metadata corresponding to each of the samples. Basic metadata will have two columns containing the sample name (this should match the name of the sample in the Freyja demix output file) and corresponding date of sampling, but additional information including Ct or viral load data can also be useful (see [here](https://github.com/andersen-lab/Freyja/blob/main/freyja/data/sweep_metadata.csv) for an example).

Freyja enables plotting directly from an aggregated output tsv, using the ```freyja plot``` command. For a quick look at the data, this function can be used without metadata like

```freyja plot aggregated-outputs.tsv --output my-plot.pdf```

which will produce a pdf file containing your plot. You can specify different file extensions (like png or jpg) and it will generate that file type for you. By default, Freyja will provide a plot that summarizes the results at the variant level (Delta, Omicron, etc.), rather than at the lineage level (B.1.617.2, BA.1.3, etc.). To consider lineages, you can modify the above command to include the ```--lineages``` option

```freyja plot aggregated-outputs.tsv --lineages --output my-plot.pdf```

To incorporate sampling date information, we can supply our metadata (in csv format) as an option to ```freyja plot``` using the form

```freyja plot aggregated-outputs.tsv --times my-metadata.csv --output my-plot.pdf```

By default, this will group samples by the month of collection. You can specify daily plotting intervals using the ```--interval D``` or ```--interval W``` for plotting by epiweek. For additional options, try entering ```freyja plot --help``` in the terminal. 

For more complex analyses, we can develop custom scripts for analyzing the data. See [here](https://github.com/andersen-lab/Freyja/wiki/custom-plotting-tutorial) for an example.




 





