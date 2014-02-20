Accessing data files:

1. **in code** to determine the root directory based on OS (like [here](https://github.com/bbest/ohicore/blob/master/inst/extdata/data_create.R#L18-L200)), which I can turn into an easy to use function that would supply the prefix to any paths subsequently set in the code

1. **on network**
  * **at UCSB**
    * **on Mac** in Finder menu Go > Connect to Server... `smb://neptune/data_edit`. Then it's available locally at `/Volumes/data_edit`.
    * **on Windows** in Windows Explorer, right click on Computer > Map network drive... `\\neptune\data_edit` to drive N:. Then it's available locally at `N:\`.

  * **outside UCSB**
  * I figured out how to remotely mount our neptune shares even when outside UCSB (by SSH tunneling), and was going to post a FAQ on how to do this on Mac and Windows.

1. **offline** via:
  * **Cyberduck** For the case of having an internet connection but outside UCSB, we previously suggested using local copies of files copied over with Cyberduck. This can make it tricky to determine which files need to be copied back to the server, although there is a [Cyberduck synchronization](https://trac.cyberduck.io/wiki/help/en/howto/sync) option.
  * **Dropbox analogue** For larger data files, there's automated sync'ing options like [Dropbox](https://www.dropbox.com/) and [Google Drive](https://drive.google.com/). Nick has been exploring open-source options like [OwnCloud](http://owncloud.org/), which now may be mature enough to host on neptune. I like seeing [OwnCloud's Add Folder](http://doc.owncloud.com/desktop/1.5/visualtour.html#adding-a-folder) option for selectively being able to choose which folders to sync akin to [Dropbox's Selective Sync](https://www.dropbox.com/help/175/en). This is critical for being able to locally store only the currently needed folders from neptune and not the entire server.