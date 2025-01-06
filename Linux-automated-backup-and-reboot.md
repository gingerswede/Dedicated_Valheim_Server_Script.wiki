# Automated backup and reboot

When running a dedicated Valheim server you will need to reboot the physical server. This is to prevent the players to experience random client crash [1](https://www.reddit.com/r/valheim/s/qlTjO4m7Sz). To prevent this you may need to reboot the server [2](https://www.reddit.com/r/valheim/s/A05nN4ySlI).


## Linux

This guide applies to Ubuntu 22.04 and make use of a bash script and cron scheduling. It also requires using the default settings of njordmenu Dedicated Valheim Server script.

### Bash script

`#!/bin/bash`

`filename="/home/steam/worlds.txt"`

`declare -a worldNames`

`i=0`

`while IFS= read -r line; do`
    `worldNames[i]=$line`
    `i=i+1`
`done < "$filename"`

`backupPath=/home/steam/backups`
`TODAY=$(date +%Y-%m-%d-%T)`
`logfile=/var/log/valheim-backup`

`echo "$TODAY" >> $logfile`

`for name in "${worldNames[@]}"`
`do`
    `echo "Stopping server $name" >>  $logfile`

    `systemctl stop valheimserver_$name.service`

    `sleep 10`

    `echo "$name stopped" >>  $logfile`

    `find "$backupPath/$name/"* -mtime +14 -type f -delete`

    `sleep 1`

    `echo "Backing up $name" >>  $logfile`

    `tar czf "$backupPath/$name/valheim-backup-$TODAY.tgz" "/home/steam/.config/unity3d/IronGate/Valheim/$name/"*`

    `sleep 10`
`done`

`echo "Backed up ${#worldNames[@]} servers" >>  $logfile`

`echo "Rebooting" >>  $logfile`

`reboot`