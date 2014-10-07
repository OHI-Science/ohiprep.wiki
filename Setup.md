Instructions for installing software needed to use versioning, files and servers associated with OHI.

See also the [ohiprep README](https://github.com/OHI-Science/ohiprep/blob/master/README.md) for an overview of files managed as:

1. `text` files versioned with **GitHub**, and 
2. `binary` other files backed up and accessed on the file server **neptune.nceas.ucsb.edu**.

##### Table of Contents
* [Versioning](#versioning)
  - [Git](#git)
    + [Git on Mac](#git_mac)
    + [Git on Windows](#git_windows)
    + [Setup Git Identity](#git_identity)
  -  [GitHub](#github)
    + [Sign up for GitHub](#github_signup)
    + [Install GitHub](#github_install)
    + [Fork a repository](#github_fork)
  - [RStudio](#rstudio)
    + [RStudio via web browser](#neptune_rstudio)
* [UCSB specific access](#ucsb)
  -  [Neptune Linux file server](#mount)
    + [VPN for offsite](#vpn) 
  - [RDP to Vulcan Windows server for ArcGIS, etc](#rdp)

<a name="versioning"/>
# Versioning
We use a combination of GitHub and RStudio software because of these [Software Features](Software-Features).

<a name="git"/>
## Git

* [**Install Git**](http://git-scm.com/downloads)

<a name="git_mac"/>
### Git on Mac

[*git* on Mac](https://github.com/OHI-Science/ohimanual/blob/master/tutorials/git_mac.md#git-on-mac)

<a name="git_windows"/>
### Git on Windows

[*git* on Windows](https://github.com/OHI-Science/ohimanual/blob/master/tutorials/git_windows.md#git-on-windows)

<a name="git_identity"/>
### Setup Git Identity

Per the [git documentation](http://git-scm.com/book/en/Getting-Started-First-Time-Git-Setup#Your-Identity): "This is important because every Git commit uses this information, and it’s immutably baked into the commits you pass around." Launch Terminal in Mac or go to command line in Windows (Start > Run > cmd) and substitute John Doe with your info:

```{bash}
git config --global user.name jdoe
git config --global user.email johndoe@example.com
git config --list
```

You can check settings with the following:

```{bash}
git config --list
```

**It is also possible to set permissions for a specific repo instead of 'globally'**. 

First, change to your home directory, then make a directory to store github repositories, aka repos:
```
cd ~
mkdir github
cd github
```

Clone a repo here; for example ohi-israel:
```
git clone https://github.com/OHI-Science/ohi-israel.git
cd ohi-israel
```

Now set user info for only this repo:
```
git config user.name "John Doe"
git config user.email "jdoe@example.com"
```

Windows only: allow saving of passwords for repo (Mac does this automatically):
```
git config credential.helper wincred
```

Now let's try a minimal test to make a local commit and then push changes up to the repo.

Check status of git:
```
git status
```

Touch a file from within the repo and check the status of git:
```
touch test.md
git status
```

Add the file to register a change in the file system and check status of git:
```
git add test.md
git status
```

Commit this change locally and check status of git:
```
git commit -m "testing"
git status
```
The response should be: "Your branch is ahead of 'origin/master' by 1 commit".

Now push back up to the repo on github, ie 'origin/master'
```
git push
```
You should get prompted for username and password first time, stored thereafter. 


<a name="github"/>
## GitHub

<a name="github_signup"/>
### Sign up for GitHub

Sign up for GitHub at http://github.com. 

<a name="github_install"/>
### Install GitHub

[Download GitHub](https://help.github.com/articles/set-up-git) and install specific to your operating system.

<a name="github_fork"/>
### Fork a Repository
After signing in, visit a GitHub repository, such as [ohicore](https://github.com/OHI-Science/ohicore) or [ohiprep](https://github.com/OHI-Science/ohiprep) and [fork](https://help.github.com/articles/fork-a-repo) your own copy.

![fork github](https://raw.github.com/OHI-Science/ohiprep/master/wiki/img/github_forking.jpg)

## RStudio

Go to menu File > New Project... > Version Control > Git and enter URL, directory and containing folder.  (In example below be sure to substitute 'OHI-Science' with your GitHub username and 'ohigit' with the forked github repository.)

![rstudio new git project](https://raw.github.com/OHI-Science/ohigit/master/wiki/img/rstudio_newproject_ohigit.png)

Once you're done, you should then see an extra **Git** pane in RStudio like:

![git pane](https://raw.github.com/OHI-Science/ohiprep/master/wiki/img/rstudio_git_commit.jpg)

You can then **Commit** changes to your local repository. Don't forget to also **Push** these commits to the remote repository (ie GitHub).

If upon executing a Push, you see an error like this (particularly on Mac), then you need to [setup your Git identity](#setup-git-identity):

```
error: unable to read askpass response from 'rpostback-askpass'
fatal: could not read Username for 'https://github.com': Device not configured
```

<a name="neptune_rstudio"/>
### RStudio via web browser

Another great, fast option is to use RStudio directly on Neptune. You just need to login here:

  http://neptune.nceas.ucsb.edu/rstudio

It's as fully featured as the desktop version, and your session persists even when disconnected. You can clone a Github repository like ohiprep to your home folder (see above), and use the Upload function to transfer files whether into ohiprep (code / csvs) or /var/data/ohi/git-annex (larger / binary).

![neptune/rstudio](https://raw.githubusercontent.com/OHI-Science/ohiprep/master/wiki/img/neptune_rstudio.png)



<a name="ucsb"/>
# UCSB Specific Access

<a name="mount"/>
## Neptune Linux File Server

To connect to the binary (non-text) non-versioned (but backed up) files related to [ohiprep](https://github.com/OHI-Science/ohiprep), you will need access to the file server `neptune.nceas.ucsb.edu`. Presuming you have been granted an account by BB on neptune, you can mount the file shares locally at NCEAS or with a virtual private network (VPN) connection offsite.

On Mac, Finder application, Go menu, Connect to Server...:

```
smb://neptune.nceas.ucsb.edu/data
smb://neptune.nceas.ucsb.edu/local
```

On Windows, [map a network drive](http://www.wikihow.com/Map-a-Network-Drive) to:

```
\\neptune.nceas.ucsb.edu\data
\\neptune.nceas.ucsb.edu\local
```

**Note**: The above file shares are _read-only_. To use _read and write_ shares, suffix with `_edit`, eg `\\neptune.nceas.ucsb.edu\data_edit`.

<a name="vpn"/>
### VPN for offsite 

Mount shares on `neptune.nceas.ucsb.edu` from any online connection outside NCEAS and get access to UCSB subscribed journals online using the UCSB virtual private network (VPN), which requires:
   - [UCSBNetID](http://www.identity.ucsb.edu/customers/provisioning/) with [affiliate option](http://www.identity.ucsb.edu/customers/affiliates/)
   - [UCSB VPN client software](http://www.oit.ucsb.edu/network_services/VPN_service/get_connected.asp)

Note from Melanie: On Windows 8, due to increased security, you need to install the OpenVPN GUI client and then configure it to run as administrator prior to running that "configuration" file.  Then restart everything.

<a name="rdp"/>
## RDP to Vulcan Windows Server for ArcGIS, etc

You can use Vulcan to run remote Windows processes, particularly for ArcGIS and RStudio, or for just quickly browsing Neptune's files (since the servers are connected with high bandwidth). You will need to have been granted an account by BB and use the latest Remote Desktop Client software.

* Mac: [Microsoft Remote Desktop app for Mac](https://itunes.apple.com/us/app/microsoft-remote-desktop/id715768417?mt=12)
* Windows: the Remote Desktop Client comes with all Microsoft operating systems.

Here's an example connection in the Mac RDP client:

![Mac RDP connection](https://raw.github.com/OHI-Science/ohiprep/master/wiki/img/rdp_mac_vulcan.png)