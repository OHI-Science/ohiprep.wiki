## Process

|     | `github.com/[org]/[repo]` (org web)  | `github.com/[user]/[repo]` (user web) |   `~/github/[repo]` (user local) |
| --- |------------------------  | -------------------------- | -------------- |
| ->1x |                          | -> [fork](https://help.github.com/articles/fork-a-repo)            | -> [clone](https://help.github.com/articles/fetching-a-remote)    |
| <- |  [merge pull request](https://help.github.com/articles/merging-a-pull-request) {admin} <-                           | <- [pull request](Fork & Pull Model) | <- [push](https://github.com/OHI-Science/ohiprep/wiki/Setup#rstudio), <-> [commit](https://github.com/OHI-Science/ohiprep/wiki/Setup#rstudio) |

where:
* `[org]` is an organization (eg ohi-science)
* `[repo]` is a repository in the orgranization (eg ohicore, ohiprep, etc.)
* `[user]` is your github username

### Other workflows

* [github-flow](http://scottchacon.com/2011/08/31/github-flow.html)
* [git-flow](http://nvie.com/posts/a-successful-git-branching-model/)

## Resolving Conflicts

See:
* [**Resolving a merge conflict from the command line** · GitHub Help](https://help.github.com/articles/resolving-a-merge-conflict-from-the-command-line):
* [issue #39](https://github.com/ohi-science/ohicore#39)

```bash
# on BB's Mac, go to temporary folder
cd ~/GitHub_Mac/tmp

# clone repo for which I have admin
git clone https://github.com/ohi-science/ohiprep.git
cd ohiprep

# checkout a new branch and pull other repo onto it
git checkout -b Melsteroni-master master
git pull https://github.com/Melsteroni/ohiprep.git master
# CONFLICT (modify/delete): Global/NCEAS-Regions_v2014/ingest_checks.R 
#   deleted in e593aa10b875e6ac42740040aface8c9e974c762 and modified in HEAD. 
#   Version HEAD of Global/NCEAS-Regions_v2014/ingest_checks.R left in tree.
# Automatic merge failed; fix conflicts and then commit the result.

# make changes (for deleted files, simply `git add` to keep)
git add Global/NCEAS-Regions_v2014/ingest_checks.R

# commit, checkout master, merge updated branch, and push to remote
git commit
git checkout master
git merge Melsteroni-master
git push
```

## Issues
* [**ohicore milestones on HuBoard**](https://huboard.com/OHI-Science/ohicore#/milestones) - excellent overview 
  - [HuBoard customizations](https://github.com/rauhryan/huboard/wiki#guide-to-customizing-your-huboard)
  - [Kanban six core practices](http://en.wikipedia.org/wiki/Kanban_(development)#Six_core_practices)
  - maintain ordering by editing `order` in top comment of issue:

    ```
    <!---
    @huboard:{"order":0.01,"custom_state":""}
    -->
    ```

* [GitHub Issues 2.0: The Next Generation](https://github.com/blog/831-issues-2-0-the-next-generation) - lots of useful tips, including keyboard shortcuts

* [GitHub Mention @somebody. They're notified.](https://github.com/blog/821-mention-somebody-they-re-notified)

  including `@user` in issue comments notifies that person and subscribes to future updates.

* Trying to enable creation of issues via email alone:

  * [Connect GitHub to Email via IFTTT](https://ifttt.com/connect/github/email) doesn't seem to work based on [my recipe](https://ifttt.com/myrecipes/personal/9014552): _Send trigger@ifttt.com an email tagged #ohicoreIssue from bbest@nceas.ucsb.edu_.

* [Closing Issues Across Repositories](https://github.com/blog/1439-closing-issues-across-repositories)

  > Now you can include "fixes user/repo#45" in your commit message, and it will close the referenced issue, provided you have the permission to push to that repository.

* [GitHub Issues API](http://developer.github.com/v3/issues/)

  `curl -i -u bbest https://api.github.com/issues`

* [github-issues-import](https://github.com/IQAndreas/github-issues-import) - this Python script allows you to import issues and pull requests from one repository to another

* [gissues - GitHub Issues](http://gissues.com)

* [GitHub: Merging Repos, Migrating Issues](http://www.skybluetrades.net/blog/posts/2013/09/21/github-merge-and-migrate.html)


* tutorial: [Team Collaboration With GitHub](https://code.tutsplus.com/articles/team-collaboration-with-github--net-29876)

## Styling
* [Emoji cheat sheet for Campfire and GitHub](http://www.emoji-cheat-sheet.com/)
* [Say Hello to Octicons](https://github.com/blog/1106-say-hello-to-octicons)
  * [Icon Fonts are Awesome](http://css-tricks.com/examples/IconFont/)
  * [Icons · Styleguide](https://github.com/styleguide/css/7.0)

## Markdown
* [Mastering Markdown · GitHub Guides](https://guides.github.com/overviews/mastering-markdown/)

## Reproducible Science
* [A review paper describing how git can be used to improve reproducibility in science](https://github.com/karthik/smb_git)
* [Productivity in RStudio](http://rpubs.com/bdbest/rprod) [bbest]: data wrangling with dplyr, versioning with github, documenting with markdown _(note: presentation itself done in RStudio with markdown in presentation mode)_
