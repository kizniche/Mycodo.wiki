This is not a recommended method for upgrading Mycodo. Only follow these instructions if you know what you're doing or you were instructed to do so by a Mycodo developer. Using this method has a very real chance of breaking your system.

#### Edit ~/Mycodo/mycodo/config.py

Change this line near the top of the file:

```
FORCE_UPGRADE_MASTER = False
```

to:

```
FORCE_UPGRADE_MASTER = True
```

Then save your edit.

#### Restart the Mycodo frontend

```
sudo service mycodoflask restart
```

#### Navigate to the upgrade page (Config -> Upgrade)

You can now upgrade Mycodo to the latest commit on the Github master branch.