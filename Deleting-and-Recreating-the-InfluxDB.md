```
sudo service mycodo stop
sudo influxd backup /mycodo_db_backup
influx
> DROP DATABASE mycodo_db
exit
sudo /home/pi/Mycodo/mycodo/scripts/upgrade_commands.sh update-influxdb-db-user
sudo service mycodo start
```