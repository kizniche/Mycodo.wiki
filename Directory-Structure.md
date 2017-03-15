This is the structure of Mycodo, so it may assist anyone to understand or modify the system. I'll try to keep this current.


```
Mycodo/
├── CHANGELOG.md - Mycodo version changelog
├── databases - SQLite databases (for configuration)
│   ├── alembic - Alembic SQL database migration tool
│   │   └── versions - Scripts to upgrade/downgrade databases
│   │       ├── 04303bc223c4_create_dynamic_pid_setpoint_table.py
│   │       ├── px5pvbcdpw46_rename_table.py
│   │       └── ...
│   ├── mycodo.db - Mycodo settings
│   ├── notes.db
│   ├── statistics.csv - Anonymous statistics data
│   └── users.db - User settings
├── env - Python virtual environment
├── init_databases.py - Script to create SQLite databases and users
├── install
│   ├── crontab.sh - Ensures proper line is in crontab
│   ├── mycodo.service - Systemd script
│   ├── mycodo_flask_apache.conf - Apache2 configuration file
│   ├── requirements.txt - Python module requirements
│   └── setup.sh - Mycodo install script
├── mycodo
│   ├── config.py - Global configuration file
│   ├── controller_lcd.py - LCD controller class
│   ├── controller_log.py - Log controller class
│   ├── controller_pid.py - PID controller class
│   ├── controller_relay.py - Relay controller class
│   ├── controller_sensor.py - Sensor controller class
│   ├── controller_timer.py - Timer controller class
│   ├── daemonutils.py - Various functions to assist mycodo_daemon.py
│   ├── databases - SQL database manipulation framework (SQLAlchemy)
│   │   └── ...
│   ├── devices - Python modules for devices (such as I2C multiplexer)
│   │   ├── ads1x15.py
│   │   ├── camera_pi.py
│   │   └── ...
│   ├── flaskforms.py - Flask form classes
│   ├── flaskutils.py - Various functions to assist the flask UI
│   ├── mycodo_flask - HTTP server files (Flask)
│   │   ├── admin_routes.py - Admin page routes
│   │   ├── authentication_routes.py - Authentication routes
│   │   ├── general_routes.py - General routes
│   │   ├── method_routes.py - Method routes
│   │   ├── page_routes.py - General page routes
│   │   ├── settings_routes.py - Settings page routes
│   │   ├── ssl_certs - Location of HTTP SSL certificates
│   │   ├── static - Static files reside (images, css, js, etc.)
│   │   ├── templates - Flask HTML templates
│   │   │   ├── 404.html
│   │   │   ├── flash_messages.html - Error message handler
│   │   │   ├── layout.html - Template for pages/, settings/, /tools
│   │   │   ├── layout-remote.html - Template for /remote
│   │   │   ├── layout-settings.html - Template for /settings
│   │   │   ├── login.html - Login page
│   │   │   ├── manual.html - Mycodo usage manual
│   │   │   ├── admin - Flask admin pages
│   │   │   ├── pages - Flask general pages
│   │   │   │   ├── graph.html - Graph display age
│   │   │   │   ├── live.html - Live data display page
│   │   │   │   ├── sensor.html - Sensor configuration page
│   │   │   │   └── ...
│   │   │   ├── remote - Future remote administration panel
│   │   │   │   └── setup.html - Add or check the status of remote systems
│   │   │   ├── settings - Flask settings pages
│   │   │   │   ├── alerts.html - Alerts settings page
│   │   │   │   ├── users.html - Users settings page
│   │   │   │   └── ...
│   │   │   └── tools - Various tools for Mycodo
│   │   │       ├── info.html - Information about your system
│   │   │       ├── logview.html - Display log files
│   │   │       ├── usage.html - Calculate relay usage/power consumtion
│   │   │       └── ...
│   │   └── translations - Language translations
│   ├── mycodo_client.py - Communicates with the running daemon
│   ├── mycodo_daemon.py - Mycodo daemon (core of the system)
│   ├── start_flask_ui.py - Flask startup script
│   ├── scripts - Miscellaneous helper and test scripts and functions
│   │   ├── mycodo_wrapper.c - Source to binary that's setuid, for upgrades 
│   │   ├── restore_mycodo.sh - Script to restore a backed-up Mycodo version
│   │   ├── upgrade_commands.sh - Upgrade commands
│   │   ├── upgrade_mycodo_release.sh - Upgrades Mycodo to the latest release
│   │   ├── upgrade_post.sh - Post upgrade commands (from the latest release)
│   │   └── ...
│   ├── sensors - Python modules for sensors
│   │   ├── am2315.py
│   │   ├── bmp.py
│   │   ├── dht11.py
│   │   └── ...
│   └── tests - Software and Hardware Tests 
│       ├── manual_tests - Scripts to test various sensors or devices
│       │   ├── Test_I2C_LCD.py
│       │   ├── Test_I2C_MCP342x.py
│       │   ├── Test_I2C_Multiplexer.py
│       │   └──...
│       └── software_tests - Automated Tests for Software
├── mycodo_flask.wsgi - Start script for Apache2 mod_wsgi
├── old - Archived milestone versions of Mycodo
└──
```