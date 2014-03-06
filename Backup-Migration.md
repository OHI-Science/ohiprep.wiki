## PostgreSQL

* TODO: switch from zipped daily pg_dumps of individual databases to  of all databases to one file using [pg_dumpall](http://www.postgresql.org/docs/9.1/static/app-pg-dumpall.html):
  - [pg_dumpall fancy backup](http://wiki.bacula.org/doku.php?id=application_specific_backups:postgresql#all_databases_in_a_single_file_pg_dumpall)
  - [pg_dumpall simple backup](http://my.safaribooksonline.com/book/networking/network-management/9781849519847/1dot-network-backup-with-bacula-how-to/ch01s05_html)

## Crontabs
`sudo -u [LOGIN] crontab -l`

* **postgres**
```{bash}
# m h  dom mon dow   command
@weekly $HOME/db-backup-weekly.sh 2>/dev/null 1>/dev/null
```

* **root** - BB commented weekly 2014-03-06
```{bash}
# m h  dom mon dow   command
0 3 * * * /usr/local/ohi/sbin/ohi-backup-nightly
#0 5 * * 1 /usr/local/ohi/sbin/ohi-backup-weekly
```

* **ohi** - BB commented weekly 2014-03-06
```{bash}
SHELL=/bin/bash
@hourly  /usr/local/ohi/sbin/cron-hourly.sh >/dev/null 2>>/var/log/ohi/cron.err
@daily   /usr/local/ohi/sbin/cron-daily.sh >/dev/null 2>>/var/log/ohi/cron.err
#@weekly  /usr/local/ohi/sbin/cron-weekly.sh >/dev/null 2>>/var/log/ohi/cron.err
@monthly /usr/local/ohi/sbin/cron-monthly.sh >/dev/null 2>>/var/log/ohi/cron.err
```

## Scripts

### /usr/local/ohi
/usr/local/ohi/sbin -> /var/data/ohi/usr/local/sbin

#### ohi-backup-weekly
```{bash}
#!/bin/bash

function doit () {
    rsync -ao --delete $1 $2
    chown -R ohi.ohi $2
    chmod -R ug+rX $2
}

. /etc/ohi/profile.sh

# fast nightly data backup -- for quick access to 1-day old files
doit ${OHI_DISK_DATA}/ ${OHI_DISK_TMP}/data-backup/weekly

# fast nightly home backup -- for quick access to 1-day old files
doit ${OHI_HOME}/ ${OHI_DISK_TMP}/home-backup/weekly

# fast nightly data backup -- for quick access to 1-day old files
doit ${OHI_DISK_LIB}/ ${OHI_DISK_TMP}/lib-backup/weekly
```

#### cron-weekly.sh
```{bash}
#!/bin/bash
source $HOME/.profile # best way to force a login shell
cd $OHI_RUNDIR && {
  export PATH="$OHI_HOME/sbin:$PATH"

  # log this job
  #ohi-shell echo "Running $0"

  # delete any unused files
  pushd "$OHI_DISK_L1" && {
    echo "Purging files not accessed in last 30 days"
    find . -type f -atime "+30" -writable -print #-delete
    popd
  }

  # mirror data from external sites (static only, run ohi-mirror one at a time)
  #for t in static; do
  #  ohi-shell mirrors $t | xargs -L 1 ohi-mirror >> $OHI_LOGDIR/mirror.log 2>&1
  #done
}

exit 0
```

## Environment
`env | grep -i OHI_`
```{bash}
OHI_DISK_DATA=/var/data/ohi
OHI_HOME=/usr/local/ohi
OHI_DISK_LIB=/var/lib/ohi
OHI_DISK_TMP=/var/cache/ohi


OHI_MODELDIR=/var/data/ohi/model
OHI_STABLEDIR=/var/data/ohi/stable
OHI_CACHEDIR=/var/cache/ohi/cache
OHI_CLEANDIR=/var/data/ohi/stable
OHI_PROJDIR=/var/lib/ohi/proj
OHI_LOGDIR=/var/log/ohi
PGDATABASE=ohi_nature2012
OHI_CONFDIR=/etc/ohi
OHI_INGESTDIR=/var/cache/ohi/ingest
OHI_PUBDATADIR=/var/lib/ohi/ftp/pub/data
OHI_DISK_L5=/var/cache/ohi
OHI_DISK_L7=/var/lib/ohi
OHI_PUBCATALOGDIR=/var/lib/ohi/ftp/pub/catalog
OHI_DISK_L1=/var/cache/ssd/ohi
OHI_STAGEDIR=/var/cache/ohi/staged
OHI_DISK_L3=/var/log/ohi
OHI_DISK_LOG=/var/log/ohi
OHI_DISK_L9=/var/data/ohi
OHI_READYDIR=/var/cache/ssd/ohi/ready
OHI_REBUILD=all
OHI_RAWDIR=/var/data/ohi/raw
OHI_DISK_RUN=/var/cache/ssd/ohi
OHI_PARAMDIR=/var/lib/ohi/param
OHI_MIRRORDIR=/var/cache/ohi/mirror
OHI_RUNDIR=/var/cache/ssd/ohi
OHI_PUBDIR=/var/lib/ohi/ftp/pub
```

## Actions

```{bash}
sudo rm -rf /var/cache/ohi/data-backup/weekly
sudo -u ohi crontab -e
sudo -u root crontab -e
sudo -u ohi crontab -e
```