This is not a recommended method for upgrading Mycodo. Only follow these instructions if you know what you're doing or you were instructed to do so by a Mycodo developer. Using this method has a very real chance of breaking your system.

There are 2 ways to instruct Mycodo to upgrade to the master branch:

#### 1. Manually Edit ~/Mycodo/mycodo/config.py

Change this line near the top of the file:

```
FORCE_UPGRADE_MASTER = False
```

to:

```
FORCE_UPGRADE_MASTER = True
```

Then save your edit.

Restart the Mycodo frontend:

```
sudo service mycodoflask restart
```

#### 2. Edit ~/Mycodo/mycodo/config.py from the frontend

Go to the [Gear Icon] -> Configure -> Diagnostics page and press the "Set to Upgrade to Master" button. config.py will be edited and the frontend will be automatically restarted.

#### Finally: Navigate to the upgrade page ([Gear Icon] -> Upgrade)

You can now upgrade Mycodo to the latest commit on the Github master branch.