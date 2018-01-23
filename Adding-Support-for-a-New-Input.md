### Script Method

Create a command line script that returns a numerical value, and save it in your Mycodo directory. That is, when the script is executed in the command line, the only thing that returns is a string that represents either an integer or a float numerical value.

In Mycodo, add a Linux Command Input and in the command field, type out the full path to the script that was created.

### Mycodo Integration Method

This is a little more involved, but this method can be used to create a pull request for the new Input to become a permanent part of Mycodo. Please create a pull request with your edits if you successfully add and test a new sensor.

#### Edit Mycodo/mycodo/config.py

Find ```MEASUREMENTS``` and add a unique name for the new Input, followed by the measurements the new sensor will acquire or calculate. For instance, if the new Input is a sensor that measures ```temperature``` and ```light```, the new line that would be added to ```MEASUREMENTS``` would be:

```python
    'NEW_SENSOR_ABC': ['lux', 'temperature'],
```

Find ```MEASUREMENT_UNITS``` and only if the measurements don't already exist, create the new measurements. The above example doesn't have any measurements (temperature and lux) that don't already exist in ```MEASUREMENT_UNITS```. If a new measurement needs to be created, follow the convention of the current measurements. For example, for the new measurement ```brightness``` with units ```lumen``` needed to be created, it would look like this:

```python
    'brightness': {
        'name': lazy_gettext('Brightness'),
        'meas': 'brightness', 'unit': 'lumen'},
```

Find ```INPUTS``` and add the new Input, using the same name as used in ```MEASUREMENTS```. Using the example above, this would be:

```python
    ('NEW_SENSOR_ABC', 'New Sensor ABC'),
```

If the location of the device (such as GPIO, I2C address, etc.) has a default address and should not be changed (such as a default I2C address that cannot be changed), add it to ```DEVICES_DEFAULT_LOCATION```.

If the new Input communicates via I2C, add the new device to ```LIST_DEVICES_I2C```

#### Copy Input Template to new name

Copy Mycodo/mycodo/inputs/input_template.py to a new file name, such as new_sensor_abc.py, then edit the file to include the code required to acquire the measurement in the function ```get_measurement()```.

#### Edit Mycodo/mycodo/controller_input.py

Add the new class (```InputTemplate``` in template) to the imports at the top of the file. It's advised to change the template class name to something more descriptive of the input. For example, with the above class, it would look like this:

```python
from mycodo.inputs.input_template import InputTemplate
```

Then, find where it says ```# Set up inputs or devices``` and add the new input just as the others appear. If the new Input requires a location to be set (such as I2C address), this should be passed to the InputTemplate class. For example, if the I2C address can be set, the code to add would look like this:

```python
        elif self.device == 'NEW_SENSOR_ABC':
            self.measure_input = InputTemplate(self.i2c_address,
                                               self.i2c_bus)
```

Once all these files have been created, edited, and saved, restart both the frontend and the backend and see if it appears in the web UI and, once activated, is able to be executed properly by the backend to start acquiring measurements.

```
sudo service mycodo restart
sudo service mycodoflask restart
```

### Notes

I've made attempts to make adding new Inputs as simple as possible, however it may not be such an easy task, even for a simple input. Refer to the structure of the other inputs and config.py settings to get an idea of how to modify your template appropriately. If you require further assistance with integrating a new Input, create a [New Issue](https://github.com/kizniche/Mycodo/issues/new) describing what you've attempted, the code you are trying to use, and where you are stuck.