As we develop our code we need a way to track changes and share our work with collaborators. To do this, we'll use git, a version control system that when combined with its cloud-based companion, github (where this wiki is currently hosted), enables code versioning, sharing, and much more. Git can be installed using the directions [here](https://git-scm.com/downloads). For our current purposes, let's also install the [github CLI](https://anaconda.org/conda-forge/gh) (command line interface) in order to handle authentication. If you have not yet made a [github](https://github.com/) account, go ahead and do so. 

To check that git is properly installed, try typing ```git``` into the terminal and press enter (you should see a series of options if things are working). Git includes a range of tools for tracking code development, but for the most part we'll be using a subset of them (clone, add, commit, push, and pull). 

Usually we'll be working from a shared repository (also known as a repo) on github. To download the repo, navigate to the main page ([github.com/joshuailevy/RUN-WW](github.com/joshuailevy/RUN-WW) for this repository) and click on the green "Code" button. You'll see a link that pops up that is listed as "https". Copy this link. You'll then run the command

```
git clone abc
```
where you'll replace "abc" with the link you've copied from the repo. This will download the repo to your local machine, and once downloaded you can access the repo by "cd"-ing into the downloaded directory. 

When we make a new file in this directory, or update an existing file, and are ready to record our changes, we proceed through a few standard steps. First, we'll add the new/updated files (also called "staging") to our list of files that we're ready too add. For example, 

```git add test.py```
or we can do multiple files like

```git add test.py test.sh```
Then we'll need to attach a comment to this addition to the codebase that describes what we've changed. For example, 

```git commit -m "added new NGS read analysis tool"```

Finally, we can go ahead and push these changes to github using the command:

```git push origin main```

which will send our updates to the main branch of the repository. In group projects, one person may make progress on the code and others may want to access those changes. In this case, we may want to run 

```git pull```

which will "pull" changes from the remote and incorporate them on your local version of the repo. 

Finally, in practice we may not want to directly push changes directly to the main "branch" of the repo, since we want to make sure that the main branch is fully functional. To do this, we'll switch to a separate branch, that we'll call "dev" (for development). 
```git checkout -b dev```. We'll then use all of the same steps as above, but instead we would push changes to "dev" using the command 
```git push origin dev```. When we're ready, we can then merge these changes with the main branch on github using a Pull Request.

 





