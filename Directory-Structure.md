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
│   ├── mycodo.db - Mycodo settings database
│   └── statistics.csv - Anonymous statistics data
├── env - Python virtual environment
├── install
│   ├── crontab.sh - Ensures proper lines are in crontab
│   ├── mycodo.service - Mycodo Daemon service
│   ├── mycodoflask.service- Mycodo Flask web UI service
│   ├── requirements.txt - Python module requirements
│   └── setup.sh - Mycodo install script
├── mycodo
│   ├── config.py - Global configuration file
│   ├── controller_conditional.py - Conditional controller class
│   ├── controller_input.py - Input controller class
│   ├── controller_lcd.py - LCD controller class
│   ├── controller_math.py - Math controller class
│   ├── controller_output.py - Output controller class
│   ├── controller_pid.py - PID controller class
│   ├── controller_timer.py - Timer controller class
│   ├── mycodo_client.py - Communicates with the running daemon
│   ├── mycodo_daemon.py - Mycodo daemon (core of the system)
│   ├── start_flask_ui.py - Flask startup script
│   ├── databases - SQL database manipulation framework (SQLAlchemy)
│   │   └── ...
│   ├── devices - Python modules for devices (such as I2C multiplexer)
│   │   ├── ads1x15.py
│   │   ├── camera_pi.py
│   │   └── ...
│   ├── inputs - Python modules for sensors
│   │   ├── am2315.py
│   │   ├── bmp.py
│   │   ├── dht11.py
│   │   └── ...
│   ├── mycodo_flask - Flask web server files
│   │   ├── admin_routes.py - Admin page routes
│   │   ├── authentication_routes.py - Authentication routes
│   │   ├── forms - Wtform classes
│   │   ├── routes_admin.py - Admin routes
│   │   ├── routes_calibration.py - Sensor calibration and setup routes
│   │   ├── routes_general.py - General routes
│   │   ├── routes_method.py - Method routes
│   │   ├── routes_page.py - General page routes
│   │   ├── routes_settings.py - Settings page routes
│   │   ├── ssl_certs - Location of HTTP SSL certificates
│   │   ├── static - Static files reside (images, css, js, etc.)
│   │   ├── templates - Flask page templates
│   │   └── translations - Language translations
│   ├── scripts - Miscellaneous helper scripts and functions
│   │   ├── mycodo_wrapper.c - Source to binary that's setuid, for upgrades 
│   │   ├── upgrade_commands.sh - Upgrade commands
│   │   ├── upgrade_mycodo_release.sh - Upgrades Mycodo to the latest release
│   │   ├── upgrade_post.sh - Post upgrade commands (from the latest release)
│   │   └── ...
│   └── tests - Software and Hardware Tests 
│       ├── manual_tests - Scripts to test various sensors or devices
│       │   ├── Test_I2C_LCD.py
│       │   ├── Test_I2C_MCP342x.py
│       │   ├── Test_I2C_Multiplexer.py
│       │   └──...
│       └── software_tests - Automated Tests for Software
└──
```