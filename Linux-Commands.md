
Here's a little help about this exploration process on neptune:

1. Fire up terminal. You can run Putty on Windows (download, NCEAS help).
Connect to neptune. If your Windows login is already frazier you don't need frazier@".

    ```{bash}
    ssh frazier@neptune.nceas.ucsb.edu
    ```

2. Inspect with linux commands. 

    ```{bash}
    # change directory
    cd /var/data/ohi/model/GL-NCEAS-Pressures_v2013a
    
    # get regular expression (grep) for files in current directory
    grep subtidal *
    
    # locate files over entire filesystem
    locate hd_subtidal_hb
    
    # look at sequence of scripts without running
    flow -n
    
    # get help or manual on commands
    flow --help
    man grep
    ```