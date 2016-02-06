# Gauge Python
Python language runner for Gauge

Tested on Python2.7

Install through Gauge
---------------------
````
gauge --install python
````

* Installing specific version
```
gauge --install python --plugin-version 0.0.1
```

### Offline installation
* Download the plugin from [Releases](https://github.com/kashishm/gauge-python/releases)
```
gauge --install python --file gauge-python-0.0.1.zip
```

# Build from source

###Requirements
* Python2.7
* Pip
* Gauge

### Installing package dependencies
```
pip install -r requirements.txt
```

### Tests
```
python -m unittest discover
```

###Installing

````
python install.py --install
````

###Creating distributable

````
python install.py
````
This will create a .zip file in bin directory.