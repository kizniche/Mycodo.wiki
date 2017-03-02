Currently only the Mycodo settings are backed up when the system is upgraded from the Upgrade option of the web UI. If you would like to create a full backup that includes all the sensor data, which can be used to set up Mycodo on a new system as it was on the old, you can follow these steps:

## Backup

#### Backup the influx databases

```bash
influxd backup <path-to-metastore-backup>
influxd backup -database mycodo_db <path-to-database-backup>
```
 
#### Backup the Mycodo databases

```bash
cd ~/Mycodo/databases
tar zcf ~/Mycodo-databases.tar.gz users.db mycodo.db
```

## Restore

On the new system, assign the same IP as the old system (if using the remote admin).

#### Clone the latest Mycodo from github

Note: ensure [prerequisites](#install-notes) are taken care of first

```bash
cd ~
clone git clone https://github.com/kizniche/Mycodo
```

#### Extract the databases

```bash
tar zxvf ~/Mycodo-databases.tar.gz -C ~/Mycodo/databases
```

#### Update the databases

```bash
cd ~/Mycodo/databases
alembic upgrade head
```

#### Execute the Mycodo setup.sh script

```bash
cd ~/Mycodo/install
sudo /bin/bash setup.sh
```

#### Restore the influx databases

```bash
service influxdb stop
influxd restore -metadir /var/lib/influxdb/meta <path-to-metastore-backup>
influxd restore -datadir /var/lib/influxdb/data <path-to-database-backup>
sudo chown -R influxdb:influxdb /var/lib/influxdb
service influxdb start
```

The order of these events are important, because databases will be created and services started while the setup.sh script is running, so certain commands need to be done before this happens.

You could also copy the influx databases and just copy the entire Mycodo directory (archive to preserve permissions) to a new system, but I was writing from the perspective of backing up the most minimal set of data, so if a system became corrupt somewhere, the backups could be restored to a new system.