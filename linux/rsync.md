# Copy files


```shell
rsync --progress --human-readable --times --recursive --checksum --log-file=rsync_$(date +%F_%R).log  postgres/  /mnt/o/Proj/HA_pg_db/postgres/ --delete-after
```

## NFS to NFS

```shell
/mnt/share/HA_Share_2Tb/
/mnt/share/HA_Share_2Tb/HA_Backup
/mnt/share/HA_Share_2Tb/HA_Cameras
/mnt/share/HA_Share_2Tb/HA_Media
/mnt/share/HA_Share_2Tb/porichka
/mnt/share/HA_Share_2Tb/Reolink-snapshots

# At NAS
1.1.1.1:/mnt/Main/Cameras          /mnt/share/NAS/Cameras        nfs  auto,rw,noatime,nolock,bg,nfsvers=3,intr,tcp,actimeo=1800 0 0
1.1.1.1:/mnt/Main/Data/HA_Backup/  /mnt/share/NAS/HA_Backup      nfs  auto,rw,noatime,nolock,bg,nfsvers=3,intr,tcp,actimeo=1800 0 0

```

## Cron

https://docs.oracle.com/en/operating-systems/oracle-linux/9/cron/cron_table_fields_reference.html


`vi /etc/crontab`
`crontab -e`

Check
`crontab -l`
`crontab -r`
`tail -f /var/log/cron`

Do not use "--delete-after" here, we need to keep all files at NAS, and only later decide what to delete at NAS!

```crontab
# Example of job definition:
# .---------------- minute (0 - 59)
# |  .------------- hour (0 - 23)
# |  |  .---------- day of month (1 - 31)
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
# |  |  |  |  |
# *  *  *  *  * user-name  command to be executed
PATH=/bin:/usr/bin

# SYNC 
2 30 * * 6 root /usr/bin/rsync --prune-empty-dirs --human-readable --recursive --quiet --stats --log-file=/mnt/share/NAS/Cameras/rsync_logs/cameras_$(date +"\%F_\%R").log /mnt/share/HA_Share_2Tb/HA_Cameras/ /mnt/share/NAS/Cameras
# Delete older only after sync to NAS. Decide what to delete completely at NAS
6 30 * * 6 root /usr/bin/find /mnt/share/HA_Share_2Tb/HA_Cameras/ -name "*.mp4" -type f -mtime +180 -delete
7 30 * * 6 root /usr/bin/find /mnt/share/HA_Share_2Tb/HA_Cameras/ -name "*.tmp" -type f -mtime +30 -delete

# SYNC 
2 30 * * 0 root /usr/bin/rsync --prune-empty-dirs --human-readable --recursive --quiet --stats --log-file=/mnt/share/NAS/HA_Backup/rsync_logs/backup_$(date +"\%F_\%R").log /mnt/share/HA_Share_2Tb/HA_Backup/ /mnt/share/NAS/HA_Backup
# Delete older only after sync to NAS. Decide what to delete completely at NAS
6 30 * * 6 root /usr/bin/find /mnt/share/HA_Share_2Tb/HA_Backup/ -name "*.tar" -type f -mtime +180 -delete



```

`crontab -l`