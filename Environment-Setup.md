Before we can start doing analyses, we'll first need to install a series of software packages. The most common way this is done is using conda, a package management system that enables creation of "virtual environments", which can be activated to enable use of desired packages. 

If you have not yet installed or tried out conda, some details on how to [install](https://docs.anaconda.com/free/anaconda/install/) and [get started](https://conda.io/projects/conda/en/latest/user-guide/getting-started.html). 

To create an environment (which here we'll call "test"), you'll enter 

```
conda create -n test
```
This environment can then be activated using the "activate" command:
```
conda activate test
```
If your environment has been activated, you should see "(test)" appear on the left-most part of your command line/terminal. 


Next, you'll want to add some important "channels" that contain key bioinformatics packages to your conda installation:
```
conda config --add channels bioconda
conda config --add channels conda-forge
```

Now we're ready to start installing the packages we need. Here, we should be able to get everything using

```conda install minimap2 freyja```

Which will install minimap2, freyja, and all of the associated dependencies (this may take a few minutes). In practice, you can always just find the conda installation page for you packages to find the specific install command you want [freyja install page](https://anaconda.org/bioconda/freyja). If you ever want to leave your "environment" you can simply type ```conda deactivate```. 

Optional: Sometimes the default "solver" option is a bit slow for conda. You may want to try out the mamba solver instead, which can be installed using 
```
conda install -n base conda-libmamba-solver
conda config --set solver libmamba
```
