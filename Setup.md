Instructions for installing software needed to use GitHub and RStudio with OHI-Science repositories.

## Git

* [**Install Git**](http://git-scm.com/downloads)

### Git on Windows

When running the Windows installer, all default options are fine except "Adjusting your PATH environment", which you should select "_**Run Git and included Unix tools from the Windows Command Prompt**_" for RStudio's git tab to fully work.
  ![](https://raw.github.com/OHI-Science/ohigit/master/wiki/img/git_install_windows_pathutils.png)

### Setup Identity

Per the [git documentation](http://git-scm.com/book/en/Getting-Started-First-Time-Git-Setup#Your-Identity): "This is important because every Git commit uses this information, and it’s immutably baked into the commits you pass around." Launch Terminal in Mac or go to command line in Windows (Start > Run > cmd) and substitute John Doe with your info:

```{bash}
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
git config --list
```

You can check settings with the following:

```{bash}
git config --list
```

## GitHub

### Sign up

Sign up for GitHub at http://github.com. 

### Install

[Download GitHub](https://help.github.com/articles/set-up-git) and install specific to your operating system.

### Fork a Repository
After signing in, visit a GitHub repository, such as [ohicore](https://github.com/OHI-Science/ohicore) or [ohiprep](https://github.com/OHI-Science/ohiprep) and [fork](https://help.github.com/articles/fork-a-repo) your own copy.

![fork github](https://raw.github.com/OHI-Science/ohiprep/master/wiki/img/github_forking.jpg)

## RStudio

Go to menu File > New Project... > Version Control > Git and enter URL, directory and containing folder.  (In example below be sure to substitute 'OHI-Science' with your GitHub username and 'ohigit' with the forked github repository.)

![rstudio new git project](https://raw.github.com/OHI-Science/ohigit/master/wiki/img/rstudio_newproject_ohigit.png)

Once you're done, you should then see an extra **Git** pane in RStudio like:

![git pane](https://raw.github.com/OHI-Science/ohiprep/master/wiki/img/rstudio_git_commit.jpg)

You can then **Commit** changes to your local repository. Don't forget to also **Push** these commits to the remote repository (ie GitHub).

If upon executing a Push, you see an error like this (particularly on Mac), then you need to [setup your Git identity](#wiki-setup-identity):

```
error: unable to read askpass response from 'rpostback-askpass'
fatal: could not read Username for 'https://github.com': Device not configured
```

