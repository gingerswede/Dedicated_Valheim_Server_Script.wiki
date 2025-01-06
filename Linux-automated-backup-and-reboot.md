# Automated backup and reboot

When running a dedicated Valheim server you will need to reboot the physical server. This is to prevent the players to experience random client crash [[1]](https://www.reddit.com/r/valheim/s/qlTjO4m7Sz). To prevent this you may need to reboot the server [[2]](https://www.reddit.com/r/valheim/s/A05nN4ySlI).


## Ubuntu 22.04

This guide applies to Ubuntu 22.04 and make use of a bash script and cron scheduling. This guide and script assumes that you are using default paths and recommended installation directory. This also relies on the use of cron jobs, for more information about cron jobs please consult the crontab man pages [[3]](https://linux.die.net/man/1/crontab). This guide will create a backup reboot at 4am every day.

1. Go to the Dedicated_Valheim_Server_Script directory.
```sh
cd /opt/Dedicated_Valheim_Server_Script/
```
2. Make the valheim_backup.sh script executable by running:
```sh
sudo chmod +x ./valheim_backup.sh.
```
3. Open crontab using sudo.
```sh
sudo crontab -e
```
4. Select the editor you are most comfortable with. This guide will assume nano.
5. Add the following line at the end of the file
```sh
0 4 * * 0-7 /opt/Dedicated_Valheim_Server_Script/valheim_backup.sh
```
6. Save and exit (For nano press _ctrl+s_ to save and _ctrl+x_).

### Crontab schedule explanation

To edit the frequency or time you want to reboot your server, make changes to the numbers and asterisks. 
```
0 (minute of hour) 4 (hour of day) * (day of month) * (month) 0-7 (day of week) /opt/Dedicated_Valheim_Server_Script/valheim_backup.sh (command to run)
```

## Run manually

**!!!WARNING!!!**

This will shut down your Valheim servers and reboot the computer that is running the servers.

You can run the script manually at any time by executing the following
```sh
sudo /opt/Dedicated_Valheim_Server_Script/valheim_backup.sh
```